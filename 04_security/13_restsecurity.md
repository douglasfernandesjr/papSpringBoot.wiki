# Segurança em um API REST

A proposta é a configuração e criação de um API REST, com a possibilidade de cadastro de usuário.

Não será abordado a autenticação através que cookie, para um exemplo [siga este tutorial](https://blog.algaworks.com/spring-security/).

Começamos este passo na branch [topicos/t6/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t6/p1).

## Passo a Passo 1
Vamos começar pela estrutura de cadastro de usuários, criandos os modelos, o repositório e o serviço.

1. Dentro da package _com.example.demo.model.entities_, criem uma nova classe _User_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p1/demo/src/main/java/com/example/demo/model/entities/User.java).
2. Dentro da package _com.example.demo.model.request_, criem uma nova classe _UserCreateRequest_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p1/demo/src/main/java/com/example/demo/model/request/UserCreateRequest.java).
3.  Criar a package: _com.example.demo.model.security_.
4.  Dentro da package criada, crie uma nova classe _CustomLoginUser_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p1/demo/src/main/java/com/example/demo/model/security/CustomLoginUser.java).
5. Dentro da package _com.example.demo.repository_, criem uma nova classe _UserRepository_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p1/demo/src/main/java/com/example/demo/repository/UserRepository.java).
6. Dentro da package _com.example.demo.service_, criem uma nova classe _UserService_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p1/demo/src/main/java/com/example/demo/service/UserService.java).

Branch final [topicos/t7/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t7/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t6/p1...topicos/t7/p1)

## Passo a Passo 2
Neste ponto, caso tentem acessar a aplicação ela irá exibir a tela de login padrão do spring boot. Vamos então configurar a autenticação da aplicação para exibir uma tela de cadastro de usuários, e permitir o acesso ao swagger sem autenticação. 

1. Criar a package: _com.example.demo.security.config_.
2. Dentro da package criada, crie uma nova classe _WebSecurityConfig_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p2/demo/src/main/java/com/example/demo/security/config/WebSecurityConfig.java).
3. Dentro da package _com.example.demo.controller_, crie uma nova classe _UserController_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p2/demo/src/main/java/com/example/demo/controller/UserController.java).
4. Dentro da pasta de templates, crie o arquivo _userAdd.html_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p2/demo/src/main/resources/templates/userAdd.html).
5. Atualize o controller _ClientController_, para não utilizar a rota principal (/). [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p2/demo/src/main/java/com/example/demo/controller/ClientController.java).
6. Atualize o modelo _UserCreateRequest_, para ajustar a mensagem de erro. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p2/demo/src/main/java/com/example/demo/model/request/UserCreateRequest.java).

Branch final [topicos/t7/p2](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t7/p2).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t7/p1...topicos/t7/p2)

## Passo a Passo 3

Agora vamos configurar a estrutura de autenticação, usando um autenticador próprio.

1. Dentro da package _com.example.demo.model.request_, crie uma nova classe _LoginRequest_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p3/demo/src/main/java/com/example/demo/model/request/LoginRequest.java).
2. Criar a package: _com.example.demo.security.service_.
3. Dentro da package _com.example.demo.security.service_, crie uma nova classe _AuthProviderService_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p3/demo/src/main/java/com/example/demo/security/service/AuthProviderService.java).
4. Dentro da package _com.example.demo.security.service_, crie uma nova classe _TokenAuthenticationService_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p3/demo/src/main/java/com/example/demo/security/service/TokenAuthenticationService.java).
5. Criar a package: _com.example.demo.security.filters_.
6. Dentro da package _com.example.demo.security.filters_, crie uma nova classe _JWTAuthenticationFilter_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p3/demo/src/main/java/com/example/demo/security/filters/JWTAuthenticationFilter.java).
7. Dentro da package _com.example.demo.security.filters_, crie uma nova classe _JWTLoginFilter_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p3/demo/src/main/java/com/example/demo/security/filters/JWTLoginFilter.java).
8. Atualizar o arquivo _WebSecurityConfig_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t7/p3/demo/src/main/java/com/example/demo/security/config/WebSecurityConfig.java).

Branch final [topicos/t7/p3](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t7/p3).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t7/p2...topicos/t7/p3)

Siga para o próximo tópico: [Validação em REST](https://github.com/douglasfernandesjr/papSpringBoot/wiki/07_restvalidation)