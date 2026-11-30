# Construction Manager

Sistema para gestão de compras de obras: projetos, membros, fornecedores, itens por categoria e pedidos de compra. Monolito em Node.js e React, organizado com DDD e CQRS.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Back-end | Node.js 24, TypeScript, Express 5 |
| Banco | PostgreSQL 15 com Drizzle ORM |
| Front-end | React + Vite |
| Validação e logs | Zod, Pino |
| Autenticação | JWT |
| Testes | `node:test` |
| Infra | Docker e Docker Compose |

## Arquitetura

- **Monolito modular:** um único processo Express serve a API e, em produção, o build do front-end.
- **DDD:** o back-end é dividido em módulos por bounded context (`users`, `projects`, `agent`).
- **CQRS lógico:** escrita passa por `domain/` e `repository/`; leitura passa por `query/` e `assembler/`, sem carregar agregados.
- **Regras de arquitetura no lint:** regras de ESLint próprias (`tools/eslint-rules`) impedem imports entre módulos, uso de repositório no read model, acesso direto a `process.env` e outros desvios dos padrões.

A documentação completa está em [`docs/`](docs/): arquitetura, modelo de dados, padrões de código e guia de revisão.

## Modelo de dados

Usuários participam de projetos com um papel. Cada projeto tem fornecedores e itens (agrupados por categoria), e cada pedido liga um item a um fornecedor com quantidade, preço e status. O diagrama completo está em [`docs/database-model.md`](docs/database-model.md).

## Como rodar

Pré-requisitos: Node.js 24+ e Docker.

```bash
git clone https://github.com/GuilhermeHenrique659/construction-manager.git
cd construction-manager
cp .env.example .env        # ajuste as variáveis
docker compose up -d postgres
npm install
npm run db:migrate
npm run dev                 # API em http://localhost:3000 e front-end em http://localhost:5173
```

## Scripts

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Sobe back-end e front-end em modo desenvolvimento |
| `npm test` | Roda os testes |
| `npm run lint` | Roda o ESLint com as regras de arquitetura |
| `npm run typecheck` | Checa os tipos |
| `npm run db:generate` / `db:migrate` | Gera e aplica migrations |
