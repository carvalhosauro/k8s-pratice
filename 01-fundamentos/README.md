# Etapa 1 — Fundamentos

## Conceitos

### Pod
- Menor unidade deployável no K8s
- Wrapper de 1+ containers que compartilham rede (mesmo IP) e storage
- Por que não containers diretos? Porque às vezes processos precisam compartilhar localhost (app + sidecar)
- Efêmero: morre e ninguém recria (sozinho)

### ReplicaSet
- Garante N réplicas de um Pod rodando
- Self-healing: Pod morreu → ReplicaSet cria outro
- Quase nunca criado direto — Deployment gerencia pra você

### Deployment
- Gerencia ReplicaSets + rolling updates + rollback + histórico
- Hierarquia: Deployment → ReplicaSet → Pods
- Estratégias de update:
  - **RollingUpdate** (default): sobe novos, desce antigos gradualmente
  - **Recreate**: mata todos, depois sobe novos (quando 2 versões simultâneas não podem existir)
- **Sempre use Deployment**, mesmo pra 1 réplica

### Service
- IP estável + DNS name pra grupo de Pods (que mudam de IP o tempo todo)
- Tipos:
  - **ClusterIP** (default): só interno. Princípio de menor exposição
  - **NodePort**: porta alta (30000-32767) em todos os nós. Dev/teste
  - **LoadBalancer**: provisiona LB externo na cloud. Produção
  - **ExternalName**: alias DNS pra serviço externo

### Labels, Selectors e Annotations
- **Labels**: key-value pra seleção e agrupamento. A cola do K8s — tudo se conecta via labels
- **Selectors**: como Services encontram Pods, como Deployments gerenciam Pods
- **Annotations**: metadata sem seleção (build info, config de Ingress, prometheus scrape)
- Regra: precisa filtrar → label. Só informação → annotation

### kubectl essencial
```bash
kubectl get pods [-o wide]          # estado atual
kubectl describe pod <nome>         # eventos e erros
kubectl logs <pod> [--previous]     # stdout do container
kubectl apply -f arquivo.yaml       # declarativo (sempre prefira)
kubectl exec -it <pod> -- /bin/sh   # shell no container
kubectl port-forward <pod> 8080:80  # acesso local
kubectl rollout status deployment/x # acompanhar rollout
kubectl rollout undo deployment/x   # rollback
```

## Trade-offs chave

| Decisão | Opção A | Opção B | Quando usar B |
|---------|---------|---------|---------------|
| Pod direto vs Deployment | Pod mortal | Deployment com self-healing | Sempre B |
| 1 container vs multi-container | Simples, escala independente | Sidecar pattern | Só quando precisa compartilhar localhost |
| ClusterIP vs NodePort | Só interno | Acesso externo direto | Dev/teste rápido |
| apply vs create | Declarativo, idempotente | Imperativo, falha se existe | Quase nunca usar create |
| RollingUpdate vs Recreate | Zero downtime | Downtime garantido | Só se 2 versões simultâneas quebram |
