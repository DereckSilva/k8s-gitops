# k8s-gitops — Estado desejado do cluster

Repositório **GitOps** do laboratório DevOps local. Aqui fica **tudo o que deve rodar no cluster Kubernetes**: aplicações, componentes de plataforma e a stack de observabilidade, descritos de forma declarativa (manifests YAML).

Este repositório **não é aplicado à mão**. Quem aplica é o **Argo CD**, que roda dentro do cluster k3s criado pelo projeto de infraestrutura:

> 🔗 **Infraestrutura:** [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) — cria a VM com Terraform, instala o k3s com Ansible e sobe o Argo CD, que passa a observar este repositório.

---

## O que é GitOps (e por que este repo existe)

GitOps é um jeito de operar o Kubernetes em que **o Git é a única fonte da verdade** sobre o estado do cluster:

1. **Declarativo** — o cluster é descrito em arquivos, não em comandos soltos de `kubectl`.
2. **Versionado** — toda mudança é um commit: tem autor, data, diff e pode ser revertida.
3. **Puxado automaticamente** — um agente dentro do cluster (o Argo CD) **busca** o estado no Git, em vez de um pipeline externo **empurrar** com credenciais de admin.
4. **Reconciliado continuamente** — se o cluster se afastar do que está no Git (alguém editou algo à mão, um recurso foi apagado), o Argo CD detecta o *drift* e corrige.

Na prática: **quer mudar o cluster? Faça um commit aqui.**

---

## Como os dois projetos se conectam

```
┌──────────────────────┐        ┌──────────────────────────────────────────────┐
│   Terraform-Local    │        │                 k8s-gitops                   │
│  (infraestrutura)    │        │              (este repositório)              │
│                      │        │                                              │
│  Terraform → VM      │        │        manifests YAML do cluster             │
│  Ansible   → k3s     │        └──────────────────────┬───────────────────────┘
│  Ansible   → Argo CD │                               │
└──────────┬───────────┘                               │ git pull (polling / webhook)
           │ cria                                      │
           ▼                                           ▼
┌──────────────────────────── VM local ───────────────────────────────────────┐
│  ┌──────────────────────────── Cluster k3s ──────────────────────────────┐  │
│  │                                                                       │  │
│  │   ┌──────────┐   compara Git × cluster   ┌──────────────────────────┐ │  │
│  │   │ Argo CD  │ ────────────────────────► │ Apps · Plataforma ·      │ │  │
│  │   └──────────┘   e sincroniza            │ Observabilidade          │ │  │
│  │                                          └──────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Divisão de responsabilidades:**

| Projeto | Responsável por |
|---|---|
| [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) | VM, rede, SO, instalação do k3s e do **Argo CD** (o "ovo" que precisa existir antes do GitOps) |
| **k8s-gitops** (este) | Tudo o que roda **dentro** do cluster depois que o Argo CD está de pé |

O Ansible instala o Argo CD no cluster. A integração planejada prevê o registro de uma **Application** apontando para este repositório. A partir daí, o Argo CD assume a sincronização dos manifests.

---

## Ciclo de vida de uma mudança

```
  você                 GitHub                   Argo CD                    cluster
   │  git push           │                         │                          │
   ├────────────────────►│                         │                          │
   │                     │  ◄── verifica (≈3 min) ─┤                          │
   │                     │  ──── novo commit ─────►│                          │
   │                     │                         │ diff Git × cluster       │
   │                     │                         │ status: OutOfSync        │
   │                     │                         ├─── kubectl apply ───────►│
   │                     │                         │ status: Synced / Healthy │
