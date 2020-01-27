# Introdução ao Spring Security

Vamos fazer um exemplo prático de autenticação para a nossa API REST. Neste passo vamos fazer a configuração para adicionar as dependências corretas.

Começamos este passo na branch [topicos/t5/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t5/p1), e vamos concluir na branch [topicos/t6/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t6/p1).


# Passo a Passo
1. Adicionar as referências no arquivo _pom.xml_
```
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.security</groupId>
        <artifactId>spring-security-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt</artifactId>
        <version>0.9.1</version>
    </dependency>
```

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t5/p1...topicos/t6/p1)

Siga para o próximo tópico: [Segurança em um API REST](https://github.com/douglasfernandesjr/papSpringBoot/wiki/06_restsecurity)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/01...t05/02)


Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/03...t05/04)



