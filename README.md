# LedgerPay

Sandbox de gateway de pagamentos para demonstrar conceitos de backend: idempotência, processamento assíncrono, ledger de dupla entrada e webhooks com assinatura e retry.

> **Estado do projeto:** a base NestJS, o Docker Compose e o schema Prisma estão preparados. As rotas de pagamentos, workers, webhooks e dashboard descritas abaixo são o escopo planejado; ainda serão implementadas. O schema ainda não foi aplicado ao banco por uma migração.

## Objetivos

- Criar cobranças em centavos de real e evitar cobranças duplicadas com `Idempotency-Key`.
- Simular aprovação, recusa e timeout de um adquirente.
- Processar autorização e captura em background.
- Registrar a captura com dois lançamentos balanceados, sem atualizar saldo diretamente.
- Enviar eventos assinados por HMAC, tentar novamente falhas e permitir replay de entregas na DLQ.
- Exibir o status, a timeline e as entregas de webhook em um dashboard simples.

## Stack planejada

| Parte | Tecnologia |
| --- | --- |
| API e workers | NestJS + TypeScript |
| Persistência | Prisma + PostgreSQL |
| Filas | BullMQ + Redis |
| Dashboard | Next.js + Tailwind |
| Ambiente local | Docker Compose |

## Arquitetura planejada

```mermaid
flowchart LR
  Client[Cliente da API] --> API[NestJS API]
  Dashboard[Dashboard Next.js] --> API
  API --> UseCases[Casos de uso]
  UseCases --> Prisma[Prisma]
  Prisma --> DB[(PostgreSQL)]
  UseCases --> Queue[BullMQ / Redis]
  Queue --> PaymentWorker[Worker de pagamentos]
  PaymentWorker --> Acquirer[Adquirente fake]
  PaymentWorker --> Ledger[Ledger de dupla entrada]
  PaymentWorker --> Queue
  Queue --> WebhookWorker[Worker de webhooks]
  WebhookWorker --> Merchant[Endpoint do lojista]
  WebhookWorker --> DB
```

Controllers e workers serão pontos de entrada. Regras de negócio e transições de estado ficam no domínio; casos de uso coordenam repositórios, filas e integrações.

## Fluxo de uma cobrança

1. O cliente envia `POST /v1/charges` com `Idempotency-Key`.
2. A API procura ou cria a cobrança para o lojista. A chave é única por lojista.
3. Um job autoriza a cobrança no adquirente fake. Em caso de aprovação, outro job captura.
4. A captura grava débito e crédito no ledger em uma transação e publica `charge.captured`. Uma recusa publica `charge.failed`.
5. O worker envia o webhook com assinatura HMAC SHA-256. Falhas recebem retry exponencial com jitter; após cinco tentativas, a entrega vai para DLQ.
6. A timeline reúne mudanças de status e tentativas de webhook para consulta no dashboard.

### Status previstos

`CREATED → AUTHORIZING → AUTHORIZED → CAPTURING → CAPTURED`

Uma autorização recusada termina em `FAILED`. Reembolsos (`PARTIALLY_REFUNDED` e `REFUNDED`) ficam para uma versão futura.

## API planejada

Todas as rotas `/v1` exigirão `Authorization: Bearer <SANDBOX_API_KEY>`. Os endpoints abaixo descrevem o contrato-alvo e ainda não estão implementados.

| Método e rota | Finalidade |
| --- | --- |
| `POST /v1/charges` | Criar uma cobrança; exige `Idempotency-Key`; corpo `{ "amount": 1500, "currency": "BRL", "description": "Pedido" }` |
| `GET /v1/charges/:id` | Consultar cobrança |
| `GET /v1/charges/:id/timeline` | Consultar eventos em ordem cronológica |
| `POST /v1/webhooks/endpoints` | Cadastrar endpoint de webhook com corpo `{ "url": "https://example.com/webhook" }` |
| `POST /v1/admin/acquirer/config` | Configurar sucesso, latência ou modo forçado do adquirente fake |
| `POST /v1/admin/webhooks/deliveries/:id/replay` | Reenfileirar entrega com falha ou na DLQ |

Headers enviados aos endpoints de webhook: `X-LedgerPay-Event`, `X-LedgerPay-Delivery-Id` e `X-LedgerPay-Signature`.

## Schema de dados

O arquivo [`prisma/schema.prisma`](prisma/schema.prisma) define:

- `Merchant`: lojista dono de cobranças e endpoints.
- `Payment`: valor em centavos, moeda, status, chave de idempotência e referência do adquirente.
- `LedgerEntry`: débito ou crédito imutável associado a uma cobrança.
- `WebhookEndpoint`: URL e segredo de assinatura do lojista.
- `WebhookDelivery`: payload, status, tentativas, resposta HTTP e próximo retry.

Os enums Prisma usam valores em maiúsculas. Os campos de data usam `DateTime` (mapeado pelo Prisma para `TIMESTAMP(3)` no PostgreSQL, sem fuso); a aplicação deve tratar os valores como UTC por convenção. Ainda não há migração inicial.

## Rodar a base local

Requisitos: Docker Desktop ou outro runtime Docker compatível e Node.js com Corepack/pnpm para comandos locais.

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps
docker compose logs -f api
```

O Compose atual inicia a API NestJS de scaffold, PostgreSQL e Redis. O serviço Next.js ainda não foi criado. Como não há migração, as tabelas do schema ainda não existem no banco.

Para trabalhar com o código fora do Docker:

```bash
pnpm install
pnpm start:dev
```

Comandos Prisma disponíveis:

```bash
pnpm db:generate
pnpm db:migrate
pnpm db:deploy
```

`db:migrate` e `db:deploy` dependem de uma `DATABASE_URL` válida. Nenhuma migração será aplicada automaticamente pelo Compose.

## Plano de implementação

1. Docker Compose, schema Prisma e primeira migração.
2. `POST` e `GET` de cobranças com idempotência.
3. Ledger na captura.
4. Workers BullMQ para autorização e captura.
5. Webhooks assinados, retry, DLQ e replay manual.
6. Endpoint de timeline.
7. Dashboard Next.js em `/payments/[id]`.
8. Testes de idempotência, equilíbrio do ledger e retry até DLQ.
9. Documentar decisões e preparar o freeze do MVP `v0.1.0`.

## Decisões iniciais (ADR)

### ADR 1 — NestJS e TypeScript para API e workers

**Decisão:** usar NestJS no processo da API e dos workers para manter o ambiente de demonstração simples. Organizar módulos por capacidade de negócio, como cobranças, adquirente, ledger e webhooks.

### ADR 2 — Dinheiro em centavos e ledger append-only

**Decisão:** representar dinheiro como inteiro em centavos. A captura cria dois lançamentos de mesmo valor; saldo não é armazenado nem atualizado diretamente. Isso facilita verificar que débitos e créditos fecham por pagamento.

### ADR 3 — Jobs idempotentes e entrega de webhook com retry

**Decisão:** usar BullMQ/Redis para autorização, captura e entrega de webhooks. Como jobs podem ser executados mais de uma vez, consumidores verificam estado e restrições únicas antes de persistir efeitos. Entregas esgotadas vão para DLQ e podem ser reenfileiradas manualmente.

## Fora do escopo

Cartões reais, PIX, 3DS, KYC, roteamento de múltiplos adquirentes, multi-região, Kubernetes, Terraform, SaaS multi-tenant e ferramentas de load testing.
