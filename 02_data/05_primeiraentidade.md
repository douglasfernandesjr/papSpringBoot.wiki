# Primeira Entidade com Spring Data!

Começamos este passo na branch [t02/end](https://github.com/douglasfernandesjr/papSpringBoot/tree/t02/end/project)

Vamos falar sobre Spring data, e sobre acesso a dados.

Referências:
- [Spring Data](https://blog.algaworks.com/spring-data-jpa/)
- [H2](https://www.h2database.com/html/main.html) é um _in-memory database_, vamos utilizar para conseguir fazer os exemplos sem exigir a instalação de um banco de dados específico. 

## Passo a Passo :
1. Configurando dependências no _pom.xml_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/end...t03/01#diff-710b903df855443d92661e8268824f3e).

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

2. Criar a package: _com.example.project.domain.entities_
2. Dentro da package criada, criem uma nova classe _Client_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t2/p1/demo/src/main/java/com/example/demo/model/entities/Client.java)
3. Criar uma nova package: _com.example.demo.repository_
4. Dentro da package criada, criem uma nova interface _ClientRepository_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t2/p1/demo/src/main/java/com/example/demo/repository/ClientRepository.java)
-  Criamos uma interface especifica, que extende as funcionalidades padrões do JPA para a nossa entidade padrão.

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/end...t03/01)


## Passo a Passo 2: 
Completo com o Mapper.

Siga para o próximo tópico: [Primeira Página](https://github.com/douglasfernandesjr/papSpringBoot/wiki/05_primeiraentidade)
