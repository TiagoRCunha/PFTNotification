# AGENTS.md — PFT Notification

> Contexto para agentes de IA trabalhando neste repositório.

## Bounded context

**E-mails transacionais**: consome eventos (verificação de conta, reset de senha) do RabbitMQ e envia via **SMTP** (Nodemailer). Não decide quando enviar (os produtores decidem); apenas transporta e entrega.

## Stack e estrutura

Node.js + NestJS + TypeScript, arquitetura hexagonal (Ports & Adapters).

```
src/
  domain/           # entidades, value objects, enums, eventos (puro)
  application/      # casos de uso + ports
  infrastructure/   # adapters: http, ws, persistence, broker, mail, storage
  main.ts           # composition root
test/
  unit/ integration/ e2e/
```

Convenções completas em [`PFTDocs/architecture/stack.md`](../PFTDocs/architecture/stack.md).

## Decisões que afetam este serviço (ADRs)

- ADR 0001: Registrar decisões de arquitetura (obrigatório seguir o formato).
- ADR 0005: RabbitMQ transporta **somente** eventos/commands assíncronos — e-mail é assíncrono e tolerante a atraso/duplicidade.
- ADR 0007: logs estruturados JSON (pino) → stdout → Loki/Grafana; `correlationId` propagado dos eventos para rastreabilidade ponta a ponta.

## Contratos usados (@pft/contracts)

- Versão exata no `package.json` (`"@pft/contracts": "x.y.z"` — nunca `latest`).
- DTOs/eventos que este serviço **publica**: — (não publica).
- DTOs/eventos que este serviço **consome**: `UserSignedUp`, `UserPasswordResetRequested` (e eventos de e-mail afins).

## Ports & adapters

| Port | Adapter | Infra |
|---|---|---|
| `EmailConsumerPort` | `RabbitEmailConsumer` | RabbitMQ |
| `MailerPort` | `NodemailerAdapter` | SMTP |
| `TemplateRendererPort` | `TemplateRenderer` | templates de e-mail |

## Comandos

```bash
npm run lint
npm run test            # unitários (ports mockados)
npm run test:integration
npm run test:e2e
```

- Cobertura mínima obrigatória: **80%** (gate no CI).
- TDD: Red (teste do use case) → Green (application) → Refactor (Clean Code/SOLID).
- Consumidores **idempotentes** (entregas duplicadas são possíveis).

## Referências

- Diagramas C4/UML deste serviço em `PFTDocs/architecture/` (ver índice em `PFTDocs/context/README.md`).
- Regras de release: `PFTDocs/templates/service/blueprint.md`.
