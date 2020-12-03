# Unit Test

Agora a ideia é gerar unit tests simples.

Começamos este passo na branch [t03/end](https://github.com/douglasfernandesjr/papSpringBoot/tree/t03/end/project)

Todos os testes são feitos project/src/test/java/. Aonde teremos que criar novamente todas as packages.

A proposta é testar de formar isolada cada classe que criamos, sem considerar suas dependências.

## Unit Test - Qualquer Classe

**Importante**: Na versão que este passo a passo foi feito, era usado o Junit4 por padrão no Spring Boot. Para seguir este passo a passo, será necessário excluir as seguintes linhas:

```
	<exclusions>
		<exclusion>
			<groupId>org.junit.vintage</groupId>
			<artifactId>junit-vintage-engine</artifactId>
		</exclusion>
	</exclusions>
```

Na versão 2.4+ no spring boot, adicione as seguintes linhas no pom.xml, e as exclusões anteriores não são necessárias.
```
<dependency>
    <groupId>org.junit.vintage</groupId>
    <artifactId>junit-vintage-engine</artifactId>
    <scope>test</scope>
    <exclusions>
        <exclusion>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```



_Assim que der, atualizo o tutorial :/_


1. Vamos ajustar as nossos modelos, para facilitar os testes.
- Altere a classe _ClientResponse.java_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-e025e1a156453d90e69f136c8f794070).
- Altere a classe _Client.java_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-a4e2cadf2de37145ff05b922d1df0725).

Agora todas as alterações serão feitas na pasta _project/src/test/java_. Todas as packages devem ser criadas novamente.

2. Altere a classe ProjectApplicationTests [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-bf2a7df7a94a239c90672cff82b8eef1).
    - Tenha certeza que a classe, e o função contextLoads, estão como _public_.
3. Na package _com.example.project.configuration_ crie a classe _MapperConfigTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-cf201eddef4e9a5f0c040ece8b31c417).
4. Na package _com.example.project.configuration_ crie a classe _SwaggerConfigTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-578df5841d0eee033679192a81e782af).
5. Na package _com.example.project.domain.mapper_ crie a classe _ClientMapperTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-ebea21dcad4e5dd5554bc14ffb6d2000).
6. Na package _com.example.project.domain.validators_ crie a classe _PhoneValidatorTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-dd95b00a55c27a0d5e0a7eff0ad64337).

Desafio: Criar o teste unitário para o validador de data.


Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01)

## Unit Test - Services

1. Na package _com.example.project.service_ crie a classe _ClientServiceTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/01...t04/02#diff-d110f71ee0fc5be16557d339045298eb).


Desafio: Completar os testes unitários da _ClientServiceTest_.

## Unit Test - Controller

1. Na package _com.example.project.controller_ crie a classe _ClientControllerTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/01...t04/02#diff-a49872a257aa5587fd25e994966df6c9).
1. Na package _com.example.project.domain.dto.request_ crie a classe _ClientCreateRequestTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/01...t04/02#diff-6ffe3d7e162d9ba061a4284bfe80f58e).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/01...t04/02)


## Extra Configurando o Jacoco
Através do Jacoco, conseguimos ver a cobertura de testes do nosso código.

1. Edite o arquivo pom.xml [Diff](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/02...t04/03#diff-710b903df855443d92661e8268824f3e).
2. No terminal, execute o comando _mvn test_
- Este comando vai gerar a pasta /target/site/jacoco. Agora temos a cobertura dos nossos testes no formato HTMl.

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/02...t04/03)


Siga para o próximo tópico: [Integration Test](https://github.com/douglasfernandesjr/papSpringBoot/wiki/09_integrationtest)