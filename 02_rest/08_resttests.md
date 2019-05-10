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
[DIFF final](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p3...topicos/t9/p1#diff-ccc2febc9b7f61dc3245e949678d33cb) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/pom.xml).

2. Altere o arquivo _ApiClientController_, para corrigir o retorno da API. [DIFF final](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p3...topicos/t9/p1#diff-ccc2febc9b7f61dc3245e949678d33cb) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/main/java/com/example/demo/controller/ApiClientController.java).
3. Altere o arquivo _TokenAuthenticationService_, para separar o metódo de criação de tokens. [DIFF final](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p3...topicos/t9/p1#diff-52e7db46aace88b4c5b84977209417e1) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/main/java/com/example/demo/security/service/TokenAuthenticationService.java) .
4. A partir deste ponto todas as alterações serão dentro da para _test_.
5. Altere o arquivo _DemoApplicationTests.java_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/test/java/com/example/demo/DemoApplicationTests.java).
6.  Criar a package: _com.example.demo.controller_.
7.  Dentro da package _com.example.demo.controller_, criem uma nova classe _ApiClientControllerTest_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/test/java/com/example/demo/controller/ApiClientControllerTest.java).
8.  Criar a package: _com.example.demo.fixture_.
9.  Dentro da package _com.example.demo.fixture_, criem uma nova classe _ClientCreateTemplateLoader_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/test/main/java/com/example/demo/fixture/ClientCreateTemplateLoader.java).
10.  Dentro da package _com.example.demo.fixture_, criem uma nova classe _FixtureLoader_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/test/main/java/com/example/demo/fixture/FixtureLoader.java).
11.  Criar a package: _com.example.demo.service_.
12.  Dentro da package _com.example.demo.service_, criem uma nova classe _TokenProvider_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t9/p1/demo/src/test/main/java/com/example/demo/service/TokenProvider.java).

Branch final [topicos/t9/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t9/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p3...topicos/t9/p1)
