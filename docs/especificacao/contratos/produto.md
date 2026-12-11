# Requisitos e regras de produto — contrato único

## Telas/fluxos
`/login`; `/viagens` (lista/ganho/custo/lucro); `/viagens/nova`; `/viagens/[id]` (pessoas/encomendas); `/viagens/[id]/rota`; `/viagens/[id]/navegar`; `/viagens/[id]/resultado`; `/clientes` (opcional).
Viagem: título opcional, data, local/cidade de início e destino final, estado `rascunho -> planejada -> em_andamento -> concluida`. Uma viagem corresponde a um veículo lógico. Edição de itens/prioridade invalida rota anterior e solicita recálculo; concluída é só leitura.

## Cadastro
Pessoa: `nome_completo`, endereço de buscar, endereço de deixar, prioridade inicial **2**, preço inicial **R$80**. Encomenda: `titulo`, `descricao`, local de pegar, local de entregar, prioridade inicial **1**, preço inicial **R$80**. Cada item individualmente editável, inclusive prioridade [1..5] (5 mais alta) e preço. Locais: texto, cidade, UF, coordenadas quando resolvidas; salvar sem coordenadas é permitido como rascunho, mas não autoriza roteirização real. Cliente recorrente opcional com nome, telefone opcional e endereços favoritos para preencher novos itens.

## Operação
Coleta sempre antes da entrega. Ordem progressiva das cidades e conclusão de paradas relevantes da cidade atual antes de avançar. Prioridade maior antecipa paradas elegíveis, mas entrega de carga já no trajeto pode acontecer antes sem desvio/atraso relevante. Mudanças manuais exigem validação. No mapa, carrinho segue GPS real da página ativa; próxima parada identificada (pessoa/encomenda + ação + endereço), km restantes baseados na rota real, botão de concluir parada; proximidade GPS não conclui parada automaticamente. Acesso à lista de paradas sem mapa.

## Valores e fechamento
`ganho_estimado_cents` = soma de preços dos itens não cancelados; `custo_cents` = soma de despesas **apenas quando informadas ou zero declarado**; `lucro_estimado_cents` = ganho - custo, `null` se custo não informado. Despesa opcional por tipo combustível/alimentação/pedágio/manutenção/outro, descrição e valor; fechamento pode declarar "Sem gastos" expressamente. Nada disso processa pagamento.

## Aceite
Fluxo testável: criar viagem, 2 passageiros e 1 encomenda, prioridades ajustadas, valores editados, gerar sequência válida com mais de uma cidade, ver carrinho GPS se permissão dada, concluir paradas, fechar com/sem gastos; listagem mostra ganhos, custo e lucro/indisponível. Erros/estados vazios devem ter mensagem e opção de correção.
