# Teste Unitários

Vamos configurar o projeto para executar testes automatizados em nossa aplicação. 

Começamos este passo na branch [topicos/t9/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t8/p3).  

## Passo a Passo

1. Altere o _pom.xml_, para adicionar as dependências:
```
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
            <exclusions>
                <exclusion>
                    <groupId>junit</groupId>
                    <artifactId>junit</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
		    <!-- Bibliotecas adicionais para teste -->
        <dependency>
            <groupId>br.com.six2six</groupId>
            <artifactId>fixture-factory</artifactId>
            <version>3.1.0</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.jcabi</groupId>
            <artifactId>jcabi-matchers</artifactId>
            <version>1.4</version>
            <scope>test</scope>
        </dependency>
```
[Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t8/demo/pom.xml).

2. Altere o arquivo _ApiClientController_, para corrigir o retorno da API. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/main/java/com/example/demo/controller/ApiClientController.java).
3. Altere o arquivo _TokenAuthenticationService_, para separar o metódo de criação de tokens. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/main/java/com/example/demo/security/service/TokenAuthenticationService.java).
4. A partir deste ponto todas as alterações serão dentro da para _test_.
5. Altere o arquivo _DemoApplicationTests.java_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/test/main/java/com/example/demo/DemoApplicationTests.java).
6.  Criar a package: _com.example.demo.controller_.
7.  Dentro da package _com.example.demo.controller_, criem uma nova classe _ClientController_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/test/main/java/com/example/demo/controller/DemoApplicationTests.java).
6.  Criar a package: _com.example.demo.controller_.
7.  Dentro da package _com.example.demo.controller_, criem uma nova classe _ClientController_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/test/main/java/com/example/demo/controller/DemoApplicationTests.java).

Terminar .... 
  
Branch final [topicos/t9/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t9/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p3...topicos/t9/p1)


Siga para o próximo tópico: [Spring Security](https://github.com/douglasfernandesjr/papSpringBoot/wiki/08_resttests)
  
  
        modified:   demo/pom.xml
        modified:   demo/src/main/java/com/example/demo/controller/ApiClientController.java
        modified:   demo/src/main/java/com/example/demo/security/service/TokenAuthenticationService.java

        modified:   demo/src/test/java/com/example/demo/DemoApplicationTests.java
        new file:   demo/src/test/java/com/example/demo/controller/ApiClientControllerTest.java
        new file:   demo/src/test/java/com/example/demo/fixture/ClientCreateTemplateLoader.java
        new file:   demo/src/test/java/com/example/demo/fixture/FixtureLoader.java
        new file:   demo/src/test/java/com/example/demo/service/TokenProvider.java