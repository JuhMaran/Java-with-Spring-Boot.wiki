## 44. Qualificadores (`@Qualifier`) – Visão Geral

### Autowiring (Injeção Automática)

- Quando usamos **injeção automática** no Spring, ele tenta encontrar e injetar automaticamente um **componente (`@Component`)** que implemente uma determinada **interface**.
- Se houver **apenas uma implementação** da interface, tudo funciona bem.
- Mas... e se existirem **várias implementações**?

### Exemplo com Múltiplos "Coach" (Treinadores)

Digamos que temos a interface `Coach`, e várias classes que a implementam:

```java
@Component
public class CricketCoach implements Coach {
    public String getDailyWorkout() {
        return "Treine arremesso rápido por 15 minutos";
    }
}

@Component
public class TrackCoach implements Coach {
    public String getDailyWorkout() {
        return "Corra uma prova intensa de 5km!";
    }
}

@Component
public class BaseballCoach implements Coach {
    public String getDailyWorkout() {
        return "Pratique rebatidas por 30 minutos";
    }
}

@Component
public class TennisCoach implements Coach {
    public String getDailyWorkout() {
        return "Treine seu voleio de backhand";
    }
}
```

### Problema: Múltiplas Implementações Encontradas

Se você tentar injetar um `Coach` assim:

```java
private Coach myCoach;
```

O Spring não saberá **qual** classe usar, porque há **quatro** opções. O erro será algo como:

```
Erro: o construtor precisa de um único bean, mas foram encontrados 4:

- baseballCoach
- cricketCoach
- tennisCoach
- trackCoach
```

### Solução: Use `@Qualifier` para Especificar

Para resolver esse problema, usamos a anotação `@Qualifier`, que **diz ao Spring exatamente qual bean usar**.

Exemplo com **injeção via construtor**:

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public DemoController(@Qualifier("cricketCoach") Coach myCoach) {
        this.myCoach = myCoach;
    }

    @GetMapping("/dailyworkout")
    public String getDailyWorkout() {
        return myCoach.getDailyWorkout();
    }
}
```

#### Explicação:

- `@Qualifier("cricketCoach")`: indica que o Spring deve injetar o bean com **ID `cricketCoach`**.
- O nome do bean é, por padrão, o **nome da classe com a primeira letra em minúsculo**:  
  `CricketCoach` → `cricketCoach`.

Você também poderia usar outros beans, como:
- `baseballCoach`
- `trackCoach`
- `tennisCoach`

### Também Funciona com Injeção via Setter

Se estiver usando **injeção por método setter**, você também pode aplicar `@Qualifier`.

```java
@Component
public class DemoController {

    private Coach myCoach;

    @Autowired
    @Qualifier("cricketCoach")
    public void setCoach(Coach myCoach) {
        this.myCoach = myCoach;
    }
}
```

### Sobre a Anotação `@Qualifier`

A anotação `@Qualifier` é usada para ajudar o Spring a decidir **qual bean deve ser injetado**, quando há múltiplas opções disponíveis.

Ela pode ser usada em:
- Parâmetros de métodos
- Métodos setters
- Campos (atributos)

## 45. Qualifiers - Coding - Part 1


## 46. Qualifiers - Coding - Part 2