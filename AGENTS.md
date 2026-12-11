# Instruções aos agentes — Piloto Mapa
- Esta é uma especificação executável (Planejamento de Sistemas 2.0). Comece por `docs/especificacao/README.md`; execute somente S01/P01 inicialmente.
- Antes de codificar: `python3 scripts/fluxo.py --repo . validar`; para cada task: `python3 scripts/fluxo.py --repo . contexto S01-P01-T01` (substitua o ID). Não carregue todo o repositório por padrão.
- TDD: teste que falha, implementação, testes/regressão/lint/check/build, cobertura >=80% do código novo/alterado em cada sprint. Suíte global e cobertura >=80% em checkpoints. Não alegar testes executados sem evidência.
- Entregar demonstração real a cada sprint e aguardar aceite explícito para próxima. Só integrador altera `ESTADO.json`.
- Skills frontend recomendadas: `frontend-design` (Anthropic) e `web-design-guidelines` (Vercel). Antes de cada task de UI, verificar skills realmente instaladas; sem instalação, seguir contrato visual e revisão manual.
- Backend é fonte da verdade. Não expor dados de outros usuários; não criar credenciais fixas, pagamentos, WAHA ou rastreamento em segundo plano. Valores em centavos; coleta antes da entrega; progressão de cidades sem retorno automático.
- Bloqueios externos de mapa/geocoder devem virar mensagens claras e fallback manual. Não inventar GPS/rota/quilometragem nem disparar chamada para serviço de demonstração como se fosse produção.
