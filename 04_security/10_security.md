# Spring Security - Rest API com Token JWT.

Começamos este passo na branch [t04/end](https://github.com/douglasfernandesjr/papSpringBoot/tree/t04/end/project).

Vamos aqui exibir uma passo a passo para a construção do cadastro de usuários, autentização através de token, e autorização através de Roles.

## 1 - Criação de um API de cadastro de usuários.

### Projeto
1. Na package _com.example.project.domain.dto.request_ :
    -   crie a classe _LoginRequest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-995daba381115db0604f94cc0859ec14)
    -   crie a classe _UserCreateRequest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-58f134a8dea6543d026aad7f001cddf1)

2. Na package _com.example.project.domain.entities_ 
    - crie a classe _SiteRole.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-bd3692d3a84c4030cd39c6973648c225)
    - crie a classe _SiteUser.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-f3825f1946eaf6cceba045305c909ce8)    
    - crie a classe _SiteUserRole.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-3936c82bf0d324d37650a06d0e7428f1)

3. Na package _com.example.project.exception_, crie a classe _BussinessRuleException.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-d7aa2ba12c37ee11dfb4ae79c73dede8)

4. Na package _com.example.project.utils_, crie a classe _SiteRoles.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-03fead2d321b08f7138feafb0420d8b5)

5. Na package _com.example.project.repository_ 
    - crie a classe _SiteRoleRepository.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-cc7b670a0612da165e4ebcc2c7fbdfd2)
    - crie a classe _SiteUserRepository.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-3aeb703f80e46d875eaa41773365bc00)    
    - crie a classe _SSiteUserRoleRepository.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-514a954fc5ba52e64e9724d743e3a14b)

6. Na package _com.example.project.service_, crie a classe _SiteUserService.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-ac9332ad34224eeba4d3794d1eac7a03)

7. Na package _com.example.project.controller_, crie a classe _SiteUserController.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-286d46eaccc32cd50b43fa636433e7393)

### Teste

1. Na package _com.example.project.controller_, crie a classe _SiteUserControllerIntTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-36d91742f8b763d478488108b6ea6c3e)

2. Na package _com.example.project.domain.dto.request_, crie a classe _UserCreateRequestTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-ddfe38dc173882cbba9be0df53d0e830)

3. Na package _com.example.project.repository_, crie a classe _SiteUserRepositoryTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-874531ba6d3e388a25de2b85cd2b6848)

4. Na package _com.example.project.service_, crie a classe _SiteUserServiceTest .java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-7c8f652336b56971bcdb6dae6fba6a85)


Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01)

## 2 - Criação de um teste para como nossa API de autenticação deve ficar.

1. Na package _com.example.project.security_, crie a classe _BaseSecurityTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/01...t05/02#diff-4341e5d044962065b24a0ba50da7675b)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/01...t05/02)

## 3 - Configuração do Sprint Security.

1. Edite o _pom.xml_, para adicionar as dependências.[Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-710b903df855443d92661e8268824f3e)
2. Na package _com.example.project.domain.entities_, edite a classe _SiteRole.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-bd3692d3a84c4030cd39c6973648c225)
3. Na package _com.example.project.service_, edite a classe _SiteUserService.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-ac9332ad34224eeba4d3794d1eac7a03)
4. Na package _com.example.project.configuration.security_
- Crie o arquivo _WebSecurityConfig.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-7e52869a8eac2683a7e551ab422f4a37)
- Crie a package _filters_:
    - Crie o arquivo _JWTAuthenticationFilter.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-585b346cd7bec275869cba17e8eb1cad)
    - Crie o arquivo _JWTLoginFilter.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-e107db3beb64165abd61d5cf8cdb85c2)
- Crie a package _service_
    - Crie o arquivo _TokenAuthenticationService.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-7959648ba040c99b15271e27c831f688)
    - Crie o arquivo _AuthProviderService.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-1a2cc2558f4112c30a4624d6e5333898)

5. Na pasta de testes:
- Edite a classe _BaseSecurityTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-4341e5d044962065b24a0ba50da7675b)
- Edite a classe _SiteUserServiceTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03#diff-7c8f652336b56971bcdb6dae6fba6a85)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/02...t05/03)

## 4 - Adicionando Roles, e ajustanto testes.

1. No Projeto
- Edite a classe _ClientController.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/03...t05/04#diff-13028c985c54679bdf61100e1c06350f)
- Edite a classe _HelloWorldController.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/03...t05/04#diff-17b9be87dfe133cb503e0ebca589a523)

2. Nos Testes
- Edite a classe _ClientControllerTestIntTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/03...t05/04#diff-d3d1582f7f6fc761967eebbd67f8d23d)
- Edite a classe _HelloWorldControllerIntTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/03...t05/04#diff-eecba108a2febcf5e15666477faeb017)
- Crie a package _com.example.project.security_, e dentro a classe _WithSecurity.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/03...t05/04#diff-16e7e9acb62541fb83405ffcd897d7e1)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t05/03...t05/04)