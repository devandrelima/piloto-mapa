# S03 — Rotas reais e otimização por cidade

## Entrega e demonstração
A partir de endereços resolvidos, calcular geometria/quilometragem por estrada e sequência por cidade/prioridade; operador visualiza, corrige e reordena.

Pré-requisito: executar tasks desta sprint sobre a anterior aprovada, configuração local em .env (sem segredos versionados). Comandos: `docker compose up -d db && pnpm db:migrate && pnpm dev`; teste via navegador móvel e Playwright com dados fictícios.

## Mapas
- **P01 — Geocodificação e motor rodoviário:** S03-P01-T01, S03-P01-T02.
- **P02 — Regras customizadas e mapa de rota:** S03-P02-T01, S03-P02-T02.

## Qualidade obrigatória
Regressão: `pnpm test`, `pnpm check`, `pnpm build`, `pnpm test:e2e`; cobertura do código novo/alterado >=80%; suíte completa e cobertura global >=80% obrigatórias nesta sprint; Testar erros e estados vazios. Registrar demo e feedback; **aguardar aceite humano**.
