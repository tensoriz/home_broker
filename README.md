# Home Broker - Distributed Trading Engine

## 1. Visão Geral
Este repositório contém uma implementação robusta de um **Home Broker**, focado na baixa latência e consistência eventual de um ecossistema de trading.

### O Problema Real
Sistemas de trading tradicionais falham ao usar abordagens puramente CRUD para o matching de ordens. A concorrência agressiva em um *Order Book* exige que o motor de execução seja isolado, performático e desacoplado da persistência lenta. Este projeto resolve isso através de um **Motor de Matching em Go** e uma arquitetura orientada a eventos com **Kafka**.

### Por que soluções ingênuas falham
- **Bloqueio de DB**: Tentar dar match em ordens usando SQL `SELECT FOR UPDATE` escala mal e gera deadlocks.
- **Acoplamento Síncrono**: APIs que esperam o matching acontecer para responder ao usuário frustram a experiência de trading em tempo real.

---

## 2. Decisões Arquiteturais

- **Go para o Core**: Escolhido pela gestão de memória eficiente e concorrência nativa (goroutines) necessária para o motor de matching.
- **Kafka como Backbone**: Garante que o sistema suporte picos de tráfego (backpressure) e permite que diferentes serviços (Matching, API, Notificações) evoluam de forma independente.
- **NestJS + MongoDB**: Flexibilidade para o domínio de carteiras (wallets) e histórico de ordens, onde a estrutura de dados pode evoluir sem migrações complexas.
- **Next.js (App Router)**: Interface reativa que consome eventos via WebSockets para feedback instantâneo ao trader.

### Trade-offs Explícitos
- **Consistência Eventual**: O saldo do investidor é atualizado segundos após o match, priorizando a velocidade da execução da ordem no motor.
- **In-Memory State**: O motor de matching mantém o estado em memória para performance extrema, assumindo o risco de reidratação via Kafka em caso de crash.

---

## 3. Fluxo do Sistema

1. **Intake**: O usuário envia uma ordem pelo Frontend -> NestJS API.
2. **Buffering**: NestJS valida e publica no Kafka (Tópico `input`).
3. **Execution**: O Motor em Go consome o evento, executa o matching lógico e publica o resultado no Kafka (Tópico `output`).
4. **Finalization**: NestJS consome o resultado, executa transações atômicas no MongoDB (Wallet/Asset/Trade) e emite um evento via WebSocket.
5. **Feedback**: O Frontend atualiza o gráfico e a carteira do usuário em tempo real.

---

## 4. Núcleo Técnico

### Algoritmo de Matching
O motor utiliza um algoritmo **FIFO (First-In-First-Out) Price-Time Priority** simplificado:
- **Complexidade**: $O(N)$ no pior caso para busca de contraparte, onde $N$ é o tamanho do book do ativo.
- **Concurrency Control**: Cada ativo é processado de forma isolada, garantindo integridade sem locks globais pesados.

### Limitações Conhecidas
- **Escalabilidade por Ativo**: Atualmente, o loop de processamento é único. Em escala real, o particionamento por Asset ID no Kafka permitiria escala horizontal do motor.
- **Persistence Gap**: Ausência de snapshotting do estado do `Book` em Go.

---

## 5. Como Executar

### Setup Mínimo (Docker)
O sistema é totalmente dockerizado. Para subir o ambiente completo (Kafka, Mongo, Go, NestJS, Next.js):

```bash
docker-compose up -d
```

### Ordem de Inicialização
1. **Infra**: Kafka e MongoDB devem estar saudáveis.
2. **Go Engine**: `cd go && go run cmd/trade/main.go`
3. **NestJS API**: `cd nestjs-api && npm run start:dev`
4. **Next.js UI**: `cd next-frontend && npm run dev`

---

## 6. Escalabilidade e Evolução

### O que quebra primeiro em escala?
- **O Consumidor do NestJS**: Processar milhares de transações de DB por segundo em um único processo NestJS será o primeiro gargalo.
- **Kafka Partitions**: Sem o particionamento por Asset ID, o Motor Go não pode ser escalado horizontalmente sem gerar conflitos de matching.

### Próximos Passos
- Implementar **Snapshotting** do Order Book para recuperação rápida.
- Adicionar **Dead Letter Queues (DLQ)** para mensagens malformadas.
- Migrar para **Kafka Partitions** baseadas em Asset ID.

---

## 7. Status do Projeto
- **Status**: Sistema Pronto para Produção (Arquitetura).
- **Para quem é**: Engenheiros que precisam de uma base sólida para sistemas de alta performance e orientados a eventos.
- **Para quem não é**: Projetos simples de CRUD que não exigem reatividade ou baixa latência.
