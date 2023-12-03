### Representar a modelagem do Sistema de uma Pizzaria utilizando o BPMN :

* O cliente escolhe a pizza e encomenda a pizza. Dois eventos podem acontecer depois da encomenda, o cliente vai ficar esperando a pizza e se passar de 60 minutos ele vai ligar para cancelar o pedido, ou a pizza vai ser entregue dentro dos 60 min. 

* O atendente registra o pedido, emite uma comanda  de pedido em duas vias ao mesmo tempo .

* Encaminha a 1ª via do pedido para o Despachante de Pedidos que emite a nota fiscal, verifica um motoboy disponível e registra o número da nota fiscal e o nome do motoboy. Depois espera a pizza ficar pronta;

* Encaminha a 2ª via do pedido para o pizzaiolo. Este prepara a pizza, coloca no forno, espera 10 minutos, tira a pizza do forno, coloca na embalagem, registra pedido atendido e encaminha a pizza e pedido atendido para o Despachante de Pedidos.

* O Despachante de Pedidos assim que recebe a pizza e o pedido atendido, anexa a nota fiscal no pedido e entrega pizza, pedido e NF para o Motoboy que verifica o destino da entrega e faz a entrega da pizza para o cliente.

Obs:  O Motoboy é um serviço terceirizado da pizzaria


![Sistema de uma Pizzaria BPMN AVANÇADA](https://github.com/beagunji/Modelagem-de-Negocios/assets/110856820/9ceb1aa5-ef9c-44f0-a110-06ae10a38cea)



