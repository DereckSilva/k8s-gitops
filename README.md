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
│  Terraform → Argo CD │                               │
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

O Terraform faz uma única coisa ligada a este repo: registra no Argo CD uma **Application** apontando para este repositório. A partir daí, o Argo CD assume.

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

## Como usar

### Pré-requisito

O ambiente do [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) precisa estar de pé (VM + k3s + Argo CD). Depois disso, este repositório é tudo de que você precisa.

### Adicionar uma aplicação

1. Crie os manifests YAML da aplicação.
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
- **Segredos nunca em texto puro.** Use Sealed Secrets (ou External Secrets); `Secret` comum não entra no repositório.
- **Versões fixadas.** Imagens com tag explícita — nada de `latest`.
- **Commits pequenos e descritivos.** Cada commit é um deploy; facilita entender e reverter.
- **`main` é o que está em produção** no laboratório. Mudanças maiores podem passar por branch + PR antes do merge.

---

## Referências

- [Terraform-Local](https://github.com/DereckSilva/Terraform-Local) — infraestrutura que hospeda o Argo CD
- [Documentação do Argo CD](https://argo-cd.readthedocs.io/)
- [OpenGitOps — princípios](https://opengitops.dev/)
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)

---

## Licença

Projeto pessoal de estudo. Pode usar e adaptar à vontade.