```

1. Você altera um manifest e faz `git push` na branch `main`.
2. O Argo CD verifica o repositório periodicamente (padrão: a cada ~3 minutos).
3. Ao encontrar um commit novo, compara o que está no Git com o que está no cluster.
4. Se houver diferença, a aplicação fica **OutOfSync** e, com `automated sync`, é sincronizada sozinha.
5. O Argo CD acompanha a saúde dos recursos até ficarem **Synced** e **Healthy**.

**Rollback** = `git revert` do commit. O Argo CD volta o cluster para o estado anterior.

---

## Fluxo de deploy da aplicação

O laboratório usa **três repositórios**, cada um com uma responsabilidade:

| Repositório | Responsável por |
|---|---|
| [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) | Infraestrutura: VM (Terraform), k3s (Ansible) e Argo CD |
| **k8s-gitops** (este) | Manifests do que roda no cluster |
| [kasugai-alert](https://github.com/DereckSilva/kasugai-alert) | Código, testes, `Dockerfile` e pipeline do GitHub Actions |

O Kasugai Alert está em fase inicial de desenvolvimento. O fluxo abaixo descreve a integração planejada entre a aplicação, o Docker Hub e este repositório.

```
 kasugai-alert                    Docker Hub             k8s-gitops                 cluster
 ─────────────────                ──────────             ──────────                 ───────
 versão 1.2.0 → push na main
   GitHub Actions:
   1. roda os testes
   2. docker build + push ───────► usuario/app:1.2.0
   3. atualiza a versão no ──────────────────────────► app/dev/deployments/app.yaml
      manifest (commit)                                 image: usuario/app:1.2.0
                                                                │
                                                        Argo CD detecta o commit
                                                                └──── sincroniza ─────► pods com 1.2.0
                                                                                        (imagem baixada
                                                                                         do Docker Hub)
```

1. A versão da aplicação muda no repositório kasugai-alert e o código chega na `main`.
2. O GitHub Actions roda os testes. Se algum falhar, o fluxo para aqui.
3. Com os testes passando, o pipeline gera a imagem Docker com a tag da versão (ex.: `1.2.0`) e envia para o Docker Hub.
4. O mesmo pipeline faz um commit **neste repositório** atualizando o campo `image:` do manifest para a nova versão.
5. O Argo CD vê o commit novo, sincroniza o cluster e o Kubernetes baixa a imagem `1.2.0` do Docker Hub.

**Por que o passo 4 é necessário:** o Argo CD observa o **Git**, não o Docker Hub. Se a imagem nova for publicada mas o manifest continuar com a versão antiga, para o Argo CD nada mudou e nenhum deploy acontece. Pelo mesmo motivo, a tag `latest` não é usada: o manifest nunca mudaria.

---

## Estrutura de pastas

```
.
├── app/
│   └── dev/                          # Ambiente de desenvolvimento
│       ├── namespaces/               # Namespaces do ambiente
│       ├── deployments/              # Aplicações sem estado
│       ├── statefulsets/             # Aplicações com estado (ex.: banco de dados)
│       ├── services/                 # Exposição interna dos pods
│       ├── ingresses/                # Acesso HTTP/HTTPS de fora do cluster
│       ├── config-maps/              # Configurações não sensíveis
│       ├── secrets/                  # Referências aos segredos do Vault (nunca os valores)
│       ├── persistent-volume-claims/ # Pedidos de armazenamento persistente
│       ├── service-accounts/         # Identidade dos pods
│       └── rbac/                     # Permissões (Role / RoleBinding)
└── README.md
```

- **O ambiente vem primeiro.** Tudo de um ambiente fica em `app/<ambiente>/`, então uma única Application do Argo CD aponta para `app/dev` (lendo as subpastas) e aplica o ambiente inteiro.
- **Dentro do ambiente, um diretório por tipo de recurso.** Fica fácil achar qualquer manifest.
- **Novos ambientes** (`hml`, `prod`) são uma cópia de `app/dev/`, com uma Application própria no Argo CD.
- Os arquivos `.gitkeep` só existem para o Git versionar as pastas vazias; podem ser apagados quando a pasta receber o primeiro manifest.

---

## Gerenciamento de segredos

Os segredos (senhas, tokens, chaves de API) são gerenciados pelo **[HashiCorp Vault](https://developer.hashicorp.com/vault/docs)**, e **não** pelos `Secret` padrão do Kubernetes.

**Por que não usar o `Secret` do Kubernetes:** o valor de um `Secret` é apenas codificado em **base64**, não criptografado. Em um repositório GitOps, versionar um `Secret` comum significa publicar a senha no Git, para sempre no histórico.

**Como fica com o Vault:**

- Os valores sensíveis são cadastrados **somente no Vault**, nunca neste repositório.
- Os manifests em `app/<ambiente>/secrets/` guardam apenas **referências** ao Vault (qual caminho e qual chave buscar), sem nenhum valor.
- Dentro do cluster, a integração com o Vault busca os valores e os entrega para os pods no momento do deploy.
- Trocar uma senha é feito no Vault, sem commit e sem expor o valor no Git.

> A forma de integração do Vault com o cluster ainda vai ser estudada e definida.

---

## Como usar

### Pré-requisito

O ambiente do [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) precisa estar de pé (VM + k3s + Argo CD). Depois disso, este repositório é tudo de que você precisa.

### Adicionar uma aplicação

1. Crie os manifests YAML na pasta do recurso correspondente, dentro do ambiente (ex.: `app/dev/deployments/minha-app.yaml`).
2. Commit e push:
   ```bash
   git add .
   git commit -m "feat(apps): adiciona minha-app"
   git push
   ```
3. Acompanhe no Argo CD (UI ou CLI):
   ```bash
   argocd app list
   argocd app get minha-app
   ```

### Forçar uma sincronização (sem esperar o polling)

```bash
argocd app sync <nome-da-application>
```

### Acessar a UI do Argo CD

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
# senha inicial do usuário admin:
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

Depois abra `https://localhost:8080`.

