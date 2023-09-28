Clique no link abaixo para acessar o board no Miro.\
https://miro.com/app/board/uXjVMkhS5vo=/?share_link_id=406772706555

Alguns pontos que nos motivaram a levar a entidade `Cliente` para um agregado apartado do `Pedido` foram:

1. Acomodar no agregado de `Cliente` os value objects `CPF` e `Email`;
2. Acomodar no agregado de `Clientes`, dentro da entidade `Cliente`, a lógica de negócio referente ao disparo do evento de Login para Event Sourcing;
3. Facilitar a implementação do gerenciamento de clientes no Entregável 02, abrindo a possibilidade para que, no código, seja possível hidratar somente o agregado de `Cliente` a partir dos dados na base de dados sem que haja a necessidade de carregar junto dados de `Pedidos`.
