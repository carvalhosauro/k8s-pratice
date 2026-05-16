# Desafio 1 — Deploy do Microserviço de Catálogo

## Cenário

Empresa de e-commerce migrando para K8s. Primeiro serviço: **catálogo de produtos** (API REST).

## Requisitos

1. **Deployment** com 3 réplicas da imagem `hashicorp/http-echo`
   - Argumento: `-text="catalog-v1"`
   - Porta do container: 5678
2. **Service** ClusterIP para comunicação interna na porta 80
3. **Labels** organizadas: `app: catalog`, `team: ecommerce`, `env: dev`
4. Testar que o Service roteia para os 3 Pods
5. Simular falha: deletar 1 Pod manualmente e documentar o que acontece
6. Rolling update: mudar texto para `catalog-v2` e observar o rollout
7. Rollback para v1 e verificar

## Comandos úteis

```bash
# Testar Service
kubectl port-forward svc/catalog 8080:80

# Verificar endpoints
kubectl get endpoints catalog

# Acompanhar rollout
kubectl rollout status deployment/catalog

# Rollback
kubectl rollout undo deployment/catalog

# Ver histórico
kubectl rollout history deployment/catalog
```

## O que documentar em SOLUCAO.md

- YAMLs criados e por que cada campo foi definido assim
- Saída dos comandos de verificação
- Por que ClusterIP e não NodePort?
- O que aconteceu quando deletou o Pod (self-healing)
- Como o rolling update se comportou
- Como o rollback funcionou
