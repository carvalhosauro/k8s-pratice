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

### Namespaces
- Isolamento lógico dentro do cluster
- Cada namespace = escopo pra nomes de recursos (dois Services com mesmo nome em namespaces diferentes = OK)
- Usos: separar ambientes (dev/staging/prod), times, ou domínios
- `default`: onde tudo vai se você não especificar
- `kube-system`: componentes do K8s (CoreDNS, kube-proxy, etc)
- `kube-public`: recursos acessíveis sem autenticação
- Resource Quotas por namespace: limitar quanto cada time pode consumir
- RBAC scoped por namespace: time A não mexe nos recursos do time B

### Probes (Liveness, Readiness, Startup)
- **Liveness**: container tá vivo? Se falhar → K8s mata e recria (restart)
- **Readiness**: container tá pronto pra receber tráfego? Se falhar → Service remove do pool de endpoints
- **Startup**: container ainda tá iniciando? Enquanto não passar → liveness/readiness desativadas
- Sem probes = K8s cego. Manda tráfego pra Pod em crash, não reinicia Pod travado
- Tipos: httpGet (mais comum), tcpSocket, exec (roda comando)
- **Obrigatório em produção**

### Troubleshooting Patterns
- **CrashLoopBackOff**: container crasha repetidamente. Checar logs (`kubectl logs --previous`)
- **ImagePullBackOff**: imagem não encontrada ou sem credenciais. Checar nome/tag e imagePullSecrets
- **Pending**: scheduler não consegue alocar. Falta recurso ou nodeSelector impossível
- **OOMKilled**: container excedeu limit de memória. Aumentar limit ou otimizar app
- **CreateContainerConfigError**: ConfigMap/Secret referenciado não existe
- Fluxo de debug: `get pods` → `describe pod` → `logs` → `exec`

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
| Com probes vs sem probes | K8s sabe estado real do container | K8s assume que tá tudo bem | Nunca rodar sem probes em prod |
| Namespace único vs múltiplos | Simples | Isolamento, RBAC, quotas | Quando tem múltiplos times/ambientes |
