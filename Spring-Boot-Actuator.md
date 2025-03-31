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

## Acessando Endpoints

---

## Endpoints Seguros