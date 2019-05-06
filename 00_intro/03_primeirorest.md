# Primeira Entidade!

Agora vamos criar uma serviço REST para manipular o nosso cadastro.

Começamos este passo na branch [topicos/t3/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t3/p1), e vamos concluir na branch [topicos/t4/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t4/p1).

## Passo a Passo:
1. Dentro da package _com.example.demo.model.request_, criem uma nova classe _ClientUpdateRequest_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t4/p1/demo/src/main/java/com/example/demo/model/request/ClientUpdateRequest.java).
2.  Criar a package: _com.example.demo.exceptions_.
3.  Dentro da package criada, crie uma nova classe _DataNotFoundException_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t4/p1/demo/src/main/java/com/example/demo/exceptions/DataNotFoundException.java).
4.  Criar a package: _com.example.demo.configuration_.
5.  Dentro da package criada, crie uma nova interface _ClientProjection_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t4/p1/demo/src/main/java/com/example/demo/model/projections/configuration/ClientProjection.java).
4.  Criar a package: _com.example.demo.model.projections_.
5.  Dentro da package criada, crie uma nova classe _ProjectionConfiguration_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t4/p1/demo/src/main/java/com/example/demo/configuration/ProjectionConfiguration.java).
6. Vamos atualizar a classe _ClientService_. [DIFF com atualização](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t3/p1...topicos/t4/p1#diff-2480a62f758de246871148a15a24cacf) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t4/p1/demo/src/main/java/com/example/demo/service/ClientService.java).
7. Dentro da package  _com.example.demo.controller_, criem uma nova classe _ApiClientController_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t3/p1/demo/src/main/java/com/example/demo/controller/ClientController.java).


Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t3/p1...topicos/t4/p1)

Siga para o próximo tópico: [Primeiro Rest](https://github.com/douglasfernandesjr/papSpringBoot/wiki/04_swagger)
