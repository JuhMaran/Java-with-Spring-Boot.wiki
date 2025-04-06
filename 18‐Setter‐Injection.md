## 41. Injeção via Setter - Visão Geral

### Tipos de Injeção no Spring

O Spring oferece dois principais tipos de injeção de dependência:

- **Injeção via Construtor**  
- **Injeção via Setter**

Neste tópico, vamos focar na **injeção via setter**, que consiste em passar dependências para sua classe por meio de métodos `set`.

### Exemplo com Autowired

Vamos considerar o caso em que queremos injetar uma implementação da interface `Coach`.

- O Spring fará a varredura por classes anotadas com `@Component`.
- Encontrando uma classe que implemente `Coach`, como `CricketCoach`, ela será injetada automaticamente.

Por exemplo, no `DemoController`, queremos injetar um `Coach`.

### Processo de Desenvolvimento – Injeção via Setter (passo a passo)

1. Crie métodos `set` em sua classe para receber a dependência.
2. Use a anotação `@Autowired` para o Spring saber que deve injetar a dependência.

### Passo 1: Criar o método setter

```java
@RestController
public class DemoController {

    private Coach myCoach;

    public void setMyCoach(Coach myCoach) {
        this.myCoach = myCoach;
    }

    // ...
}
```

### Passo 2: Usar a anotação `@Autowired` no método setter

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public void setMyCoach(Coach myCoach) {
        this.myCoach = myCoach;
    }

    // ...
}
```

Com isso, o Spring irá cuidar da injeção da dependência nos bastidores.

### Como o Spring processa sua aplicação

**Interface: `Coach.java`**
```java
public interface Coach {
    String getDailyWorkout();
}
```

**Implementação: `CricketCoach.java`**
```java
@Component
public class CricketCoach implements Coach {

    @Override
    public String getDailyWorkout() {
        return "Pratique arremessos rápidos por 15 minutos!";
    }
}
```

**Controlador: `DemoController.java`**
```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public void setMyCoach(Coach myCoach) {
        this.myCoach = myCoach;
    }
}
```

**Simulação do que o Spring faz internamente**
```java
Coach theCoach = new CricketCoach();
DemoController demoController = new DemoController();
demoController.setMyCoach(theCoach);
```

Você também pode usar **qualquer nome de método** para fazer a injeção, não precisa ser necessariamente `set...`.

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public void doSomeStuff(Coach theCoach) {
        this.myCoach = theCoach;
    }
}
```

### Qual tipo de injeção devo usar?

- **Injeção via Construtor**
  - Use quando a dependência **for obrigatória**.
  - É a abordagem recomendada oficialmente pelo time do Spring.

- **Injeção via Setter**
  - Use quando a dependência **for opcional**.
  - Se o Spring não injetar nada, sua aplicação pode usar um valor padrão.

## 42. Injeção via Setter - Codificação

### Preparação

Antes de começar:

- Pare todas as aplicações rodando.
- Feche janelas do projeto.
- Reconstrua o projeto (isso ajuda o Spring a recarregar tudo corretamente).

### Etapas da Codificação

**1. Crie o método setter para a dependência**  
**2. Use `@Autowired` no método setter**

Primeiro, **remova a injeção via construtor**, se existir:

```java
// Remova este trecho
@Autowired
public DemoController(Coach myCoach) {
    this.myCoach = myCoach;
}
```

**Criação da implementação `CricketCoach`:**

```java
@Component
public class CricketCoach implements Coach {

    @Override
    public String getDailyWorkout() {
        return "Pratique arremessos rápidos por 15 minutos! :-)";
    }
}
```

**Classe `DemoController` com Setter Tradicional:**

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public void setMyCoach(Coach myCoach) {
        this.myCoach = myCoach;
    }

    @GetMapping("/dailyworkout")
    public String getDailyWorkout() {
        return myCoach.getDailyWorkout();
    }
}
```

**Exemplo usando método com nome alternativo:**

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public void doSomeStuff(Coach myCoach) {
        this.myCoach = myCoach;
    }

    @GetMapping("/dailyworkout")
    public String getDailyWorkout() {
        return myCoach.getDailyWorkout();
    }
}
```

Você pode dar **qualquer nome** ao método anotado com `@Autowired`, desde que ele receba como parâmetro o tipo correto da dependência. O Spring se encarregará da injeção.

**Resumo:**

- A injeção via setter é útil para dependências **opcionais**.
- Você pode usar **qualquer nome de método**, não precisa seguir o padrão `set...`.
- Basta anotar com `@Autowired`, e o Spring fará o trabalho para você.

## 43. Field Injection

```java
```
