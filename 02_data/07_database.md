# Database

Temos duas formas principais de manipular nossa base de dados.

- Model First: Banco gerado através do Modelo.

- Database First: Modelo escrito em cima do banco já definido.

Até o momento estamos usando o Model First.

Aqui vamos mostrar mais exemplos de modelagem, e partir para o DBFirst

Algumas Referências:
- [https://www.baeldung.com/jpa-entities](https://www.baeldung.com/jpa-entities)
- [https://dzone.com/articles/configuring-spring-boot-for-microsoft-sql-server](https://dzone.com/articles/configuring-spring-boot-for-microsoft-sql-server)
- [spring.jpa.hibernate.ddl-auto opções disponíveis](https://docs.spring.io/spring-boot/docs/current/reference/html/howto.html#howto-initialize-a-database-using-hibernate)
- [Hibernate Field Naming with Spring Boot](https://www.baeldung.com/hibernate-field-naming-spring-boot)

Criação de mapeamento de entidade.

## Passo a Passo 1 - Relacionando Entidades
1. Vamos criar um exemplo simples de relacionamento com FK.
2. Dentro da package _com.example.project.domain.entities_, crie uma nova classe _ClientOrder_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/04...t03/05#diff-211cd900c5e79c0e77cf122a2515447b).

## Passo a Passo 2 - no SQL Server.
Para este passo será necessário ter um base SQL Server disponível, pode ser a instalação local do SQL Serve Express. Para mais informações de configuração [veja este link](https://dzone.com/articles/configuring-spring-boot-for-microsoft-sql-server)

1. Vamos adicionar a dependência no _pom.xml_. [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/04...t03/05#diff-710b903df855443d92661e8268824f3e)
2. E colocar a configuração no arquivo _application.properties_, que fica na pasta _/project/src/main/resources_ [DIFF](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/04...t03/05#diff-b8f4e17f47d1bd04ea9273c21eae5614)

Ao executar o projeto as tabelas serão criadas no banco de dados.

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t03/04...t03/05)

### Exercicio
Criar o controller RESTful para o modelo ClientOrder, criar as 4 operações.

 
## Exercício de DBFirst

1. Criar um banco de dados usando o script: [Arquivo de criação de Banco](https://raw.githubusercontent.com/wiki/douglasfernandesjr/papSpringBoot/files/projeto_app_eventos.sql).
2. Crie um novo projeto. 
3. Faça a modelagem dos dados, e crie os end-points necessários.



Siga para o próximo tópico: [Unit Test](https://github.com/douglasfernandesjr/papSpringBoot/wiki/08_unittest)


