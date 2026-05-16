# Etapa 7 — Cluster Real

## Tópicos

### Deploy em Cloud
- EKS (AWS) vs GKE (GCP) vs DigitalOcean
- Managed vs self-managed: trade-offs de custo e controle
- Terraform/Pulumi pra provisionar cluster

### GitOps na Prática com ArgoCD ou Flux
- Conceito e filosofia: ver Etapa 6
- ArgoCD: UI rica, app-of-apps pattern, sync waves, hooks
- Flux: mais leve, GitOps toolkit, melhor integração com Helm/Kustomize
- Reconciliation loop: cluster converge pro estado do repo automaticamente
- ArgoCD vs Flux:
  - ArgoCD: UI poderosa, mais fácil de demonstrar pra time
  - Flux: mais Kubernetes-native, sem UI por padrão, mais composável
- ApplicationSets (ArgoCD): gerar apps dinamicamente (por cluster, por team, por repo)

### Deploy Strategies Avançadas
- Argo Rollouts: canary, blue-green, analysis
- Progressive delivery: métricas decidem se deploy avança
- Feature flags vs deploy strategies

## Desafio

Ver [desafio/README.md](desafio/README.md)
