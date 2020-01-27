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

3. Na package _com.example.project.exception_, crie a classe _BussinessRuleException.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-d7aa2ba12c37ee11dfb4ae79c73dede81)

4. Na package _com.example.project.utils_, crie a classe _SiteRoles.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-03fead2d321b08f7138feafb0420d8b5)

5. Na package _com.example.project.repository_ 
    - crie a classe _SiteRoleRepository.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-cc7b670a0612da165e4ebcc2c7fbdfd2)
    - crie a classe _SiteUserRepository.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-3aeb703f80e46d875eaa41773365bc00)    
    - crie a classe _SSiteUserRoleRepository.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-514a954fc5ba52e64e9724d743e3a14b)

6. Na package _com.example.project.service_, crie a classe _SiteUserService.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-ac9332ad34224eeba4d3794d1eac7a03)

### Teste

1. Na package _com.example.project.controller_, crie a classe _SiteUserControllerIntTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-36d91742f8b763d478488108b6ea6c3e)

2. Na package _com.example.project.domain.dto.request_, crie a classe _UserCreateRequestTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-ddfe38dc173882cbba9be0df53d0e830)

3. Na package _com.example.project.repository_, crie a classe _SiteUserRepositoryTest.java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-874531ba6d3e388a25de2b85cd2b6848)

4. Na package _com.example.project.service_, crie a classe _SiteUserServiceTest .java_. [Arquivo Final](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01#diff-7c8f652336b56971bcdb6dae6fba6a85)


Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/t04/end...t05/01)