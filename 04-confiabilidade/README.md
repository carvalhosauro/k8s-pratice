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

### QoS Classes (Quality of Service)
- **Guaranteed**: requests == limits (CPU e memória). Último a ser evicted
- **Burstable**: requests < limits. Evicted depois de BestEffort
- **BestEffort**: sem requests nem limits. Primeiro a morrer quando nó fica sem recurso
- K8s usa QoS pra decidir quem matar quando nó tá sob pressão (OOM)
- Em produção: mínimo Burstable, ideal Guaranteed pra workloads críticas

### SecurityContext e Pod Security Standards
- **SecurityContext**: configuração de segurança por Pod/container
  - runAsNonRoot: não rodar como root (evita escalação de privilégio)
  - readOnlyRootFilesystem: filesystem somente leitura (evita write de malware)
  - allowPrivilegeEscalation: false (bloqueia setuid/setgid)
- **Pod Security Standards**: política do cluster
  - Privileged: sem restrições (sistema)
  - Baseline: previne escalações conhecidas
  - Restricted: hardened (produção)
- Mercado reprova quem roda containers como root

### Pod Affinity / Anti-affinity
- Controlar onde Pods rodam (ou não rodam)
- Anti-affinity: espalhar réplicas em nós diferentes
- Node affinity vs Pod affinity

## Desafio

Ver [desafio/README.md](desafio/README.md)
