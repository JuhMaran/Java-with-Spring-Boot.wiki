### 18. Spring Boot Actuator - Visão Geral

O **Spring Boot Actuator** é uma ferramenta que permite monitorar e gerenciar uma aplicação Spring Boot. Ele fornece vários endpoints que ajudam a verificar o estado da aplicação, métricas e informações úteis sem precisar escrever código adicional.

**Como ativar o Spring Boot Actuator?**

Para usar o Actuator, basta adicionar a seguinte dependência no seu arquivo **pom.xml**:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Após adicionar essa dependência, alguns endpoints estarão automaticamente disponíveis. Todos os endpoints do Actuator são acessados pelo caminho `/actuator`.

**Principais Endpoints**

1. **/actuator/health** → Verifica se a aplicação está rodando corretamente (UP ou DOWN).
2. **/actuator/info** → Exibe informações personalizadas da aplicação.
3. **/actuator/beans** → Lista todos os beans gerenciados pelo Spring.
4. **/actuator/mappings** → Mostra todos os mapeamentos de rotas da aplicação.
5. **/actuator/threaddump** → Exibe informações sobre as threads ativas.
6. **/actuator/auditevents** → Mostra eventos de auditoria registrados pela aplicação.

**Personalizando os Endpoints**

Por padrão, apenas o `/actuator/health` é exposto. Para ativar outros endpoints, é necessário configurá-los no arquivo `application.properties` ou `application.yml`.

Exemplo para ativar os endpoints **/health** e **/info**:

```
management.endpoints.web.exposure.exclude=health,info
```

Se quiser expor todos os endpoints disponíveis, use o curinga `*`:

```
management.endpoints.web.exposure.include=*
```

**Personalizando o Endpoint `/info`**

Por padrão, o endpoint `/actuator/info` não retorna nada. Podemos adicionar informações personalizadas no `application.properties`:

```
info.app.name=My Super Cool App.
info.app.description=A crazy fun app, yoohoo!
info.app.version=1.0.0
```

Depois de configurar, acessar `/actuator/info` retornará um JSON com essas informações.