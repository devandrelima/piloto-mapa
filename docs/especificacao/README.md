# Piloto Mapa — Especificação executável (v2)
**Estado:** planejamento pronto para agentes; aplicativo ainda não implementado. Metodologia: [Planejamento de Sistemas 2.0](https://github.com/devandrelima/planejamento-de-sistemas).

## Para começar
Leia `00_visao_geral_e_decisoes.md` e `AGENTS.md` (raiz). **Execute somente `sprints/S01/P01.md`**. O agente obtém contexto seletivo usando `scripts/fluxo.py` e cada task JSON do mapa, não uma instrução genérica para desenvolver tudo.
```bash
python3 scripts/fluxo.py --repo . validar
python3 scripts/fluxo.py --repo . prontas
python3 scripts/fluxo.py --repo . contexto S01-P01-T01
```
Antes da S01 não existe aplicação nem comandos pnpm. O agente deve criar isso como tarefa da primeira sprint.

## Fontes canônicas
- Visão e escolhas: `00_visao_geral_e_decisoes.md`
- Requisitos e estados: `contratos/produto.md`
- Modelos e endpoints: `contratos/dados-e-api.md`
- Algoritmo de rotas e GPS: `contratos/rotas.md`
- Paleta e skills de UI: `contratos/design.md`
- Conexão fraca/deploy: `contratos/offline-e-operacao.md`
- Ordem de execução: `plano.json`, `sprints/Sxx/SPRINT.md`, `sprints/Sxx/Pxx.md`, `sprints/Sxx/tasks/Txx.json`
- Contexto seletivo: `memoria/`; progresso humano: `../../ESTADO.json`

## Gate
Cada sprint: versão executável, roteiro de demo, regressão dos fluxos afetados, cobertura alterada >=80%, feedback humano. Checkpoints globais S01 (auth), S03 (rotas), S04 (offline), S05 (final). Nenhuma sprint aprovada inicialmente.
