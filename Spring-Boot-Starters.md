## Spring Boot Starters e Spring Boot Starter Parent

Os **Spring Boot Starters** são pacotes pré-configurados de dependências Maven que facilitam o desenvolvimento de aplicações Spring, reduzindo o tempo necessário para configurar manualmente as dependências.

Os **Spring Boot Starter Parent** oferecem uma configuração padrão do Maven, incluindo versões compatíveis das dependências, suporte à codificação UTF-8 e plugins pré-configurados.

### Spring Boot Starters

* **Facilitam a configuração**: eliminam a necessidade de adicionar dependências individualmente.
* **Garantem compatibilidade**: agrupam versões compatíveis das dependências.

* **Exemplo prático**:
    * O **spring-boot-starter-web** inclui dependências como Spring MVC, Hibernate Validator, JSON, Tomcat, etc.
    * Basta adicioná-lo ao `pom.xml` para ter tudo pronto.

* **Uso do Spring Initializr**: permite selecionar os starters necessários e gerar automaticamente o `pom.xml` com as
  dependências corretas.

* **Existem mais de 30 starters**, incluindo:
    * `spring-boot-starter-web`: Aplicações web (Spring MVC + REST).
    * `spring-boot-starter-security`: Segurança.
    * `spring-boot-starter-data-jpa`: JPA + Hibernate.

* **Como visualizar as dependências dentro de um Starter?**
    * No Eclipse: **Abrir `pom.xml` → Aba "Hierarquia de Dependência"**.
    * No IntelliJ: **Menu "View" → "Maven Projects" → Expandir dependências**.

### Spring Boot Starter Parent

* **Define configurações padrão do Maven**, como:
    * Versão do compilador Java.
    * Codificação UTF-8.
    * Plugins pré-configurados.

* **Facilita o gerenciamento de versões**:
    * As dependências herdam automaticamente a versão do **Starter Parent**, evitando conflitos.
    * Para alterar a versão do Java, basta definir a propriedade no `pom.xml`.

* **Suporte ao Spring Boot Maven Plugin**:
    * Já vem configurado, permitindo rodar a aplicação com `mvn spring-boot:run`.

* **Benefícios do Starter Parent**:
    * Padrões Maven prontos para uso.
    * Compatibilidade automática entre dependências.
    * Facilidade na execução e manutenção da aplicação.

---

### Tabela com alguns Spring Boot Starters

| Nome                            | Descrição                                                                                                          |
|:--------------------------------|:-------------------------------------------------------------------------------------------------------------------|
| `spring-boot-starter-web`       | Para desenvolvimento de aplicações Web e REST. Inclui Tomcat.                                                      |
| `spring-boot-starter-security`  | Adiciona suporte ao Spring Security.                                                                               |
| `spring-boot-starter-data-jpa`  | Suporte a banco de dados com JPA e Hibernate.                                                                      |
| `spring-boot-starter-thymeleaf` | Integração com o Thymeleaf para templates HTML.                                                                    |
| `spring-boot-starter-actuator`  | Fornece endpoints embutidos para monitoramento e gerenciamento da aplicação, incluindo saúde, métricas e sessões.  |
| `spring-boot-starter-devtools`  | Proporciona reinícios rápidos da aplicação, LiveReload e configurações para um melhor ambiente de desenvolvimento. |
| `spring-boot-starter-hateoas`   | Facilita a criação de APIs RESTful que seguem o princípio HATEOAS ao trabalhar com Spring/Spring MVC.              |