# Etapa 6 — Operações Avançadas

## Tópicos

### Helm
- Gerenciamento de pacotes pra K8s
- Charts: templates + values
- Por que usar: versionamento, rollback, reutilização
- Trade-off vs manifests puros: complexidade de templating

### Kustomize
- Overlays sem templating (base + patches)
- Built-in no kubectl (`kubectl apply -k`)
- Trade-off vs Helm: simplicidade vs poder

### RBAC
- Role, ClusterRole, RoleBinding, ClusterRoleBinding
- Princípio de menor privilégio
- ServiceAccounts: identidade de Pods
- IRSA (AWS) / Workload Identity (GCP): Pods assumem roles cloud sem credenciais estáticas

### GitOps — Conceito e Filosofia
- Git como **única fonte de verdade** do estado do cluster
- Push-based (CI aplica) vs Pull-based (controller no cluster reconcilia)
- Por que pull-based venceu: não precisa dar credenciais do cluster pro CI
- Benefícios: audit trail, rollback via git revert, revisão via PR
- Ferramentas práticas (ArgoCD/Flux) na Etapa 7, mas o conceito vive aqui
- Trade-off: complexidade inicial alta, mas escala muito melhor que `kubectl apply` manual

### Admission Controllers e Webhooks
- Validating vs Mutating webhooks
- Casos de uso: políticas de segurança, defaults automáticos
- OPA/Gatekeeper, Kyverno

## Desafio

Ver [desafio/README.md](desafio/README.md)
