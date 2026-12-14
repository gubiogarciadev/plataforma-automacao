# 0001 — Vertical slice antes de Clean Architecture

- **Data:** 2026-12-13 (decisão original: jul/2026)
- **Status:** aceita

## Contexto

O projeto começa pequeno (CRUD de Usuário, Fluxo, Nó e Execução) e também serve de laboratório de estudo.
Camadas e abstrações antecipadas aumentam o código sem resolver um problema real nesta fase.

## Decisão

Organizar o código por feature (vertical slice) até a Fase 3. A refatoração para Clean Architecture e DDD
acontece na Fase 3, quando o motor de execução de fluxos tiver regras de domínio suficientes para justificá-la.

## Alternativas consideradas

- Clean Architecture desde o início — mais arquivos e indireção antes de existir domínio para proteger.
- Tudo em `Program.cs` — simples demais para crescer até a Fase 2.

## Consequências

- Mais rápido começar e mais fácil de entender agora.
- A Fase 3 terá uma refatoração planejada; testes de integração das features precisam existir antes dela.
