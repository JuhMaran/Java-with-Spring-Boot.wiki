## Visão Geral

### **Resumo do Spring Boot Actuator**

O **Spring Boot Actuator** é uma ferramenta que facilita o **monitoramento e gerenciamento** de aplicações Spring Boot, fornecendo **endpoints REST prontos para uso** para verificar a **saúde, métricas e outras informações** da aplicação.

### O que é o Spring Boot Actuator?

- Um módulo do Spring Boot que expõe **endpoints REST** para monitoramento e gerenciamento da aplicação.
- **Não exige código adicional**, apenas a adição da dependência no `pom.xml`.

### Principais endpoints disponíveis

- **`/actuator/health`**: Exibe o status da aplicação (UP/DOWN). Pode ser **customizado**.
- **`/actuator/info`**: Exibe informações personalizadas da aplicação (nome, versão, descrição).
- **`/actuator/beans`**: Lista todos os beans registrados no contexto do Spring.
- **`/actuator/mappings`**: Mostra todos os mapeamentos de requisições.
- **`/actuator/auditevents`**: Exibe eventos de auditoria da aplicação.

### Como ativar os endpoints?

1. **Adicionar a dependência no `pom.xml`**:
   ```xml
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-actuator</artifactId>
   </dependency>
   ```
2. **Configurar os endpoints no `application.properties`** (por padrão, apenas `/health` é exposto):
   ```properties
   management.endpoints.web.exposure.include=health,info
   ```  
   Para expor **todos** os endpoints:
   ```properties
   management.endpoints.web.exposure.include=*
   ```  

### Segurança dos Endpoints

- **Por padrão, qualquer usuário pode acessar os endpoints.**
- Para proteger os endpoints, é necessário configurar autenticação com **Spring Security**.

### Conclusão

- O Actuator simplifica a **monitorização e análise da aplicação**.
- Possui endpoints prontos para uso, **sem necessidade de codificação extra**.
- É altamente **configurável e seguro** quando combinado com Spring Security.

---

## Acesso aos Endpoints do Spring Boot Actuator

O **Spring Boot Actuator** fornece endpoints REST para monitoramento e análise da aplicação. Esses endpoints podem ser ativados e acessados para obter informações como saúde, configuração e métricas do sistema.

### Organização do projeto

- O instrutor sugere copiar e renomear projetos para manter a organização.
- O novo projeto criado foi chamado de **`03-actuator-demo`**.

### Adicionando o Spring Boot Actuator

1. **Incluir a dependência no `pom.xml`**:
   ```xml
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-actuator</artifactId>
   </dependency>
   ```
2. **Rodar a aplicação** para verificar a ativação dos endpoints.

### Acessando os Endpoints Padrão

- **`/actuator/health`** → Exibe o status da aplicação (UP/DOWN).
- **`/actuator/info`** → Inicialmente vazio, mas pode ser personalizado.

### Personalizando o Endpoint `/info`

- Adicionar propriedades no `application.properties`:
   ```properties
   info.app.name=Meu Aplicativo Super Legal
   info.app.description=Uma breve descrição da aplicação
   info.app.version=1.0.0
   ```  
- Após reiniciar a aplicação, `/actuator/info` retorna essas informações no formato **JSON**.

### Expondo mais Endpoints

- No `application.properties`, definir:
   ```properties
   management.endpoints.web.exposure.include=*
   ```  
- Isso libera **todos os endpoints disponíveis**.

### Testando Outros Endpoints Úteis

- **`/actuator/beans`** → Lista todos os beans do Spring registrados na aplicação.
- **`/actuator/threaddump`** → Mostra os threads ativos, útil para análise de desempenho.
- **`/actuator/mappings`** → Exibe todos os mapeamentos de requisição disponíveis na aplicação.

### Conclusão

- O **Spring Boot Actuator** facilita a **monitorização e depuração** da aplicação.
- Possui endpoints **prontos para uso e personalizáveis**.
- Pode ser **expandido e protegido** para aumentar a segurança e visibilidade da aplicação.

---

## Endpoints Seguros