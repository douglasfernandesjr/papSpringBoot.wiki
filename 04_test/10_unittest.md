# Unit Test

Começamos este passo na branch [topicos/t10/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t10/p1). 

Neste passo a passo a ideia é mostrar como é a configuração básica para a realização de testes unitários.

O principio básico do teste unitário é testar cada cada isoladamente, e mockar suas dependências para garantir este isolamento.

## 1 - Correção de Serviços

Será necessário ajustar a configuração dos nossos serviços, para que a injeção não seja feito no construtor, devido a estrutura de testes unitários.

1. Altere o arquivo _ClientService.java_, para corrigir o retorno da API. [DIFF final](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t10/p1...topicos/t11/p1#diff-2480a62f758de246871148a15a24cacf) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t11/p1/demo/src/main/java/com/example/demo/service/ClientService.java).
2. Altere o arquivo _UserService.java_, para corrigir o retorno da API. [DIFF final](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t10/p1...topicos/t11/p1#diff-8435f947db35649a4d8623886d5f198f) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t11/p1/demo/src/main/java/com/example/demo/service/UserService.java).

Branch final [topicos/t11/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t11/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t10/p1...topicos/t11/p1)

## 2 - Unit Test Repositório

Agora vamos criar um teste unitário para validar um método customizado no repositório.

1. Todas as alterações serão dentro da para _test_.
2. Criar a package: _com.example.demo.unit.repository_.
3. Dentro da package, Crie o arquivo  _ClientRepositoryUnitTest.java_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t11/p2/demo/src/test/java/com/example/demo/unit/repository/ClientRepositoryUnitTest.java)

Branch final [topicos/t11/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t11/p2).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t11/p1...topicos/t11/p2)

## 3 - Unit Test Serviços

Agora vamos criar um teste unitário para validar uma classe de serviço

1. Todas as alterações serão dentro da para _test_.
2. Criar a package: _com.example.demo.unit.service_.
3. Dentro da package, crie o Arquivo  _UserServiceUnitTest.java_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t11/p3/demo/src/test/java/com/example/demo/unit/service/UserServiceUnitTest.java)

Branch final [topicos/t11/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t11/p3).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t11/p2...topicos/t11/p3)

## 4 - Unit Test Controlers

TODO - Mais detalhes e Passo a Passo

Branch final [topicos/t11/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t11/p4).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t11/p3...topicos/t11/p4)