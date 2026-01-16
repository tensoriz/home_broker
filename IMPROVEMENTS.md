# Lista de Melhorias Prioritárias

Este documento detalha as dívidas técnicas e evoluções necessárias para levar o sistema de um MVP funcional para um ambiente de escala crítica.

## Curto Prazo (Hotfixes & Estabilidade)

1. **Correção de Nomenclatura de Tópicos**:
   - Padronizar os tópicos Kafka entre Go e NestJS. Atualmente há um descasamento (`input`/`orders` e `output`/`processed_orders`).
2. **Resiliência do Consumidor Go**:
   - Alterar `auto.offset.reset` de `latest` para `earliest`.
   - Implementar gestão manual de commits de offset para evitar perda de mensagens em caso de crash do motor.
3. **Validação de Saldo Pré-Ordem**:
   - Implementar uma checagem rápida no NestJS para garantir que o investidor tem o ativo/saldo antes de publicar no Kafka (evitar "sujeira" no motor de matching).

## Médio Prazo (Escalabilidade & Observabilidade)

1. **Particionamento por Asset**:
   - Configurar o Kafka para usar o `AssetID` como chave de partição.
   - Permitir que múltiplas instâncias do Motor Go processem diferentes ativos simultaneamente.
2. **Snapshotting de Estado**:
   - Implementar um mecanismo onde o Motor Go salva o estado atual do `Book` em um banco de dados rápido (ex: Redis) ou volume persistente periodicamente.
   - Reduz o tempo de recovery (warm-up) ao reiniciar o serviço.
3. **Observabilidade (Tracing & Metrics)**:
   - Implementar OpenTelemetry para rastrear uma ordem desde o clique no Frontend até o matching e persistência.
   - Métricas de latência de matching (tempo gasto no `tryMatch`).

## Longo Prazo (Arquitetura & Produto)

1. **Dead Letter Queues (DLQ)**:
   - Implementar tratamento de mensagens venenosas no Kafka para evitar que o processamento trave.
2. **Circuit Breaker na Persistência**:
   - Proteger o motor de matching caso o MongoDB ou o NestJS fiquem lentos, evitando que o Kafka transborde.
3. **Suporte a Tipos de Ordem Avançados**:
   - Implementar ordens "Market", "Stop-Loss" e "Fill-or-Kill" no motor Go.
