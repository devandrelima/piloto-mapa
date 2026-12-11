# S05 — Conclusão, despesas e entrega verificável

## Entrega e demonstração
Finalizar viagem com gastos opcionais, painel apresenta lucro estimado/indisponível, guia de deploy e regressão completa.

Pré-requisito: executar tasks desta sprint sobre a anterior aprovada, configuração local em .env (sem segredos versionados). Comandos: `docker compose up -d db && pnpm db:migrate && pnpm dev`; teste via navegador móvel e Playwright com dados fictícios.

## Mapas
- **P01 — Fechamento e números:** S05-P01-T01, S05-P01-T02.
- **P02 — Operação, auditoria e aceite:** S05-P02-T01, S05-P02-T02.

## Qualidade obrigatória
Regressão: `pnpm test`, `pnpm check`, `pnpm build`, `pnpm test:e2e`; cobertura do código novo/alterado >=80%; suíte completa e cobertura global >=80% obrigatórias nesta sprint; Testar erros e estados vazios. Registrar demo e feedback; **aguardar aceite humano**.
