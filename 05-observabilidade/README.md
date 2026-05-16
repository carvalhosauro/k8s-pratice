# Etapa 5 — Observabilidade

## Tópicos

### Métricas com kube-state-metrics + Prometheus
- kube-state-metrics: estado dos objetos K8s como métricas
- Prometheus: coleta, armazenamento, alertas
- ServiceMonitor / PodMonitor (Prometheus Operator)

### Logs com Loki ou Elasticsearch
- Logs centralizados: por que não basta `kubectl logs`
- Loki: lightweight, label-based (como Prometheus pra logs)
- ELK Stack: mais poderoso, mais complexo

### Tracing com OpenTelemetry Collector
- Traces distribuídos: seguir request entre serviços
- OTel Collector como DaemonSet vs Sidecar
- Exporters: Jaeger, Tempo, Zipkin

### Dashboards no Grafana
- Dashboards de saúde de cluster
- Alertas baseados em SLOs
- Golden signals: latency, traffic, errors, saturation

## Desafio

Ver [desafio/README.md](desafio/README.md)
