# Etapa 3 — Tráfego & Exposição

## Tópicos

### Ingress + Ingress Controller
- Por que não usar LoadBalancer pra cada serviço (custo)
- Roteamento por host e path
- TLS termination
- Nginx vs Traefik vs outros controllers

### DNS Interno com CoreDNS
- Como `svc-name.namespace.svc.cluster.local` funciona
- Resolução entre namespaces
- Debug de DNS no cluster

### Network Policies
- Isolamento de rede entre namespaces
- Default deny: por que ativar
- Ingress vs Egress policies

## Desafio

Ver [desafio/README.md](desafio/README.md)
