# Visão geral e decisões

## Produto, pessoas e resultado
**Piloto Mapa** é um experimento simples de rotas para o motorista de carros de linha. Acesso principalmente por URL em navegador móvel, sem instalar PWA. O operador entra com usuário/senha, cria viagens, registra pessoas e encomendas com endereços, ajusta prioridade e valores, otimiza percurso, navega com carrinho em tempo real no mapa e consulta resultado financeiro estimado. Primeiro incremento demonstrável S01: login -> criar viagem -> cadastrar pessoa -> recarregar e verificar persistência.

## Viabilidade
Repositório inicial vazio, sem legado; uma IA implementadora com aceite humano a cada sprint. Prazo/orçamento não informados; escolher defaults locais/autohospedados, usar API de geocodificação só se houver chave. VPS existente será configurada durante implantação, sem presumir disponibilidade do motor OSM. Escala inicial: 1 motorista lógico por viagem, teste com até 30 itens/60 paradas; multiempresa e distribuição entre carros são do projeto futuro.

| Agora no piloto | Depois, no sistema completo | Não construir aqui |
|---|---|---|
| Login, viagens, pessoas, encomendas, prioridade 1–5, valor item R$80, favoritos de clientes, rota rodoviária por cidades, GPS com aba ativa, eventos de parada, cache de viagem, gastos opcionais e lucro estimado | Reservas públicas, vaga em tempo real, WAHA, multiempresa e permissões, roteirização multifrota, notificações | Cobrança, processamento PIX, notas fiscais, tracking garantido em background, mapas totalmente offline, app nativo ou WASM obrigatório |

## Stack padrão
Monorepo **pnpm**, `apps/web` SvelteKit + TypeScript + Tailwind + Leaflet, `apps/api` Fastify + TypeScript, `packages/shared` Zod, `packages/optimizer` TypeScript. PostgreSQL + Drizzle, cookie de sessão opaco/seguro + senha Argon2id, Docker Compose, OSRM + VROOM autohospedados para rota real, adaptador Geoapify (chave opcional) e fallback de localização manual, Dexie/IndexedDB para dados de viagem offline. Vitest, Playwright e cobertura V8. UI sem fonte externa obrigatória. Sem Docker da roteirização na S01.

## Escolhas fechadas
- **D01** Conta inicial por `BOOTSTRAP_USERNAME`/`BOOTSTRAP_PASSWORD` em ambiente; sem autocadastro. Dados isolados por dono.
- **D02** Viagem = data, origem, destino e roteiro de um veículo/motorista. Estados: rascunho, planejada, em andamento, concluída.
- **D03** Pessoa: nome, coleta, entrega; encomenda: título, descrição, coleta, entrega. Coordenadas exigidas para cálculo real, não para salvar rascunho.
- **D04** Prioridade 1–5, maior é mais urgente; encomenda default 1, pessoa default 2; alterável por item. Carga no caminho pode anteceder pessoa sob tolerância configurada.
- **D05** Preço inicial por item = 8000 centavos (R$80), editável; ganho bruto estimado soma itens não cancelados.
- **D06** Progressão por cidades sem voltar automaticamente, coleta precede entrega, pontos concluídos congelados; roteirização recusa casos inviáveis e informa motivo.
- **D07** GPS no navegador com HTTPS/permissão e página ativa, marcador do veículo, caminho e próxima parada. Não prometer background.
- **D08** Gastos opcionais: custo e lucro são `null` se não declarados; declaração explícita de zero é diferente de "não informado".
- **D09** Mobile-web-first, sem instalação obrigatória; offline parcial, sem atualizar rota no servidor offline.
- **D10** Cor/UX e skills conforme contrato design; frontend-design e web-design-guidelines são recomendações, não instalações presumidas.
- **D11** 5 sprints, 2 mapas por sprint, TDD, cobertura 80%, feedback humano e próxima sprint bloqueada.
- **D12** WAHA, pagamento e reserva pública ficam FORA do piloto, mesmo que pertençam ao sistema empresarial maior.

## Riscos e decisões de fallback
- Sem chave de geocodificação: pin no mapa ou lat/lon inseridos manualmente; nenhuma coordenada inventada.
- Sem OSRM/VROOM preparado: modo mock APENAS para testes/demonstrações rotuladas; em modo real responder 503 com instrução, nunca apresentar linha reta como distância rodoviária.
- GPS negado/HTTP: lista textual de paradas disponível; explicar permissão/HTTPS.
- Sem internet: viagem já sincronizada e fila de ações locais com aviso; reotimização requer servidor.
- Offline/privacidade: proteção de sessão, limpeza local ao logout, retenção curta de dados sensíveis, sem gravação contínua da trilha GPS.

## Sprints
S01 autenticação, CRUD viagem e pessoa ponta a ponta; S02 encomendas, prioridade, valores, favoritos e resumo bruto; S03 endereço verificável e otimização rodoviária por cidades; S04 mapa ao vivo e fila offline; S05 custos/lucro, deploy, teste E2E. Ordem detalhada em `plano.json`. Cada sprint deve rodar e demonstrar funcionalidade real, não só scaffolding.
