## 49. Lazy Initialization - Visão Geral

### 🔄 Inicialização dos Beans

- Por padrão, quando sua aplicação Spring inicia, **todos os beans são criados imediatamente**.
- Isso inclui todos os beans anotados com `@Component`, `@Service`, `@Repository`, `@Controller`, etc.
- O Spring cria uma instância de cada bean e os deixa prontos para uso.

### 🛠 Diagnóstico: adicionando `println` no construtor

```java
@Component
public class CricketCoach implements Coach {

    public CricketCoach() {
        System.out.println("In constructor: " + getClass().getSimpleName());
    }

}
```

- `getClass().getSimpleName()` imprime o nome da classe, útil para ver quais beans estão sendo instanciados.

---

### ▶ Quando iniciamos a aplicação:

```
In constructor: BaseballCoach  
In constructor: CricketCoach  
In constructor: TennisCoach  
In constructor: TrackCoach  
```

- Isso mostra que todos os beans são criados na inicialização, mesmo que não sejam usados ainda.

---

### 💤 O que é Lazy Initialization?

- Lazy Initialization significa que **o bean só será criado quando for realmente necessário**.
- Um bean **só é inicializado se**:
  - For usado em uma injeção de dependência.
  - For solicitado diretamente no código.

### 🔧 Usando `@Lazy` em uma classe

```java
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@Lazy
@Component
public class TrackCoach implements Coach {

    public TrackCoach() {
        System.out.println("In constructor: " + getClass().getSimpleName());
    }

}
```

### ✅ Injetando apenas o `CricketCoach`

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public DemoController(@Qualifier(value = "cricketCoach") Coach myCoach) {
        this.myCoach = myCoach;
    }

}
```

- Nesse exemplo, o `TrackCoach` **não será inicializado**, pois não está sendo injetado.
  
**Saída esperada:**

```
In constructor: BaseballCoach  
In constructor: CricketCoach  
In constructor: TennisCoach  
```

---

### 🧩 E os outros beans?

- Se quiser aplicar Lazy Initialization a **outros beans**, será necessário adicionar `@Lazy` em cada classe.
- Isso pode se tornar **trabalhoso** em aplicações grandes.

### 🌐 Configuração Global com `application.properties`

Para ativar Lazy Initialization para **todos os beans**, use:

```properties
spring.main.lazy-initialization=true
```

- Agora, **nenhum bean será criado** até que seja realmente necessário.
- Até mesmo o `DemoController` só será criado quando sua rota for acessada.

### 🖨 Adicionando `println` no `DemoController`

```java
@Component
public class CricketCoach implements Coach {

    public CricketCoach() {
        System.out.println("In constructor: " + getClass().getSimpleName());
    }

}

@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired    
    public DemoController(@Qualifier(value = "cricketCoach") Coach myCoach) {
        System.out.println("In constructor: " + getClass().getSimpleName());
        this.myCoach = myCoach;
    }
}
```

---

### 🔁 Como funciona o carregamento?

1. O usuário acessa o endpoint REST `/dailywork`.
2. O Spring identifica que precisa do `DemoController`.
3. Para criar o `DemoController`, ele precisa do `CricketCoach`.
4. Então o Spring cria primeiro o `CricketCoach`, depois o `DemoController`.

**Saída esperada:**

```
In constructor: CricketCoach  
In constructor: DemoController  
```

### ⚖️ Vantagens e Desvantagens

**✅ Vantagens**
- Cria os objetos **somente quando são usados**.
- Pode melhorar o **tempo de inicialização da aplicação**, especialmente se ela tiver muitos beans.

**⚠️ Desvantagens**
- Beans como `@RestController` **não serão criados até serem chamados pela primeira vez**.
- Problemas de configuração só serão detectados **no momento da criação**, e não na inicialização.
- É preciso garantir que o sistema tenha **memória suficiente** para os beans quando forem carregados.

### 🧠 Dica final

- Lazy Initialization está **desativado por padrão**.
- Antes de ativá-lo, **teste e analise sua aplicação**.
- Evite a **otimização prematura** — só use se realmente trouxer benefícios.
