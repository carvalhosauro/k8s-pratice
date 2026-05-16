# Kubernetes na Prática — Do Zero ao Cluster Real

Repositório de estudo hands-on de Kubernetes, documentando **o quê**, **por quê** e **como** de cada conceito.

## Roadmap

| # | Etapa | Status |
|---|-------|--------|
| 1 | [Fundamentos](01-fundamentos/) | 🔄 Em andamento |
| 2 | [Configuração & Estado](02-configuracao-estado/) | ⏳ |
| 3 | [Tráfego & Exposição](03-trafego-exposicao/) | ⏳ |
| 4 | [Confiabilidade](04-confiabilidade/) | ⏳ |
| 5 | [Observabilidade](05-observabilidade/) | ⏳ |
| 6 | [Operações Avançadas](06-operacoes-avancadas/) | ⏳ |
| 7 | [Cluster Real](07-cluster-real/) | ⏳ |

## Estrutura de cada etapa

```
NN-nome-etapa/
├── README.md              # Conceitos, anotações, trade-offs
├── manifests/             # YAMLs do Kubernetes
├── desafio/
│   ├── README.md          # Enunciado do desafio
│   ├── manifests/         # YAMLs da solução
│   └── SOLUCAO.md         # Documentação da solução + decisões
└── extras/                # Experimentos, testes avulsos
```

## Pré-requisitos

- Docker
- kubectl
- kind ou minikube (cluster local)

## Como usar

Cada etapa é autocontida. Siga a ordem do roadmap. Leia os conceitos, pratique com os manifests, e resolva o desafio antes de avançar.
