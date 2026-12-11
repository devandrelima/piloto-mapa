# 0002 — Rotas por cidades e prioridades
Data: 2026-12-11
Status: aceita
Contexto: apenas ordenar globalmente por prioridade causaria retorno entre cidades. VROOM priority não impõe sequência rígida.
Decisão: camada própria com avanço progressivo de cidades, pickup antes de dropoff, exceção "carga no caminho" e urgência 1–5 com 5 maior. Validar propostas do otimizador e da reordenação manual.
Impactos: contratos/rotas.md; S03 e S04; casos de teste determinísticos.
