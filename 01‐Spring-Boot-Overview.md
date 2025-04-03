## 5. Visão Geral do Spring Boot

**Instrutor:** Neste vídeo, vamos conhecer o Spring Boot e entender como ele facilita o desenvolvimento de aplicações Java.

O Spring é um dos frameworks mais populares para a construção de aplicações Java. Ele oferece diversas funcionalidades poderosas, mas, ao mesmo tempo, sua configuração pode ser complexa. Algumas dúvidas comuns ao iniciar um projeto com Spring são:

- Quais dependências devo incluir?
- Como configurar corretamente?
- Devo usar XML ou Java para configuração?
- Qual servidor devo usar? Tomcat, JBoss, WebSphere?

Essas dificuldades podem dificultar o desenvolvimento, e é aí que o **Spring Boot** entra como solução.

### **O que é o Spring Boot?**

O Spring Boot é uma ferramenta que simplifica a criação de aplicações Spring. Ele minimiza a necessidade de configurações manuais e realiza configurações automáticas com base nos arquivos de propriedades e nas dependências do projeto. Além disso, ele resolve conflitos de dependência e já vem com um **servidor embarcado**, permitindo que sua aplicação seja executada rapidamente sem a necessidade de configurar um servidor externo.

Por padrão, o Spring Boot suporta os servidores embutidos **Tomcat, Jetty e Undertow**. Assim, você não precisa instalar um servidor separadamente, pois ele já estará incluso no arquivo JAR gerado pela aplicação.

### **Relação entre Spring e Spring Boot**

O Spring Boot não substitui o Spring, ele apenas facilita seu uso. Nos bastidores, sua aplicação ainda estará rodando sobre o **Spring tradicional**, mas com uma abordagem mais simplificada.

**Criando um Projeto com Spring Boot**

Para iniciar rapidamente um projeto Spring Boot, usamos o **Spring Initializr**, um site que permite configurar o projeto de forma intuitiva:

1. Acesse: [https://start.spring.io/](https://start.spring.io/)
2. Escolha as dependências necessárias
3. Gere um projeto Maven ou Gradle
4. Baixe e importe o projeto na sua IDE favorita (Eclipse, IntelliJ, NetBeans etc.)

O Spring Initializr permite iniciar um projeto com tudo configurado corretamente, economizando tempo e esforço.

### **Executando uma Aplicação Spring Boot**

Uma das grandes vantagens do Spring Boot é que ele permite rodar aplicações como **arquivos JAR autônomos**, contendo tanto o código da aplicação quanto o servidor embutido. Para executar a aplicação, basta usar o seguinte comando no terminal:

```
java -jar meuapp.jar
```

Isso inicia a aplicação e também levanta o servidor embutido (geralmente o Tomcat).

### **Implantação de Aplicações Spring Boot**

Se for necessário implantar a aplicação em um servidor tradicional (como Tomcat, JBoss ou WebSphere), o Spring Boot também suporta a geração de arquivos **WAR**. Nesse caso, o servidor embutido não será necessário, pois a aplicação será executada no servidor já instalado na infraestrutura da empresa.

### **Perguntas Frequentes sobre Spring Boot**

1. **O Spring Boot substitui o Spring MVC ou o Spring REST?**
    
    Não. O Spring Boot apenas facilita a configuração dessas tecnologias, mas o código por trás continua sendo o mesmo do framework Spring tradicional.
    
2. **O código de uma aplicação Spring Boot é mais rápido que o código Spring tradicional?**
    
    Não. O desempenho é o mesmo, pois o Spring Boot apenas automatiza a configuração inicial. O código em si continua sendo do Spring.
    
3. **Preciso de uma IDE especial para desenvolver com Spring Boot?**
    
    Não. Você pode usar qualquer IDE (Eclipse, IntelliJ, NetBeans) ou até mesmo um editor de texto simples. No entanto, o Spring Tools Suite (STS) oferece plugins que facilitam o desenvolvimento.
    
