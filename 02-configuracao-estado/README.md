# Etapa 2 — Configuração & Estado

## Tópicos

### ConfigMaps e Secrets
- Externalizar configuração do container
- env vars vs volume mounts: quando usar cada um
- Secrets: base64 != criptografia. Alternativas (Sealed Secrets, External Secrets Operator)

### Persistent Volumes, PVCs e Storage Classes
- Por que containers perdem dados ao morrer
- PV: recurso de storage no cluster
- PVC: pedido de storage por um Pod
- StorageClass: provisionamento dinâmico

### StatefulSets
- Por que Deployments não servem para bancos de dados
- Identidade estável (pod-0, pod-1, pod-2)
- Storage persistente por réplica
- Ordem de criação/destruição garantida

## Desafio

Ver [desafio/README.md](desafio/README.md)
