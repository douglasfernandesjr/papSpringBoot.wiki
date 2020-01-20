# Unit Test

Agora a ideia é gerar unit tests simples.

Começamos este passo na branch [t03/end](https://github.com/douglasfernandesjr/papSpringBoot/tree/t03/end/project)

Todos os testes são feitos project/src/test/java/. Aonde teremos que criar novamente todas as packages.

A proposta é testar de formar isolada cada classe que criamos, sem considerar suas dependências.

## Unit Test - Qualquer Classe

1. Vamos ajustar as nossos modelos, para facilitar os testes.
- Altere a classe _ClientResponse.java_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-e025e1a156453d90e69f136c8f794070).
- Altere a classe _Client.java_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-a4e2cadf2de37145ff05b922d1df0725).

Agora todas as alterações serão feitas na pasta _project/src/test/java_. Todas as packages devem ser criadas novamente.

2. Altere a classe DemoApplicationTests [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-bf2a7df7a94a239c90672cff82b8eef1).
3. Na package _com.example.project.configuration_ crie a classe _MapperConfigTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-cf201eddef4e9a5f0c040ece8b31c417).
4. Na package _com.example.project.configuration_ crie a classe _SwaggerConfigTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-578df5841d0eee033679192a81e782af).
5. Na package _com.example.project.domain.mapper_ crie a classe _ClientMapperTest_ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-ebea21dcad4e5dd5554bc14ffb6d2000).
6. Na package _com.example.project.domain.validators_ crie a classe _PhoneValidatorTest _ [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01#diff-dd95b00a55c27a0d5e0a7eff0ad64337).


Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/end...t04/01)

## Unit Test - Services



Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/01...t04/02)

## Unit Test - Controller