---

## Regras do repositório

- **Nada de `kubectl apply` manual.** Se não está no Git, não deveria estar no cluster — e o `selfHeal` vai desfazer.
- **Segredos ficam no Vault.** Nenhum valor sensível entra no repositório (veja [Gerenciamento de segredos](#gerenciamento-de-segredos)).
- **Versões fixadas.** Imagens com tag explícita — nada de `latest`.
- **Commits pequenos e descritivos.** Cada commit é um deploy; facilita entender e reverter.
- **`main` é o que está em produção** no laboratório. Mudanças maiores podem passar por branch + PR antes do merge.

---

## Gerenciamento e fluxo de entrega

O planejamento do projeto inteiro (infraestrutura, GitOps e aplicação) fica num único quadro:

**[Kasugai Alert - quadro de entrega (GitHub Projects)](https://github.com/users/DereckSilva/projects/4/views/4)**

Cada tarefa é uma issue no repositório onde o trabalho acontece, com uma label de fase. A ordem de execução é definida pelas dependências **"blocked by"** de cada issue: uma tarefa só deve começar quando as issues que a bloqueiam estiverem fechadas.

```mermaid
flowchart LR
    subgraph TL["Terraform-Local"]
        A0["0 Pré-requisitos"] --> A1["1 Provider libvirt"] --> A2["2 Rede e discos"] --> A3["3 VMs"] --> A4["4 Cluster k3s"] --> A41["4.1 Redis"]
    end
    subgraph K8["k8s-gitops"]
        B5["5 Cluster: ArgoCD, storage, cert-manager"] --> B51["5.1 Vault com k8s auth"] --> B52["Banco e deploy da aplicação"] --> B6["6 CD com ArgoCD"]
    end
    subgraph APP["kasugai-alert"]
        C1["1 Base"] --> C11["1.1 Prototipagem"] --> C2["2 Autenticação"] --> C3["3 E-mail"] --> C4["4 Despesas"] --> C5["5 Notificações"] --> C6["6 Testes e CI"]
    end
    A4 --> B5
    C6 -->|"imagem no Docker Hub"| B52
```

| Repositório | Responsável por | Issues |
| --- | --- | --- |
| [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) | VMs no KVM, cluster k3s e Redis | [ver issues](https://github.com/DereckSilva/Terraform-Local/issues?q=is%3Aissue) |
| [k8s-gitops](https://github.com/DereckSilva/k8s-gitops) | Manifests, ArgoCD, Vault e deploy | [ver issues](https://github.com/DereckSilva/k8s-gitops/issues?q=is%3Aissue) |
| [kasugai-alert](https://github.com/DereckSilva/kasugai-alert) | Aplicação Laravel + Blade e pipeline de CI | [ver issues](https://github.com/DereckSilva/kasugai-alert/issues?q=is%3Aissue) |

---

## Referências

- [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) — infraestrutura que hospeda o Argo CD
- [Documentação do Argo CD](https://argo-cd.readthedocs.io/)
- [OpenGitOps — princípios](https://opengitops.dev/)
- [HashiCorp Vault](https://developer.hashicorp.com/vault/docs)
- [Vault no Kubernetes](https://developer.hashicorp.com/vault/docs/platform/k8s)

---

## Licença

Projeto pessoal de estudo. Pode usar e adaptar à vontade.
