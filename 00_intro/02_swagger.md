# Configurando o Swagger!

Começamos este passo na branch [t01/02](https://github.com/douglasfernandesjr/papSpringBoot/tree/t01/02/project)

## Passo a Passo:
1. Vamos editar o arquivo pom.xml, para adicionar duas novas dependências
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

2.  Criar a package: _com.example.project.configuration_.
3. Dentro da package _com.example.project.configuration_, criem uma nova classe _SwaggerConfig_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/t01/03/project/src/main/java/com/example/project/configuration/SwaggerConfig.java).


Acessem [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

Branch final: [t01/03](https://github.com/douglasfernandesjr/papSpringBoot/tree/t01/02/project)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t01/02.../t01/03)


Siga para o próximo tópico: [Primeiro End Point](https://github.com/douglasfernandesjr/papSpringBoot/wiki/03_primeiroendpoint)

