# Segundo End-Point!

Agora vamos criar uma serviço REST para manipular um cadastro.

Começamos este passo na branch [t01/end](https://github.com/douglasfernandesjr/papSpringBoot/tree/t01/end/project)

## Passo a Passo:

1. Criando as entidades.
- Criar a package: _com.example.project.domain_.
- Criar a package: _com.example.project.domain.dto_.
- Criar a package: _com.example.project.domain.dto.request_.
- Dentro da package _com.example.project.domain.dto.request_, criem uma nova classe _ClientCreateRequest_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/t02/01/project/src/main/java/com/example/project/domain/dto/request/ClientCreateRequest.java).
- Criar a package: _com.example.project.domain.dto.response_.
- Dentro da package _com.example.project.domain.dto.response_, criem uma nova classe _ClientResponse_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/t02/01/project/src/main/java/com/example/project/domain/dto/response/ClientResponse.java)..

2. Criando o Serviço.
- Criar a package: _com.example.project.service_.
- Dentro da package _com.example.project.service_, criem uma nova classe _ClientService_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/t02/01/project/src/main/java/com/example/project/service/ClientService.java)

3. Criando o Controller.
- Criar a package: _com.example.project.controller_.
- Dentro da package _com.example.project.controller_, criem uma nova classe _ClientController_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/t02/01/project/src/main/java/com/example/project/controller/ClientController.java)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t01/end...t02/01)

Siga para o próximo tópico: [Validação Rest](https://github.com/douglasfernandesjr/papSpringBoot/wiki/04_restvalidation)
