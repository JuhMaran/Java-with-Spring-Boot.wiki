### 16. Spring Boot Dev Tools - Visão Geral

**Problema:** Ao desenvolver uma aplicação Spring Boot, sempre que você altera o código-fonte, precisa reiniciar manualmente a aplicação para ver as mudanças. Isso torna o processo de desenvolvimento mais lento e cansativo.

**Solução:** O Spring Boot DevTools facilita isso, reiniciando automaticamente a aplicação sempre que detecta mudanças no código.

**Como usar:**

1. Adicione a dependência do DevTools ao arquivo `pom.xml` (caso esteja usando Maven):
    
    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <optional>true</optional>
    </dependency>
    ```
    
2. Se estiver usando o IntelliJ IDEA Community Edition, será necessário configurar algumas opções:
    - Vá para **Preferências** → **Build, Execution, Deployment** → **Compiler** e marque a opção **Build project automatically**.
    - Depois, em **Preferences** → **Advanced Settings**, marque a opção **Allow auto-make to start even if developed application is running**.
3. Agora, quando você fizer qualquer alteração no código, a aplicação será reiniciada automaticamente, sem precisar fazer isso manualmente.