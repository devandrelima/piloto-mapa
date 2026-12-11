# S02 — Encomendas, prioridades, valores e favoritos

## Entrega e demonstração
Viagem suporta pessoas e cargas, preços/prioridades editáveis, seleção de clientes frequentes e ganho bruto estimado.

Pré-requisito: executar tasks desta sprint sobre a anterior aprovada, configuração local em .env (sem segredos versionados). Comandos: `docker compose up -d db && pnpm db:migrate && pnpm dev`; teste via navegador móvel e Playwright com dados fictícios.

## Mapas
- **P01 — Encomendas e prioridades:** S02-P01-T01, S02-P01-T02.
- **P02 — Clientes frequentes e ganho bruto:** S02-P02-T01, S02-P02-T02.

## Qualidade obrigatória
Regressão: `pnpm test`, `pnpm check`, `pnpm build`, `pnpm test:e2e`; cobertura do código novo/alterado >=80%; global em checkpoint. Testar erros e estados vazios. Registrar demo e feedback; **aguardar aceite humano**.
