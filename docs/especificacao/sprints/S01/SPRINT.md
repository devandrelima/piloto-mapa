# S01 — Login, viagens e primeira pessoa

## Entrega e demonstração
Com login seguro, usuário cria uma viagem, cadastra pessoa, recarrega e a encontra persistida.

Pré-requisito: executar tasks desta sprint sobre a anterior aprovada, configuração local em .env (sem segredos versionados). Comandos: `docker compose up -d db && pnpm db:migrate && pnpm dev`; teste via navegador móvel e Playwright com dados fictícios.

## Mapas
- **P01 — Fundação e autenticação:** S01-P01-T01, S01-P01-T02.
- **P02 — Primeiro fluxo utilizável:** S01-P02-T01, S01-P02-T02.

## Qualidade obrigatória
Regressão: `pnpm test`, `pnpm check`, `pnpm build`, `pnpm test:e2e`; cobertura do código novo/alterado >=80%; suíte completa e cobertura global >=80% obrigatórias nesta sprint; Testar erros e estados vazios. Registrar demo e feedback; **aguardar aceite humano**.
