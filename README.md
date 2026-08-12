# PFT Notification — PFT Microservice

> Worker de e-mails transacionais.

## Visão geral

Worker que **consome eventos de e-mail** (RabbitMQ) e envia e-mails transacionais via **SMTP** (verificação de conta, reset de senha etc.) usando Nodemailer.

## Arquitetura

Hexagonal (Ports & Adapters). Ver [`PFTDocs/architecture/stack.md`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/stack.md).

```
src/
  domain/           # entidades, value objects, enums (puro)
  application/      # casos de uso + ports
  infrastructure/   # adapters: http, ws, persistence, broker, mail, storage
  main.ts           # composition root
test/
  unit/ integration/ e2e/
```

## Stack

- Node.js + NestJS + TypeScript
- Envio: **Nodemailer** (SMTP)
- Broker: RabbitMQ
- Testes: Jest (unit, integration, e2e)

## Requisitos

- Node 20+
- Docker (para testes de integração)

## Rodando local

```bash
npm install
npm run start:dev
```

## Testes

```bash
npm run test          # unitários
npm run test:integration
npm run test:e2e
```

## CI/CD

- CI: lint + testes + cobertura ≥ 80% + build de imagem → GHCR
- CD: deploy automático no tag `v*` (docker compose no VPS)

## Documentação

- Diagramas C4/UML: [`notification.puml`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/c4/level-3/notification.puml), [`auth-signup-email.puml`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/uml/sequence/auth-signup-email.puml)
- Diagramas UML svg: [`PFT_L3_Notification.svg`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/c4/level-3/PFT_L3_Notification.svg), [`PFT_Seq_Signup_Email.svg`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/uml/sequence/PFT_Seq_Signup_Email.svg)
- Contexto para agentes de IA (ADRs aplicáveis, ports/adapters): veja o `AGENTS.md` na raiz deste repositório.
