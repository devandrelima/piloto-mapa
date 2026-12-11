# Piloto Mapa — gestor de viagens e roteiros

Piloto **mobile web first**, com acesso por URL, para registrar viagens, pessoas, encomendas, prioridades e valores; montar rotas por cidade e acompanhar a posição do veículo no mapa durante a viagem.

> **Estado:** somente documentação de planejamento; aplicativo ainda não implementado.

## Para a IA codificadora

Comece por [docs/especificacao/README.md](docs/especificacao/README.md), leia a visão geral e depois execute **S01/P01**. A metodologia usada é a [Planejamento de Sistemas 2.0](https://github.com/devandrelima/planejamento-de-sistemas).

O plano foi dividido em sprints demonstráveis, com aprovação humana obrigatória antes da próxima sprint. O repositório inclui `scripts/fluxo.py` para validar estrutura e preparar o contexto seletivo das tasks.

## Escopo essencial

Login de operador, cadastro de viagens, passageiros e encomendas com dois endereços, prioridade editável de 1 a 5, preço inicial R$ 80 por item, cálculo de percursos e sequência de paradas, modo viagem com GPS ao vivo, registro de gastos opcional e receita/custos/lucro estimados por viagem. Favoritos de clientes são conveniência, não obrigatoriedade para criar paradas.

Não inclui reservas públicas, WAHA, cobrança digital, vagas em tempo real ou aplicativo nativo — esses pertencem ao sistema maior, não a este piloto.
