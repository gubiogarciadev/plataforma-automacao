# Plataforma Inteligente de Automação Corporativa

Motor de automação de processos empresariais em .NET 10: fluxos, integrações, IA nativa e integração com ERP,
com foco em segurança, observabilidade e IA confiável.

> Estado: Fase 0 — repositório criado. O código da Fase 1 começa em dez/2026.

## Stack

.NET 10 · ASP.NET Core 10 (Minimal APIs) · EF Core 10 · SQL Server · xUnit · Azure Pipelines · Azure App Service

## Decisões de arquitetura

Registradas como ADRs em [`docs/adr/`](docs/adr).

## Roadmap

| Fase | Entrega |
| --- | --- |
| 1 | CRUD de Usuário, Fluxo, Nó e Execução; execução sequencial simples |
| CI/CD | Pipeline com testes e deploy no Azure App Service |
| 2–4 | Webhooks e integrações; Clean Architecture e DDD; execução assíncrona por fila |
| 5–7 | Cache e idempotência; containers; infraestrutura como código |
| 8–10 | Nó de IA com evals; RAG; agentes com MCP e aprovação humana |
