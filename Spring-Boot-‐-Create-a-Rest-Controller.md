## Spring Boot - Criando um Rest Controller

Nete tópico, é demonstrado como criar um **REST Controller** simples no **Spring Boot**. O objetivo é resolver o problema da página de erro ao iniciar a aplicação, criando um **endpoint** que retorna a mensagem `“Hello World!”`.

### O que é um REST Controller?

* Um **REST Controller** é um componente do **Spring Boot** que permite expor endpoints HTTP.
* Ele responde a requisição **GET, POST, PUT, DELETE**, entre outras.
* Para definir um controlador REST, utilizamos a anotação `@RestController`.

### Criando um REST Controller no Spring Boot

1. Criar um novo pacote para organizar os controladores
    * Nome sugerido: `rest`
    * Exemplo: `com.luv2code.springboot.demo.mycoolapp.rest`
2. Criar uma nova classe para o controlador
    * Nome da classe: `FunRestController.java`
3. Adicionar a anotação `@RestController`
    * Isso indica que a classe é um controlador REST
4. Criar um método para responder a requisição HTTP GET
   Utilizar a anotação `@GetMapping(“/”)` para expor o endpoint.
   Retornar uma string com `“Hello World!”`.

### Código Completo do Controlador REST

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class FunRestController {

   // expose "/" that return "Hello World"
   @GetMapping("/")
   public String sayHello() {
       return "Hello World";
   }
}
```

### Executando e Testando o Controlador REST

1. Rodar a aplicação Spring Boot.
2. Abrir o navegador e acessar `http://localhost:8080/`
3. O navegador exibirá a mensagem: `“Hello World!”`.

### Conclusão

Criar um **REST Controller** no Spring Boot é simples e rápido. Com poucas linhas de código, é possível configurar um endpoint funcional. Esse é apenas o começo, e nos próximos passos, será possível expandir a aplicação com novos endpoints, dados dinâmicos e integrações mais complexas.