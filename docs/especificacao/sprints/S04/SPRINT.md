# S04 — Navegação ao vivo e resiliência à internet fraca

## Entrega e demonstração
Em navegador aberto, GPS move o carrinho, indica para onde ir, registra paradas e continua com lista/eventos pendentes sem conexão.

Pré-requisito: executar tasks desta sprint sobre a anterior aprovada, configuração local em .env (sem segredos versionados). Comandos: `docker compose up -d db && pnpm db:migrate && pnpm dev`; teste via navegador móvel e Playwright com dados fictícios.

## Mapas
- **P01 — Mapa GPS e avanço de paradas:** S04-P01-T01, S04-P01-T02.
- **P02 — Cache seletivo e recuperação:** S04-P02-T01, S04-P02-T02.

## Qualidade obrigatória
Regressão: `pnpm test`, `pnpm check`, `pnpm build`, `pnpm test:e2e`; cobertura do código novo/alterado >=80%; suíte completa e cobertura global >=80% obrigatórias nesta sprint; Testar erros e estados vazios. Registrar demo e feedback; **aguardar aceite humano**.
