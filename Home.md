### **Estrutura do Roteiro**

#### **1. Introdução ao Spring Boot e Hibernate**

- **Status Atual**: A introdução ao Spring Boot e Hibernate foi completada, e agora estamos trabalhando no
  desenvolvimento de uma API REST com Spring Boot.

#### **2. Spring Boot 3**

- **Tópicos Aprendidos**:
    - O que é o Spring Boot?
    - Criação de projetos com Spring Boot Initializr.
    - Desenvolvimento de Controladores REST com Spring Boot.
    - Exploração da estrutura do projeto Spring Boot.
    - Uso de *Spring Boot Starters* para dependências.
    - Inicialização automática com Spring Boot Dev Tools.

- **Status Atual**: A estrutura básica do Spring Boot foi configurada e a API REST está sendo desenvolvida.

#### **3. Maven**

- **Tópicos Aprendidos**:
    - Simplificação do processo de build com Maven.
    - Criação de arquivos POM e adição de dependências.
    - Execução de builds do Maven através do IDE.

- **Status Atual**: O Maven foi configurado corretamente para o projeto e a integração com o Spring Boot está
  funcionando.

#### **4. Spring Core**

- **Tópicos Aprendidos**:
    - Desenvolvimento de um projeto completo com Spring MVC e Hibernate/JPA CRUD.
    - Configuração de Spring Boot e Hibernate/JPA.
    - Uso de Inversão de Controle e Injeção de Dependências.

- **Status Atual**: A configuração inicial do Spring Core foi concluída e a integração com o banco de dados está em
  andamento.

#### **5. Spring REST API**

- **Tópicos Aprendidos**:
    - Criação de uma API REST com Spring Boot.
    - Envio de dados JSON via HTTP e vinculação de dados com o Jackson.
    - Desenvolvimento de CRUD completo com a API REST.

- **Status Atual**: API REST com funcionalidades CRUD está sendo finalizada e testada com Postman.

#### **6. Spring Boot e Spring Data JPA**

- **Tópicos Aprendidos**:
    - Uso de Spring Data JPA para simplificação do código de acesso a dados.
    - Refatoração do código para integrar com Spring Data JPA.
    - Testes de repositórios Spring Data JPA com Postman.

- **Status Atual**: Integração com o banco de dados foi configurada e o CRUD foi implementado usando JPA.

#### **7. Spring Security**

- **Tópicos Aprendidos**:
    - Configuração de segurança com Spring Boot Security.
    - Autenticação e autorização de usuários.
    - Criptografia de senhas com BCrypt e autenticação via JDBC.

- **Status Atual**: A segurança foi configurada para a API REST com suporte a autenticação e criptografia de senhas.

#### **8. Spring MVC e Thymeleaf**

- **Tópicos Aprendidos**:
    - Desenvolvimento de templates de visualização com Thymeleaf.
    - Criação de um controlador Spring MVC e templates Thymeleaf.

- **Status Atual**: A aplicação com Spring MVC e Thymeleaf foi configurada, mas está aguardando melhorias no front-end.

#### **9. AOP: Programação Orientada a Aspectos (Aspect Oriented Programming)**

- **Tópicos Aprendidos**:
    - Configuração de Spring Boot para AOP.
    - Uso de Aspectos, Aconselhamentos e Expressões Pointcut.
    - Implementação de logs e monitoramento de métodos.

- **Status Atual**: AOP foi implementado para logar ações importantes no sistema.

---

### **Documentação na Wiki do GitHub**

Utilizando a Wiki do GitHub, você pode documentar cada etapa do seu projeto de maneira clara e acessível para os
colaboradores. Abaixo está um exemplo de como organizar sua Wiki.

#### **Páginas na Wiki**

1. **Visão Geral do Projeto**
    - **Objetivo**: Descrição do que o projeto visa realizar, suas funcionalidades e tecnologias utilizadas.
    - **Tecnologias**: Spring Boot 3, Spring 6, Hibernate/JPA, Thymeleaf, Spring Security, Maven.

2. **Instalação e Configuração**
    - **Passo a Passo**: Detalhes sobre como clonar o repositório, configurar o ambiente de desenvolvimento (JDK, IDE,
      etc.), e executar o projeto.
    - **Dependências**: Listar todas as dependências do projeto e como elas devem ser configuradas no `pom.xml`.

3. **Roteiro do Projeto**
    - **Objetivo**: Fornecer um plano de desenvolvimento do projeto.
    - **Status Atual**: Seção com o status de cada fase do projeto, como mostrado acima.

4. **Guias de Contribuição**
    - **Passos para Contribuir**: Explicar como outros desenvolvedores podem contribuir para o projeto, como fazer um
      fork, criar branches, e submeter pull requests.
    - **Boas Práticas**: Diretrizes de codificação, como usar convenções de nomenclatura e como documentar o código.

5. **API REST**
    - **Documentação da API**: Detalhamento dos endpoints da API REST criados no projeto, incluindo parâmetros e
      exemplos de respostas.
    - **Testes de API**: Instruções sobre como testar a API usando ferramentas como o Postman.

6. **Configuração de Segurança**
    - **Autenticação e Autorização**: Como a segurança foi implementada, incluindo a configuração do Spring Security,
      criptografia de senhas e autenticação de usuários.

7. **Testes e Validação**
    - **Testes Unitários**: Como escrever e executar testes unitários para o código usando JUnit e Mockito.
    - **Testes de Integração**: Como testar as interações entre diferentes partes do sistema, como API, banco de dados e
      segurança.
