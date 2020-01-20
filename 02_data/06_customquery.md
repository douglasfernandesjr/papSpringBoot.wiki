# Query Customizada

Exemplo de como criar pesquisar customizadas dentro de um repositorio padrão.

Links Adicionais:
- [Query Methods](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods)
- [Query Parameters in JPA](https://www.objectdb.com/java/jpa/query/parameter)


## Passo a Passo - Com SQL: 
1. Vamos alterar nosso repositório para criar uma query customizada.
- Altere o _ClientRepository._ [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/02...t03/03#diff-0f3e4945d027c8f78e8940e0f12c6667).
2. Agora vamos alterar nosso codigo para usar as novas funcionalidades.
- Atualizar o _ClientService_ [Diff](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/02...t03/03#diff-340b4bffdb4ca705d48b3b95a4a62b06).
- Atualizar o _ClientController_ [Diff](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/02...t03/03#diff-13028c985c54679bdf61100e1c06350f).

Branch final [t03/03](https://github.com/douglasfernandesjr/papSpringBoot/tree/t03/03/project).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/02...t03/03)

## Passo a Passo - Com Query Methods

É possível criar pesquisar customizadas através do nome de suas funções. Na [tabela 3, deste link](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods) é possível ver as palavras reservadas que podem ser usadas.


1. Vamos alterar nosso repositório para criar uma query customizada.
- Altere o _ClientRepository._ [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/03...t03/04#diff-0f3e4945d027c8f78e8940e0f12c6667).
2. Agora vamos alterar nosso codigo para usar as novas funcionalidades.
- Atualizar o _ClientService_ [Diff](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/03...t03/04#diff-340b4bffdb4ca705d48b3b95a4a62b06).
- Atualizar o _ClientController_ [Diff](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/03...t03/04#diff-13028c985c54679bdf61100e1c06350f).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/03...t03/04)

Siga para o próximo tópico: [Database](https://github.com/douglasfernandesjr/papSpringBoot/wiki/07_database)