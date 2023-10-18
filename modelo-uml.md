## 2.2.1Diagramas de casos de uso (Modelo UML de Casos de Uso)

![](https://cdn-0.plantuml.com/plantuml/png/TP0zJiCn3CNtdCBgH8VUeQNgm5QenFwKk6caV237cH2duIXSZ3H0bJ-8J95_Vi_FtbQ5Q4lHH3uhQI49_gBaWh3LKB8ni5g4zZ5mLYPKij-bdN9sFqKOSrKW-yYqEeMgd42EwOajn8_l4RLoNT6heVuiRJPqjx-mXn0AtIFQZ_Uo7X1ViAKN2OcpufPWFObF9GORElmxPROviWj2ZmrPWuFZgMioUyZd8Wbpuo8BecsnusV48ZEv2GUPBGzdrjR14HxNBSeYbHJBjVw7zn0Pf-aV_NMNGzO56-kFTbVc-JilS6nPYEc4qBEzcIrdrrBy1000)


## 2.2.2Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)

cliente chega no balcão e pede para o atendente para fazer uma recarga de passes no cartão a atendente pede para o cliente a quantidade de passes que ele quer
o clinete informa a quantidade desejável a atendente informa o valor que o cliente precisa pagar 
o cliente efetua o pagamento e o atendente carrega o cartão do cliente

Ator:

Cliente
Atendente


Ações:

Cliente chega ao balcão.
Atendente cumprimenta o cliente.
Cliente solicita recarga de passes no cartão.
Atendente pede ao cliente a quantidade de passes desejada.
O cliente informa a quantidade desejada.
Atendente calcula o valor do ser pago e informa ao cliente.
Cliente efetua o pagamento (em dinheiro ou cartão).
Atendente processa o pagamento e carrega o cartão do cliente com a quantidade de passes solicitados.
Atendente entrega o cartão recarregado ao cliente.
Cliente agradece e deixa o balcão.


@startuml
left to right direction

actor Cliente as c
actor Atendente as a

rectangle "Sistema de Recarga de Passes" {
    c -- (Chegar ao Balcão)
    a -- (Cumprimentar Cliente)
    c -- (Solicitar Recarga de Passes)
    a -- (Pedir Quantidade de Passes)
    c -- (Informar Quantidade)
    a -- (Calcular Valor)
    a -- (Informar Valor)
    c -- (Efetuar Pagamento)
    a -- (Processar Pagamento)
    a -- (Carregar Cartão)
    a -- (Entregar Cartão Recarregado)
    c -- (Agradecer e Sair)
}

@enduml