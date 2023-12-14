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

Classes:
Cliente

Atributos: ID, nome, endereço, informações de pagamento (como número de cartão de crédito/debito e chave PIX), informações de contato, etc.
Passagem

Atributos: ID, tipo de passe (mensal, diário, semanal), preço, validade, etc.
Transação

Atributos: ID, data/hora da transação, tipo de pagamento (dinheiro, cartão, PIX), quantidade de passes adquiridos, valor total, etc.

![Screenshot_1](https://github.com/ryankings/EngSoftl/assets/127261627/13dae040-dcab-43c1-96bf-8febd5b1d427)


### Codigo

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

### Casos de Uso Expandidos e Diagramas de atividade

## modelo conceitual

## Cliente:

Atributos: ID do cliente, nome, endereço, informações de contato, forma de pagamento preferencial.
Passe de Transporte:

Atributos: ID do passe, tipo de passe, valor, quantidade disponível.
Método de Pagamento:

Atributos: Tipo de pagamento (dinheiro, cartão de crédito, débito, PIX).
Canal de Venda:

## Atributos: Tipo de canal (presencial, online), informações específicas do canal.

## Relacionamentos:
Um Cliente pode adquirir um ou mais Passe(s) de Transporte.
Um Cliente pode selecionar um Método de Pagamento para efetuar a compra.
A aquisição do Passe de Transporte pode ser realizada presencialmente no balcão de atendimento da empresa ou por meio do aplicativo (Canal de Venda).

## Observações Adicionais:
O sistema deve registrar as transações de compra, incluindo a data, hora, tipo de passe adquirido, método de pagamento selecionado e o cliente envolvido.
Para os pagamentos online, será necessário capturar os detalhes da transação, como número do cartão (no caso de pagamento com cartão de crédito/débito) ou as informações relevantes para o pagamento via PIX.
Esse é um modelo inicial e simplificado do sistema c

### Diagrama de Caso de Uso Expandido:
## Diagrama 1: Interação Inicial do Cliente
![diagrama 1](https://github.com/ryankings/EngSoftl/assets/127261627/45cbe5d9-1d5a-4fb7-845d-e98402a8e0ef)
## Codigo
@startuml

actor Cliente as c
rectangle "Adquirir Passe de Transporte - Presencial" {
  usecase (Compra Presencial) as uc2
  usecase (Selecionar Quantidade) as uc5
  usecase (Selecionar Forma de Pagamento) as uc6
  usecase (Confirmar Pagamento) as uc7
  usecase (Emitir Passe) as uc8

  c --> uc2 : Escolha presencial
  uc2 --> uc5 : No balcão de atendimento
  uc5 --> uc6 : Quantidade selecionada
  uc6 --> uc7 : Forma de pagamento escolhida
  uc7 --> uc8 : Pagamento confirmado
  uc8 --> c : Passe emitido
}

@enduml


## Diagrama 2: Fluxo de Compra Presencial
![d2](https://github.com/ryankings/EngSoftl/assets/127261627/1eb9fc84-58fa-4e55-b613-b17d826fdab4)


## Codigo
@startuml

actor Cliente as c
rectangle "Adquirir Passe de Transporte - Presencial" {
  usecase (Compra Presencial) as uc2
  usecase (Selecionar Quantidade) as uc5
  usecase (Selecionar Forma de Pagamento) as uc6
  usecase (Confirmar Pagamento) as uc7
  usecase (Emitir Passe) as uc8

  c --> uc2 : Escolha presencial
  uc2 --> uc5 : No balcão de atendimento
  uc5 --> uc6 : Quantidade selecionada
  uc6 --> uc7 : Forma de pagamento escolhida
  uc7 --> uc8 : Pagamento confirmado
  uc8 --> c : Passe emitido
}

@enduml


## Diagrama 3: Fluxo de Compra Online
![d3](https://github.com/ryankings/EngSoftl/assets/127261627/c19d3656-ac25-4e09-916a-d75a121552c6)


## Codigo 
@startuml

actor Cliente as c
rectangle "Adquirir Passe de Transporte - Online" {
  usecase (Compra Online) as uc3
  usecase (Realizar Login/Cadastro) as uc4
  usecase (Selecionar Quantidade) as uc5
  usecase (Selecionar Forma de Pagamento) as uc6
  usecase (Confirmar Pagamento) as uc7
  usecase (Emitir Passe) as uc8

  c --> uc3 : Escolha online
  uc3 --> uc4 : Acessar aplicativo
  uc4 --> uc5 : Login/Cadastro realizado
  uc5 --> uc6 : Quantidade selecionada
  uc6 --> uc7 : Forma de pagamento escolhida
  uc7 --> uc8 : Pagamento confirmado
  uc8 --> c : Passe emitido
}

@enduml


### Diagrama de Atividade:
![esse3](https://github.com/ryankings/EngSoftl/assets/127261627/587f658e-7838-4fe5-80aa-c66ba1db126b)
### Codigo
@startuml
start
:Escolher passes;
if (Presencialmente?) then (sim)
  :Ir ao balcão de atendimento;
  :Selecionar quantidade e tipo de passe;
  :Efetuar pagamento;
  if (Pagamento em dinheiro?) then (sim)
    :Realizar pagamento em dinheiro;
  elseif (Pagamento com cartão?) then (sim)
    :Processar pagamento com cartão;
  elseif (Pagamento com PIX?) then (sim)
    :Efetuar pagamento via PIX;
  else (não)
    :Escolher método de pagamento válido;
  endif
else (não)
  :Acessar aplicativo;
  :Selecionar quantidade e tipo de passe;
  :Efetuar pagamento;
  if (Pagamento com cartão?) then (sim)
    :Processar pagamento com cartão;
  elseif (Pagamento com PIX?) then (sim)
    :Efetuar pagamento via PIX;
  else (não)
    :Escolher método de pagamento válido;
  endif
endif
:Confirmar transação;
stop
@enduml

## Valores  para Fatores de Ajuste (FA):
Complexidade do banco de dados: 3
Experiência da equipe: 4
Reusabilidade de código: 3
Conformidade com padrões: 4
Complexidade do sistema: 3
Restrições de tempo: 2
Facilidade de uso: 4

## Cálculo dos Fatores de Ajuste (FA)
FA = 3 + 4 + 3 + 4 + 3 + 2 + 4
FA = 23

## TCF (Technical Complexity Factor)
TCF = 0.01 × FA
TCF = 0.01 × 23
TCF = 0.23

 ## UCP (Use Case Points)
Supondo um UUCP anteriormente calculado de 11:
UCP = 11 × 0.23
UCP ≈ 2.53

## Cálculo do Tempo de Trabalho Estimado
uma produtividade da equipe de 3 UCP por hora:
Tempo de Trabalho = UCP ÷ Produtividade da Equipe
Tempo de Trabalho ≈ 2.53 ÷ 3
Tempo de Trabalho ≈ 0.84 horas

## Estimativa do Custo de Desenvolvimento
 um custo por hora de $100:
Custo de Desenvolvimento = Tempo de Trabalho × Custo por Hora
Custo de Desenvolvimento ≈ 0.84 × $100
Custo de Desenvolvimento ≈ $84






