# Arquitetura: booking-ms-java

Disponibilidade, agendamento, bloqueios, fila, ficha e histórico do cliente.

## Este repositório

```mermaid
flowchart LR
    entrada["Gateway e BFF"] -->|REST| app
    app["booking-service"]:::foco
    p_finance["finance"] --> t_pagamentos(["Kafka: pagamentos"]) --> app
    p_business["business"] --> t_estabelecimentos(["Kafka: estabelecimentos"]) --> app
    app --> db[("PostgreSQL<br/>schema booking")]
    app --> redis[("Redis<br/>horários livres e reserva temporária")]
    app -->|REST| r_business["business"]
    app -->|REST| r_finance["finance"]
    db -.->|outbox| out(["Kafka: agendamentos"])
    out --> o_finance["finance"]
    out --> o_notification["notification"]
    out --> o_discovery["discovery"]
    classDef foco fill:#2F3FD0,color:#fff,stroke:#2F3FD0
```

| Item | Definição |
|---|---|
| Fase | 1 |
| Banco | PostgreSQL, schema booking |
| Dados principais | agendamento, bloqueio, espera, ficha |
| Redis | horários livres e reserva temporária |
| Chama por REST | business, finance |
| Publica | `agendamentos` |
| Consome | `pagamentos`, `estabelecimentos` |
| Serviços externos | nenhum |

### Camadas

Arquitetura hexagonal enxuta, sem abstração que não tenha uso.

```mermaid
flowchart LR
    entrada["adapters de entrada<br/>REST e consumidores"] --> application["application<br/>casos de uso"] --> domain["domain<br/>regras de negócio"]
    saida["adapters de saída<br/>banco, Redis, outbox e REST"] --> application
```

As setas mostram a dependência do código: `domain` não conhece as outras camadas, e `application` define as portas que os adapters de saída implementam.

## Arquitetura geral

Desenhos da proposta funcional do Belu.

### Visão conectada

![Visão conectada](img/visao-conectada.png)

Web e app entram por CDN, WAF e API Gateway e chegam aos microsserviços, que usam Redis, PostgreSQL, MongoDB e armazenamento de mídia. O outbox publica no Kafka, e os workers enviam push e WhatsApp.

### Backend

![Backend](img/backend.png)

API Gateway e BFF na entrada, sete microsserviços por domínio, Kafka entre eles e infraestrutura central.

### Cache e mensageria

![Cache e mensageria](img/cache-mensageria.png)

A API responde na hora com Redis e banco; o relay do outbox leva os eventos ao Kafka para notificações, mídia, métricas e repasses.

### Dados

![Dados](img/dados.png)

O agendamento liga usuário, vínculo, serviço e pagamento. Relações entre serviços são só identificadores, sem chave estrangeira.

## Regras entre os serviços

- Cada serviço é dono dos seus dados; nenhum lê as tabelas do outro.
- REST quando a resposta é necessária na hora; Kafka para o restante.
- mTLS entre serviços, e cada um valida o token e as permissões.
- Timeout, novas tentativas e circuit breaker nas chamadas síncronas.
- O contrato de API e de eventos fica no repositório do serviço que o oferece.

Mudou uma dependência, um evento ou um banco? Atualize este arquivo no mesmo pull request.
