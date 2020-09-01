# Integration Test / Teste Integrados

Começamos este passo na branch [t04/03](https://github.com/douglasfernandesjr/papSpringBoot/tree/t04/03/project)

Através dos testes integrados, iremos subir nossa aplicação e realizar chamadas para os end-points, para validar todas as camadas em conjunto.

## Teste integrados com o MockMVC

### Configuração.

Vamos configurar o H2 somente para as classes de teste.

1. Edite o _pom.xml_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/03...t04/04#diff-710b903df855443d92661e8268824f3e)
2. Dentro da pasta _/project/src/test_, crie uma pasta _resources_. Dentro desta pasta crie o arquivo _application-integrationtests.properties_. [Arquivo](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/03...t04/04#diff-ddb525da6cc7b8a723aedbb564cfbd6c).

partir deste ponto, todas as alterações serão dentro da para _test_.

3. Crie a package: _com.example.project.utils_, 
4. Dentro da package: _com.example.project.utils_,  dentro o arquivo _IntegrationTestConfig.java_. [Arquivo](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/03...t04/04#diff-d0e4f0da601401cae80c2fddf6c59b65)
5. Dentro da package: _com.example.project.controller_, crie o arquivo  _HelloWorldControllerIntTest.java_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/03...t04/04#diff-eecba108a2febcf5e15666477faeb017)
6. Dentro da package: _com.example.project.controller_, crie o arquivo  _ClientControllerTestIntTest .java_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/03...t04/04#diff-d3d1582f7f6fc761967eebbd67f8d23d)

Branch final [t04/03](https://github.com/douglasfernandesjr/papSpringBoot/tree/t04/03).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/03...t04/04)

## Teste no Respository com @DataJpaTest

1. Dentro da package: _com.example.project.repository_, crie o arquivo  _ClientRepositoryTest.java_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/04...t04/05#diff-43ad410eb5c1dc3683b70f22b3035fa1)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/04...t04/05)


Siga para o próximo tópico: [Spring Security](https://github.com/douglasfernandesjr/papSpringBoot/wiki/09_integrationtest)