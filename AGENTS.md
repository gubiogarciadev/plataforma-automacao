# AGENTS.md — Plataforma Inteligente de Automação Corporativa

Instruções para agentes de código (Claude Code e outros). Este arquivo é a fonte única;
o CLAUDE.md apenas o importa. Atualize-o sempre que uma decisão, convenção ou armadilha nova surgir.

## Estado atual

- Fase: 0 — repositório criado em 13/12/2026. Ainda não há código.
- Próximo passo: Fase 1 (CRUD de Usuário, Fluxo, Nó e Execução, com execução sequencial simples).
- Este projeto também é o laboratório de estudos do autor. Clareza e explicação valem mais que velocidade.
  Anotações de estudo e o Diário ficam no repositório `estudos-carreira`, não aqui.

## Visão (resumo)

Motor de automação de processos empresariais com quatro pilares: fluxos, integrações,
IA nativa e integração com ERP. Profundidade (segurança, observabilidade, IA confiável)
vale mais que quantidade de conectores.

## Stack decidida

- .NET 10 (LTS), C# 14, ASP.NET Core 10 com Minimal APIs.
- EF Core 10 + SQL Server.
- Testes: xUnit; integração com WebApplicationFactory e Testcontainers.
- CI/CD: Azure Pipelines em YAML (`azure-pipelines.yml`); deploy em Azure App Service.
- Organização inicial em vertical slice (por feature). Clean Architecture só na Fase 3 (ver ADR 0001).

## Estrutura

```
src/         # código da aplicação
tests/       # testes de unidade e integração
docs/adr/    # decisões de arquitetura
```

## Comandos

<!-- Atualizar quando a solução existir -->
- Build: `dotnet build`
- Testes: `dotnet test`
- Formatação: `dotnet format --verify-no-changes`

## Convenções

- Identificadores do domínio em português sem acento (ex.: `Execucao`, `Fluxo`).
- `<Nullable>enable</Nullable>` em todos os projetos.
- Membros começam `private`; abrir só o necessário.
- Commits pequenos, mensagem no imperativo, um assunto por commit.
- Toda decisão de peso vira um ADR em `docs/adr/`, a partir de `0000-modelo.md`.

## Regras para o agente (nível de autonomia atual: N0/N1)

- Antes de escrever código, apresente um plano curto e espere aprovação.
- Prefira a solução mais simples que atende ao requisito. Não adicione camadas,
  pacotes ou padrões que não foram pedidos. Se achar que precisam, pergunte.
- Explique o porquê das escolhas não óbvias.
- Todo comportamento novo vem com teste.
- Nunca faça commit, push ou alteração fora da pasta do projeto.
- Nunca coloque segredos, connection strings reais ou dados de clientes no código.

## Definição de pronto

- [ ] Compila sem warnings novos
- [ ] Testes passando, com teste novo para o comportamento novo
- [ ] Formatação verificada
- [ ] Sem segredos no diff
- [ ] Eu entendo e consigo explicar cada linha

## Armadilhas conhecidas

<!-- Adicionar aqui cada problema que custou tempo, com a solução -->
- (nenhuma ainda)
