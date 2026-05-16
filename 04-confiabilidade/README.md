# Etapa 4 — Confiabilidade

## Tópicos

### Resource Requests & Limits
- Requests: mínimo garantido (scheduler usa pra decidir onde colocar)
- Limits: teto (OOMKill se passar memória, throttle se passar CPU)
- Por que nunca rodar sem requests em produção

### HPA — Horizontal Pod Autoscaler
- Escala baseada em métricas (CPU, memória, custom)
- Como funciona o loop de controle
- Metrics Server como pré-requisito

### PodDisruptionBudgets (PDB)
- Garante mínimo de Pods disponíveis durante manutenção
- Evita que drain de nó mate todos os Pods de uma vez

### Pod Affinity / Anti-affinity
- Controlar onde Pods rodam (ou não rodam)
- Anti-affinity: espalhar réplicas em nós diferentes
- Node affinity vs Pod affinity

## Desafio

Ver [desafio/README.md](desafio/README.md)
