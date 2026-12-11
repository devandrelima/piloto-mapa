# Motor de rotas — regras e contrato

## Objetivo
Uma viagem lógica e muitos pickups/dropoffs de pessoas e encomendas. O otimizador faz o caminho por estrada e informa onde ir; não é um simples sort por prioridade.

## Ordem rígida e preferência
1. Resolver coordenadas verificadas de todos os pontos. Geoapify pelo backend com API key opcional; fallback **ponto no mapa ou coordenadas manuais**. Nunca inventar coordenadas.
2. Origem e destino fixados na viagem. Construir corredor rodoviário OSRM (autohospedado) e estimar ordem de cidades de acordo com o sentido do percurso. Cidade encerrada não deve ser reaberta; todos os atendimentos elegíveis por cidade antes de avançar. Se o caso exigir retorno/inviável, retornar erro explicativo `422 ROUTE_CONSTRAINT_VIOLATION`.
3. Cada item tem `pickup` antes de `dropoff`. Pontos já concluídos não podem ser reordenados. Prioridade 1..5 crescente (5 mais urgente); pessoa padrão 2, carga 1. Prioridade afeta a ordem das paradas **elegíveis da cidade**, nunca remove regras rígidas.
4. Entrega de carga baixa prioridade diretamente no caminho pode anteceder pessoa se desvio adicional <=2 min e atraso adicional para passageiro <=2 min (defaults; testes fixam tolerâncias). Carga prioridade 5 pode anteceder passageiro prioridade 2 na mesma cidade se todas as regras forem respeitadas. Não interpretar `priority` do VROOM como "execute primeiro".
5. Usar OSRM `table` para custo rodoviário e `route` para geometria/distância; VROOM pode propor boa sequência dentro de grupos de cidade, mas **a camada própria de regras em packages/optimizer valida e impõe restrições**. Se VROOM falhar, heurística determinística com matriz e logs; nunca declarar rota ótima garantida.
6. Salvar versões imutáveis de rota com stops, km, duração, geometry e warnings. Alterações de itens/prioridades invalidam versão; motorista escolhe recalcular. Ordem manual também passa por validação no backend.
7. Mode real indisponível: 503 ROUTING_UNAVAILABLE. Mode fake só em teste/demo local com rótulo explícito; não mostrar reta como distância rodoviária verdadeira.

## Mapas e GPS
Leaflet com tiles licenciado/atribuição. Não baixar tiles públicos em massa para uso offline. `navigator.geolocation.watchPosition()` após consentimento, HTTPS, **página aberta e ativa**. Mover marcador do carro, usar heading apenas se confiável; mostrar erro de precisão/última atualização e próximo ponto com ação e endereço, distância restante de rota calculada. GPS sozinho não confirma parada; motorista clica concluir. Se desviou, avisar/reotimizar apenas online, sem reordenar realizado e sem reotimização a cada posição. Offline, manter lista de paradas + última rota, mapa pode não estar disponível.

## Casos de teste
Pickup -> dropoff nunca invertidos; Mossoró -> cidade intermediária -> Currais Novos sem retorno; prioridade 5 de carga antecipa conforme elegibilidade; carga prioridade 1 no caminho economiza desvio; cidade fora de direção gera erro; endpoint routing fora do ar retorna 503; mudar prioridade invalida versão; GPS negado mantém lista operacional.
