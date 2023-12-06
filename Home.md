![diagrama](//www.plantuml.com/plantuml/png/VP2nQiCm48PtFSMHtMCN3oMG3ksM8I_m8rsCGBfBfNCf3NttIjJ5nf1gq_7f-t_TiHgApJavdr0hdL9aCQQxetO6UdiPAOejDz7C8rKhKQPbn1AuiDVTECfLIuPNhcTCo4tw3t9ICMo0RxVKkHH8XOS-A1HWUDM2dThYJH_5lbiuDpNNhUS3ISj53McaQrBOMg73c3ZJVIllXfturjUmF5-rCI3mRrHJ_grt69utVnkfS2E_uDPP9mvFduSrlqjycgCxieGvfny0)![diagrama](//www.plantuml.com/plantuml/png/VP2nQiCm48PtFSMHtMCN3oMG3ksM8I_m8rsCGBfBfNCf3NttIjJ5nf1gq_7f-t_TiHgApJavdr0hdL9aCQQxetO6UdiPAOejDz7C8rKhKQPbn1AuiDVTECfLIuPNhcTCo4tw3t9ICMo0RxVKkHH8XOS-A1HWUDM2dThYJH_5lbiuDpNNhUS3ISj53McaQrBOMg73c3ZJVIllXfturjUmF5-rCI3mRrHJ_grt69utVnkfS2E_uDPP9mvFduSrlqjycgCxieGvfny0)Welcome to the EngSoftl wiki!

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ
### ESCOLA POLITÉCNICA

## Recarga de Passes
...

## Equipe (engenheiro e desenvolvedores):
Ryan Matheus
...

## Local e data

## Introdução

# 1.1 Resumo do Projeto (Descrição textual)

O projeto consiste no desenvolvimento de um sistema de aquisição de passes de transporte público para a Auto Viação. O sistema permitirá aos clientes adquirir passes de transporte de duas maneiras: presencialmente no balcão de atendimento da empresa ou online, por meio de um aplicativo. Os clientes podem escolher a quantidade de passes que desejam adquirir e efetuar o pagamento. O sistema suporta pagamentos em dinheiro, cartão de crédito, débito e PIX.

## 1.2 Plataforma de Desenvolvimento

As tecnologias para o desenvolvimento do sistema podem incluir:
- Linguagens de programação: Dependendo da escolha de tecnologia, como Java, Python, ou outra.
- Banco de dados: MySQL, PostgreSQL ou outro sistema de gerenciamento de banco de dados.
- Frameworks: Pode ser usado um framework de desenvolvimento web, como Django ou Spring Boot.
- Ambiente de desenvolvimento: Um ambiente de desenvolvimento integrado (IDE) compatível com as linguagens de programação escolhidas.

## 1.3 Plataforma de Operação

Os clientes podem utilizar o sistema em diferentes plataformas:
- Presencial: Para a aquisição de passes no balcão de atendimento da empresa.
- Online: Através de um aplicativo para dispositivos móveis ou uma interface web para a compra de passes.

### 1.5.1 Modos de Operação

O sistema oferece dois modos de operação principais:
- Presencial: Os clientes adquirem passes no balcão de atendimento da empresa com o auxílio de um atendente.
- Online: Os clientes usam um aplicativo para dispositivos móveis ou uma interface web para comprar passes de forma digital.

## 1.6 Funções do Produto

Principais funções do sistema:

### Presencial

- R1.1 - Solicitar quantidade desejada de passes: O cliente informa a quantidade de passes que deseja adquirir ao atendente.
- R1.2 - Efetuar pagamento: O cliente paga pelo passe em dinheiro ou cartão ao atendente.

### Online

- R2.1 - Abrir o aplicativo: O cliente acessa o aplicativo usando suas credenciais.
- R2.2 - Logar com seus dados: O cliente faz login com seus dados pessoais.
- R2.3 - Informar o código do cartão: O cliente insere o código do cartão.
- R2.4 - Informar a quantidade desejada de passes: O cliente especifica a quantidade de passes que deseja adquirir.
- R2.5 - Efetuar pagamento: O cliente paga digitalmente por meio de PIX, cartão de crédito ou débito.

## 1.7 Características dos Usuários

Os principais grupos de usuários esperados para o sistema incluem:

- Atendente: Responsável por auxiliar os clientes na compra de passes presencialmente.
- Cliente: Pessoas que desejam adquirir passes de transporte público.
- Nível de Instrução: Variado, dependendo do cliente ou atendente.
- Proficiência em Informática: Varia de acordo com o usuário, mas é esperado um nível básico a avançado de proficiência para o uso do sistema, dependendo da ação (presencial ou digital).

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


### Objetos/Classes
## 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio
## Representação dos principais objetos e classes do sistema e suas relações.

![diagrama](//www.plantuml.com/plantuml/png/VP2nQiCm48PtFSMHtMCN3oMG3ksM8I_m8rsCGBfBfNCf3NttIjJ5nf1gq_7f-t_TiHgApJavdr0hdL9aCQQxetO6UdiPAOejDz7C8rKhKQPbn1AuiDVTECfLIuPNhcTCo4tw3t9ICMo0RxVKkHH8XOS-A1HWUDM2dThYJH_5lbiuDpNNhUS3ISj53McaQrBOMg73c3ZJVIllXfturjUmF5-rCI3mRrHJ_grt69utVnkfS2E_uDPP9mvFduSrlqjycgCxieGvfny0)


## codigo

@startuml
class Cliente {
    - ID: int
    - nome: string
    - endereco: string
    - informacoesPagamento: string
    - informacoesContato: string
}

class Transacao {
    - ID: int
    - dataHora: string
    - tipoPagamento: string
    - qtdPasses: int
    - valorTotal: float
}

class Passagem {
    - tipoPasse: string
    - preco: float
    - validade: int
}

Cliente --> Transacao : realiza
Transacao --> "5x" Passagem : inclui
@enduml








