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

2. Criar a package: _com.example.project.domain.entities_.
3. Dentro da package _com.example.project.domain.entities_, crie uma nova classe _Client_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/end...t03/01#diff-a4e2cadf2de37145ff05b922d1df0725).
4. Criar uma nova package: _com.example.project.repository_.
5. Dentro da package criada, criem uma nova interface _ClientRepository_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/end...t03/01#diff-0f3e4945d027c8f78e8940e0f12c6667).
-  Criamos uma interface especifica, que extende as funcionalidades padrões do JPA para a nossa entidade padrão.
6.  Vamos altear a classe _ClientService_, para usar nosso repositório de dados. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/end...t03/01#diff-340b4bffdb4ca705d48b3b95a4a62b06).

Branch final [t02/03](https://github.com/douglasfernandesjr/papSpringBoot/tree/t03/01/project).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t02/end...t03/01)


## Passo a Passo 2: 
Mapeamento manual, não é algo fácil de ser fazer, nem legal. Para isso demos libs como modelMapper.

1. Configurando dependências no _pom.xml_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/01...t03/02#diff-710b903df855443d92661e8268824f3e).

```
<dependency>
    <groupId>org.modelmapper</groupId>
    <artifactId>modelmapper</artifactId>
    <version>2.3.0</version>
</dependency>
```
2. Dentro da package _com.example.project.configuration_, vamos criar uma inicialização para o modelMapper.
- Vamos criar o arquivo _MapperConfig_ [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/01...t03/02#diff-e8bc090f65f621760071aa7ea0ec37a3).
3. Agora vamos criar o mapper para nossos modelos.
- Criar a package: _com.example.demo.domain.mapper_.
- Criar a classe _ClientMapper_ [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/01...t03/02#diff-5e847476040f274f36db737dc1fb09fa).
4. Também vamos criar um Exception, para um alteração que vamos fazer no _ClientService_.
- Criar a package: _com.example.demo.exception_.
- Criar a classe _DataNotFoundException_ [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/01...t03/02#diff-e727f7ba02ee5217b3c9e8bf0b191c04).
5. Agora vamos alterar nosso codigo para usar as novas funcionalidades.
- Atualizar o _ClientService_ [Diff](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/01...t03/02#diff-340b4bffdb4ca705d48b3b95a4a62b06).
- Atualizar o _ClientController_ [Diff](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/01...t03/02#diff-13028c985c54679bdf61100e1c06350f).

Branch final [t02/03](https://github.com/douglasfernandesjr/papSpringBoot/tree/t03/02/project).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/01...t03/02)

Pequeno Desafio: concluir o nosso end-point REST, adicionar os metodos PUT e DELETE.

Siga para o próximo tópico: [06_databasefirst](https://github.com/douglasfernandesjr/papSpringBoot/wiki/06_databasefirst)
