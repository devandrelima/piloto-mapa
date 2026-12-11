# Briefing visual e skills frontend — Estrada Clara
**Dispositivo prioritário:** navegador Android/iPhone 320–430px; desktop adaptativo, não desktop-first. Contexto motorista com sol, toques grandes e conectividade fraca. Layout objetivo, claro, sem "cara de IA" e sem enfeites caros.

| Token | Cor | Aplicação |
|---|---|---|
| background | #F5F8F7 | fundo |
| surface | #FFFFFF | superfícies |
| text | #192A2D | títulos/textos |
| muted | #60747A | apoio |
| primary | #08756D | CTAs, rota |
| primary-dark | #07564F | interação |
| accent | #D58A32 | alerta de prioridade |
| success | #167D54 | concluído |
| danger | #B83D39 | erro |
| border | #D8E3E1 | divisores |
| gps-car | #1463AA | carrinho no mapa |

Fonte system-ui/-apple-system/Segoe UI sem requisição externa obrigatória. Tipografia tabular para R$, vagas e km. Raio 10px em input, 14px cards, sombras discretas, espaços de 4/8/12/16/24. Ícones Lucide tree-shaking; não baixar fontes/ícones completos. Área de toque >=44px, foco visível, contraste WCAG AA, reduced motion.

## Telas e estados
Login, viagens e CTA Nova viagem, formulário viagem, cadastro pessoa/carga, prioridade 1–5, lista de paradas, mapa em destaque no Modo Viagem, próxima parada legível e "Concluir parada" grande, fechamento financeiro. Sempre mostrar: vazio, carregando, erro, sem internet, sessão expirada, GPS negado, geocoding não encontrado, rota inviável, sincronização pendente e custo não informado. Equivalente textual para todo mapa. Não esconder ações atrás de hover. Mapas/geocoder lazy-load; login/listagem com mínimo JS.

## Skills RECOMENDADAS, não presumir instaladas
1. **frontend-design**, Anthropic — https://github.com/anthropics/skills/tree/main/skills/frontend-design ; instalação opcional pelo executor: `npx skills add anthropics/skills --skill frontend-design`. Para direção estética coerente e UI não genérica.
2. **web-design-guidelines**, Vercel Labs — https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines ; instalação opcional: `npx skills add vercel-labs/agent-skills --skill web-design-guidelines`. Para revisão de acessibilidade e UX.

Toda task `kind:interface` deve *verificar skills realmente disponíveis no ambiente de execução*, selecionar somente as presentes e documentar fallback sem inventar instalação. Revisão visual em 320/375/430/768/1280px, teclado e screenshot se possível. Não tornar skill externa requisito para app compilar.
