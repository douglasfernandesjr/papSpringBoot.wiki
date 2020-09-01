# Hello world!

## Configurando o Ambiente

**Somente se não fez isso antes**

## Nota: Importante
Este projeto foi criado com a versão 8 do Java.

Muita coisa mudou deste que ele foi feito.

É possível executar o tutorial usando versões mais atuais do Java, como o Java 11. 

### JDK

Primeiro instale o JDK [Link para página de download](https://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html)

### Variáveis de Ambiente - Windows

Este passo irá mudar dependendo do seu sistema operacional.

Configure as seguintes variáveis de Ambiente:
- JAVA_HOME : caminho para o jdk ( por exemplo : C:\Program Files\Java\jdk1.8.0_211) ( mude jdk1.8.0_211 para a versão do seu PC)
- JAVA_JRE : caminho para o jre ( por exemplo C:\Program Files\Java\jre1.8.0_211) ( mude jre1.8.0_211 para a versão do seu PC)
- No Windows, também adicione no PATH: adicionar:
%JAVA_JRE%\bin
%JAVA_HOME%\bin

### IDE

Escolha algum IDE, e a instale, para desenvolver a sua aplicação, algumas opções:
- Eclipse
- Intellij
- VsCode

Para o VSCode Algumas extensões necessárias:
- Spring Boot Tools
- Spring Initializr
- Spring Boot Dashboard
- Lombok Annotations Support for VS Code
- Java Extension Pack
- [Mais Informações](https://code.visualstudio.com/docs/java/java-spring-boot)


Para começar, vou listar alguns links importantes:

- [Site Oficial do Spring](https://spring.io)
- [Site do projeto Spring Boot](https://spring.io/projects/spring-boot#overview)
- [Spring Initializr](https://start.spring.io)
- [Site Oficial de Guias](https://spring.io/guides)
- [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service)

## Criando o Projeto

Vamos inicializar o projeto usando o [Spring Initializr](https://start.spring.io), criando um projeto com a seguinte configuração.

- **Project**: Maven Project
- **Language**: Java
- **Spring Boot**: 2.1.11
- **Project Metadata / Artifact**: project
- **Project Metadata / Packaging**: Jar
- **Project Metadata / Java Version**: 8
- **Dependencies** : Web, Lombok


Após a criação do projeto ele deve ficar como na branch [t01/01](https://github.com/douglasfernandesjr/papSpringBoot/tree/t01/01/project)


Ao executar o projeto, e acessar o endereço [http://localhost:8080/](http://localhost:8080/), deve exibir a mensagem: "Whitelabel Error Page", pois ainda não criamos nenhum controller.

Siga para o próximo tópico: [Primeiro EndPoint](https://github.com/douglasfernandesjr/papSpringBoot/wiki/01_endpoint)
