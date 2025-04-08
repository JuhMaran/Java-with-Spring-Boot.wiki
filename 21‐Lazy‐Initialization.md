## 49. Lazy Initialization - Visão Geral

### Inicialização padrão no Spring

- Por padrão, quando sua aplicação Spring é iniciada:
  - Todas as classes marcadas com `@Component`, `@Service`, `@Repository`, etc., são criadas (instanciadas).
  - O Spring cria uma instância de **todos os beans** logo no início e os deixa prontos para uso.
  
### Diagnóstico: Adicionando `println` no construtor

Você pode verificar quais beans estão sendo criados ao iniciar o sistema, adicionando um `System.out.println` dentro dos construtores:

```java
@Component
public class CricketCoach implements Coach {

    public CricketCoach() {
        System.out.println("No construtor: " + getClass().getSimpleName());
    }

    @Override
    public String getDailyWorkout() {
        return "Pratique suas jogadas de críquete!";
    }
}
```

Faça isso para outras classes também (`BaseballCoach`, `TrackCoach`, etc.).

### Resultado ao iniciar a aplicação

```text
No construtor: BaseballCoach
No construtor: CricketCoach
No construtor: TennisCoach
No construtor: TrackCoach
```

Ou seja, **todos os beans são criados na inicialização**, mesmo que alguns nunca sejam usados.

### O que é Lazy Initialization?

- Com **Lazy Initialization** (inicialização preguiçosa), um bean **só será criado quando realmente for necessário**.
- Ele será criado apenas se:
  - For necessário para injeção de dependência.
  - Ou for requisitado diretamente em tempo de execução.

### Como aplicar Lazy Initialization

Basta adicionar a anotação `@Lazy` na classe:

```java
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@Lazy
@Component
public class TrackCoach implements Coach {

    public TrackCoach() {
        System.out.println("No construtor: " + getClass().getSimpleName());
    }

    @Override
    public String getDailyWorkout() {
        return "Corra 5 km intensamente!";
    }
}
```

### Exemplo com `@Lazy`

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public DemoController(@Qualifier("cricketCoach") Coach myCoach) {
        this.myCoach = myCoach;
    }

    // endpoint omitido
}
```

Como estamos injetando apenas o `CricketCoach`, o `TrackCoach` **não será criado**, pois está marcado como `@Lazy`.

### Resultado ao iniciar a aplicação:

```text
No construtor: BaseballCoach
No construtor: CricketCoach
No construtor: TennisCoach
```

> O `TrackCoach` não aparece porque não foi utilizado — o Spring ignorou sua criação por ele ser "preguiçoso".

### E se eu quiser aplicar Lazy a todos os beans?

Se quiser que **todos os beans** da aplicação só sejam criados quando forem realmente necessários, você pode ativar a configuração global no `application.properties`:

```properties
spring.main.lazy-initialization=true
```

- Com isso, **nenhum bean será criado na inicialização** — nem mesmo o `DemoController`.
- Eles só serão criados **quando uma requisição ou uso exigir isso**.

### Diagnóstico com `println` em `DemoController`

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public DemoController(@Qualifier("cricketCoach") Coach myCoach) {
        System.out.println("No construtor: " + getClass().getSimpleName());
        this.myCoach = myCoach;
    }
}
```

### Fluxo da criação com Lazy Global

1. A aplicação inicia — nenhum bean é criado ainda.
2. O usuário acessa `/dailyworkout`.
3. O Spring percebe que precisa do `DemoController`.
4. Para criar o `DemoController`, ele precisa do `CricketCoach`.
5. Então:
   - Primeiro cria o `CricketCoach`.
   - Depois cria o `DemoController`.

```text
No construtor: CricketCoach
No construtor: DemoController
```

### Vantagens e Desvantagens da Lazy Initialization

#### ✅ Vantagens:

- Os objetos só são criados **quando realmente forem usados**.
- Pode **melhorar o tempo de inicialização da aplicação**, principalmente em projetos grandes.

#### ⚠️ Desvantagens:

- Beans web (como `@RestController`) só serão criados após a primeira requisição.
- Problemas de configuração (erros) podem aparecer **tarde demais**, só em tempo de execução.
- Você precisa garantir que o ambiente tenha memória suficiente para carregar os beans quando forem criados.

### Dicas Finais

- Lazy Initialization **vem desativada por padrão**.
- Antes de ativar, **analise se realmente trará benefícios para sua aplicação**.
- **Evite otimizações prematuras** — nem sempre vale a pena complicar algo para ganhar alguns milissegundos.

## 50. Lazy Initialization - Coding - Part 1


## 51. Lazy Initialization - Coding - Part 2