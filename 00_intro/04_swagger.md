# Configurando o Swagger!

Começamos este passo na branch [topicos/t4/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t4/p1), e vamos concluir na branch [topicos/t5/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t5/p1).

## Passo a Passo:
1. Vamos editar o arquivo pom.xml, para adicionar duas novas dependencias
```
	    <dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger2</artifactId>
			<version>2.9.2</version>
		</dependency>

		<dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger-ui</artifactId>
			<version>2.8.0</version>
		</dependency>
```
2. Dentro da package _com.example.demo.configuration_, criem uma nova classe _SwaggerConfig_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t5/p1/demo/src/main/java/com/example/demo/configuration/SwaggerConfig.java).

3. Acessem [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t4/p1...topicos/t5/p1)

Siga para o próximo tópico: [Spring Security](https://github.com/douglasfernandesjr/papSpringBoot/wiki/05_introsecurity)
