# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-payment-gateway.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-payment-gateway.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-payment-gateway.state.mcp.create` - Criação de novo MCP
- `mcp-payment-gateway.state.mcp.update` - Atualização de MCP existente
- `mcp-payment-gateway.state.mcp.delete` - Exclusão de MCP
- `mcp-payment-gateway.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-payment-gateway.state.events.>` - Todos os eventos de estado
- `mcp-payment-gateway.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-payment-gateway.state.events.template` - Eventos relacionados a templates
- `mcp-payment-gateway.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-payment-gateway.state.cache.invalidate` - Invalidação de cache
- `mcp-payment-gateway.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-payment-gateway.mcp.generate` - Geração de projeto MCP
- `mcp-payment-gateway.mcp.validate` - Validação de projeto MCP
- `mcp-payment-gateway.mcp.deploy` - Deploy de projeto MCP
- `mcp-payment-gateway.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-payment-gateway.mcp.handlers.>` - Todos os handlers MCP
- `mcp-payment-gateway.mcp.handlers.tools` - Handlers de tools
- `mcp-payment-gateway.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-payment-gateway.ai.chat` - Requisições de chat
- `mcp-payment-gateway.ai.rag` - Operações de RAG
- `mcp-payment-gateway.ai.memory` - Operações de memória
- `mcp-payment-gateway.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-payment-gateway.ai.models.>` - Operações com modelos
- `mcp-payment-gateway.ai.models.load` - Carregamento de modelo
- `mcp-payment-gateway.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-payment-gateway.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-payment-gateway.infrastructure.storage.>` - Operações de storage
- `mcp-payment-gateway.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-payment-gateway.services.orchestration.>` - Operações de orquestração
- `mcp-payment-gateway.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-payment-gateway.monitoring.metrics.>` - Publicação de métricas
- `mcp-payment-gateway.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-payment-gateway.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-payment-gateway.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-payment-gateway.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-payment-gateway.<componente>.<evento>` ou `mcp-payment-gateway.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-payment-gateway-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-payment-gateway.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-payment-gateway.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-payment-gateway.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-payment-gateway.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

