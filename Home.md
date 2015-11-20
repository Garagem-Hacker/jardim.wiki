Welcome to the jardim wiki!

A ideia é que este projeto seja a base de conhecimento sobre jardins convencionais e hidropônicos autônomos.

Um dia vamos ter os garden shields da GaragemHacker!

História
--------

Este projeto começou com um convite para o GaragemHacker participar do evento Make It Big
organizado pela Aldeia Coworking no mês de Novembro de 2015.

A Natura patrocinou a compra dos eletrônicos!

No dia 11 durante o dia todo duas equipes foram formadas e uma cuidou do jardim, plantas e vasos e outra
ficou encarregada do lado eletrônico da coisa.

O lado eletrônico consiste de sensores, fitas de LEDs e caixas de som que reagem a presença humana.

Durante o dia encontramos problemas desde mau contato até falta de alguns materiais que não tínhamos
pensando ou ainda estavam no correios.

Como perdemos o time de entregar uma interação minima viável no dia demos um passo atras e para evitar sustos
o melhor caminho é o desenvolvimento de placas de circuito para o Arduíno chamadas de shields.

Caracteristicas
---------------

Estas são features pensadas para o jardim:

* `Arduino offline`: A parte da eletrônica que lida com iluminação, som e sensores para ativa-los.
* `Arduino online`: Adicionar conectividade e demais sensores que serão usados na telemetria do jardim.
* `Monitoramento de crescimento`: Raspberry PI com câmera NoIR que também pode ser usada para segurança.
* `Irrigação`: Tornar o jardim humano free!

O que temos?
------------

| Quantidade |	Descrição                                        |
|------------|---------------------------------------------------|
|1	     |Raspberry PI 2	                                 |
|4	     |Arduino	                                         |
|4	     |ESP8266 ESP-01                         	         |
|1	     |Sensor de Umidade e Temperatura	                 |
|1	     |Sensor de Fluxo e Vazão de Água	                 |
|1	     |Módulo Sensor de Som	                         | 
|4	     |Sensor de Distância Ultrassônico	                 |
|2	     |Relé 2 Canais 5v	                                 |
|4	     |Fonte de 12V/1A Conector tipo P4 (plug DC padrão)	 |
|1	     |Cartão micro sd card 16G+	                         |
|1	     |Carregador celular 5V microusb padrão de android 2A| 	
|2	     |Rolos de 5m LED branco nao endereçavel com fonte	 |
|4	     |PIR sensor de movimento	                         |
|2	     |Protoboard (Foram partidas ao meio)	         |


O que precisamos?
-----------------

Para primeira fase que é adicionar LEDs e som.

| Quantidade  |	Descrição                                         |
|-------------|---------------------------------------------------|
|?            |Fios preto e vermelho para segmentar LEDs          |
|2            |Caixas para manter a eletrônica salva do tempo     |
|Pacote com 10|Bornes pequenos com 2, 3 e 4 parafusos             |
|5            |Placas perfuradas tipo ilha                        |
|2            |Buzzers                                            |