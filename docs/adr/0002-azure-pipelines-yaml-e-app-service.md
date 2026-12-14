# 0002 — Azure Pipelines em YAML com deploy no Azure App Service

- **Data:** 2026-12-13
- **Status:** aceita

## Contexto

O código fica em Git (GitHub). No trabalho, o ambiente é Azure DevOps com TFVC, pipelines clássicos
e publicação em Azure App Service. A Microsoft recomenda Git e concentra o investimento novo nele;
o TFVC só aceita pipelines clássicos.

## Decisão

CI/CD com Azure Pipelines em YAML (`azure-pipelines.yml` versionado), conexão com o Azure por
service connection com workload identity federation (sem segredos) e deploy em Azure App Service
com slot de staging.

## Alternativas consideradas

- GitHub Actions — boa opção, mas não exercita a ferramenta usada no trabalho.
- Pipeline clássico — é o que o trabalho usa com TFVC; será praticado num exercício separado, não aqui.

## Consequências

- O que for aprendido aqui transfere para o trabalho (mesmas tarefas, conexões e App Service).
- O pipeline fica versionado junto com o código e revisável em pull request.
