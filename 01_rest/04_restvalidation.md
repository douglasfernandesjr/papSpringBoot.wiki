# Validação de Segurança

A proposta é adicionar validações para os objetos da nossa API Rest Simples.

Referência: [Spring REST Validation Example](https://www.mkyong.com/spring-boot/spring-rest-validation-example/)

Agora vamos criar uma serviço REST para manipular o nosso cadastro.

Começamos este passo na branch [t02/01](https://github.com/douglasfernandesjr/papSpringBoot/tree/t02/01/project)

Inicialmente foi feita uma limpeza no código para tira arquivos necessários, e referências que não estavam sendo usada, para fazer as mesma alteraçoes veja a [DIFF com a branch anterior](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t7/p3...topicos/t8/p1)

## Passo a Passo 0

Na versão 2.3+ do spring boot, é necessário adicionar a seguinte depedência para usar a validação.

```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

Na versão 2.3+ do spring boot, para exibir as mensagens de erro de validação adicione a seguinte configuração no _application.properties_.

```
server.error.include-message: always
server.error.include-binding-errors: always
```

## Passo a Passo 1

Podemos utilizar as validações da package `javax.validation.constraints` nos nossos modelos de entradas, e para adicionar a validação simples no controller, somente será necessário adicionar a _annotation_ _@Valid_ no parametro de entrada. 

Depois destas alterações, chamadas inválidas irão retornar um objeto padrão de erro especificando as pendências.

1. Altere a classe _ClientCreateRequest_, para adicionar as validações. [DIFF alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/01...t02/02#diff-3717ec34495594a4ff00a297ef9a135b). [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/blob/t02/02/project/src/main/java/com/example/project/domain/dto/request/ClientCreateRequest.java).
2. Altere o controller _ClientController_, para adicionar _@Valid_. [DIFF alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/01...t02/02#diff-13028c985c54679bdf61100e1c06350f) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/t02/02/project/src/main/java/com/example/project/controller/ClientController.java).

Branch final [t02/02](https://github.com/douglasfernandesjr/papSpringBoot/tree/t02/02/project).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/01...t02/02)

Acessem [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html), e tentem fazer uma requisição inválida.

## Passo a Passo 2
Agora vamos fazer um validador customizado, para validar o campo phone do cadastro.

1. Criar a package: _com.example.project.domain.validators_.
2. Dentro da package _com.example.project.domain.validators_, crie uma nova @interface _Phone_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/02...t02/03#diff-2055c3b0cce4b73b31c364f949421a5b).
3. Dentro da package _com.example.project.domain.validators_, crie uma nova classe _PhoneValidator_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/02...t02/03#diff-6b4a090c5d6b0564571a1abc4ec224d3).
4. Atualize o modelo _ClientCreateRequest_, para adicionar a nova validação. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/02...t02/03#diff-3717ec34495594a4ff00a297ef9a135b).

Acessem [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html), e tentem fazer uma requisição inválida.

Branch final [t02/03](https://github.com/douglasfernandesjr/papSpringBoot/tree/t02/03/project).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/02...t02/03)


Pequeno Desafio: Criar um validador para um campo Date, aonde a data deve estar em um range de + ou - 7 dias da data atual.


Siga para o próximo tópico: [Primeira Entidade](https://github.com/douglasfernandesjr/papSpringBoot/wiki/05_primeiraentidade)

