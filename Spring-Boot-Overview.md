## Spring Boot - Visão Geral

Spring Boot é uma ferramenta que simplifica o desenvolvimento de aplicações Java com o framework Spring. Ele reduz a
complexidade de configuração, facilita a gestão de dependências e inclui um servidor embarcado, permitindo que
aplicações sejam executadas de forma autônoma ou implantadas em servidores tradicionais.

### O que é Spring Boot?

* Uma extensão do framework Spring que simplifica o desenvolvimento de aplicações Java.
* Reduz a configuração manual e a complexidade do setup.

### Problemas do Spring tradicional

* Difícil configuração manual de dependências e servidores.
* Dúvidas comuns:
    * Quais dependências usar?
    * Como configurar (XML ou Java)?
    * Como instalar e gerenciar o servidor (Tomcat, JBoss etc.)?

### Solução do Spring Boot

* **Configuração automática** baseada no classpath e arquivos de propriedades.
* **Gerenciamento de dependências** simplificado (Maven/Gradle).
* **Servidor embarcado:** não é necessário instalar Tomcat ou outro servidor manualmente.
* Suporte a servidores como **Tomcat, Jetty e Undertow**.

### Relação entre Spring e Spring Boot

* **Spring Boot usa Spring por baixo dos panos**.
* **Ele não substitui** Spring MVC, Spring REST, entre outros. Apenas facilita o uso dessas tecnologias.

### Spring Initializr

* Ferramenta online (start.spring.io) para **criar projetos Spring Boot rapidamente**.
* Gera projetos em **Maven ou Gradle** que podem ser importados em IDEs como **Eclipse, IntelliJ e NetBeans**.

### Servidor Embarcado no Spring Boot

* Permite que a aplicação seja **auto contida** (inclui o código e o servidor no mesmo JAR).
* Exemplo de execução standalone: `java -jar minha-aplicacao.jar`
* Alternativamente, a aplicação pode ser empacotada como um **WAR** para rodar num servidor externo.

### Perguntas Frequentes

1. **Spring Boot substitui Spring MVC, Spring REST?**
   R.: Não, ele usa tecnologias, não as substitui.

2. **Spring Boot melhora a performance da aplicação?**
   R.: Não, ele usa o mesmo código Spring tradicional, apenas simplifica a configuração.

3. **Preciso de um IDE específico para Spring Boot?**
   R.: Não. Qualquer IDE pode ser usada (**Eclipse, IntelliJ, NetBeans etc.**), ou até mesmo um editor de texto simples
   com Maven no terminal.