# Memória global mínima
Piloto mobile-web-first de motorista: login, viagens, pessoas/encomendas, prioridades, preço R$80 por item, rota por cidades, GPS com aba ativa, despesas opcionais e lucro estimado. Independente do sistema empresarial com reservas/WAHA.
Inv: 1..5 (5 maior), defaults pessoa2/carga1; pickup antes de dropoff; progressão de cidades; carga no caminho permitida; dinheiro em centavos; custo desconhecido != zero; propriedade por user_id; GPS consentido e não garantido em background.
Stack pnpm SvelteKit/Fastify/Postgres/Drizzle/Zod/Leaflet/OSRM/VROOM/IndexedDB; TypeScript. Contratos canônicos ficam em docs/especificacao/contratos/*.md, não reproduzir em task. Contexto mínimo, TDD, 80% cobertura, aceite humano a cada sprint.
