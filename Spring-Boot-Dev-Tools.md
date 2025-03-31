
**Spring Boot Dev Tools** é um conjunto de ferramentas que facilita o desenvolvimento de aplicações Spring Boot, especialmente ao lidar com mudanças no código-fonte. Sua principal funcionalidade é o **recarregamento automático** da aplicação sempre que há uma alteração no código, eliminando a necessidade de reiniciar manualmente o servidor.

### Problema Resolvido

- Sem o Dev Tools, ao modificar o código, é necessário reiniciar manualmente a aplicação.
- Com o Dev Tools, a aplicação é recarregada automaticamente ao detectar mudanças no código.

### Como Usar o Spring Boot Dev Tools*

- Basta adicionar a seguinte dependência no `pom.xml` (Maven):

```xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <optional>true</optional>
</dependency>
```

- Nenhuma configuração adicional é necessária para a maioria das IDEs.

### Configuração no IntelliJ Community Edition

- O IntelliJ Community Edition não ativa o recarregamento automático por padrão.
- É necessário habilitar:
    1. **"Build project automatically"** em:  
       `Preferences > Build, Execution, Deployment > Compiler`
    2. **"Allow auto-make to start even if developed application is running"** em:  
       `Preferences > Advanced Settings`

### Passos para Implementação

- Configurar o IntelliJ (se necessário).
- Adicionar a dependência no `pom.xml`.
- Criar ou modificar endpoints REST.
- Testar se a aplicação recarrega automaticamente ao modificar o código.

### Demonstração do Recarregamento Automático

- O instrutor criou novos endpoints REST (`/workout` e `/fortune`).
- A cada alteração no código, o Spring Boot Dev Tools detectou e reiniciou a aplicação automaticamente.
- O navegador confirmou que os novos endpoints estavam disponíveis sem necessidade de reiniciar manualmente.

### Benefícios do Dev Tools

- Acelera o desenvolvimento, evitando reinícios manuais.
- Permite testar rapidamente novas mudanças no código.
- Integra-se facilmente a projetos Spring Boot sem esforço adicional.

### Conclusão

O **Spring Boot Dev Tools** é uma ferramenta essencial para desenvolvedores, pois melhora a produtividade ao automatizar o recarregamento da aplicação sempre que há mudanças no código. A configuração é simples e, na maioria das IDEs, funciona automaticamente ao adicionar a dependência no `pom.xml`. Para o IntelliJ Community Edition, alguns ajustes são necessários.