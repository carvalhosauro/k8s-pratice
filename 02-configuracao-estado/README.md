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

### Jobs e CronJobs
- Nem tudo é serviço long-running
- **Job**: executa até completar (migração, relatório, ETL). Retry configurável
- **CronJob**: Job agendado (cleanup diário, backup, reports)
- completions: quantas execuções bem-sucedidas precisa
- parallelism: quantas rodam simultâneas
- backoffLimit: quantas falhas antes de desistir

### DaemonSets
- Garante 1 Pod por nó (ou subset de nós via nodeSelector)
- Casos: coletor de logs (Fluentd/Fluent Bit), node-exporter (Prometheus), CNI plugin, kube-proxy
- Quando nó novo entra → DaemonSet cria Pod automaticamente
- Diferença de Deployment: Deployment roda N réplicas onde scheduler decidir. DaemonSet roda 1 por nó

### StatefulSets
- Por que Deployments não servem para bancos de dados
- Identidade estável (pod-0, pod-1, pod-2)
- Storage persistente por réplica
- Ordem de criação/destruição garantida

## Desafio

Ver [desafio/README.md](desafio/README.md)
