## 34. Injeção via Construtor – Parte 1

Acesse o site: [https://start.spring.io/](https://start.spring.io)

**Configurações do projeto:**
- **Tipo de Projeto**: Maven
- **Linguagem**: Java
- **Versão do Spring Boot**: 3.4.4 (no curso foi usada a 3.3.0)
- **Metadados**:
  - **Group**: com.juhmaran (no curso: com.luv2code)
  - **Artifact**: springcoredemo
  - **Name**: springcoredemo
  - **Description**: Demo project for Spring Boot
  - **Package name**: com.juhmaran.springcoredemo
  - **Packaging**: Jar
  - **Java**: 21 (no curso: 17)
- **Dependências**:
  - Spring Boot DevTools
  - Spring Web

Após configurar, clique no botão **"Generate"** para baixar o projeto (um arquivo `.zip`).

**Organização local do projeto**:
1. Extraia o conteúdo do `.zip`.
2. Mova a pasta do projeto para o diretório onde você está organizando o código do curso.
3. Renomeie a pasta para `01-injecao-construtor`.
4. Importe o projeto no IntelliJ (basta arrastar a pasta e soltá-la no IntelliJ).
5. Aguarde o download e sincronização das dependências do Maven.


## 35. Injeção via Construtor – Parte 2

### Passo 1: Criar interface de dependência

Crie uma interface chamada `Coach`:

```java
package com.juhmaran.springcoredemo;

public interface Coach {
    String getDailyWorkout();
}
```

### Passo 2: Criar uma classe que implementa a interface

Crie a classe `CricketCoach`, marcando-a como um componente Spring:

```java
package com.juhmaran.springcoredemo;

import org.springframework.stereotype.Component;

@Component
public class CricketCoach implements Coach {

    @Override
    public String getDailyWorkout() {
        return "Pratique boliche rápido por 15 minutos.";
    }
}
```

> A anotação `@Component` indica que essa classe será gerenciada automaticamente pelo Spring (ou seja, se tornará um *bean*).

### Passo 3: Criar o Controller REST

Crie a classe `DemoController`:

```java
package com.juhmaran.springcoredemo;

import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public DemoController(Coach myCoach) {
        this.myCoach = myCoach;
    }
}
```

> O `@Autowired` informa ao Spring para injetar automaticamente a dependência no construtor.  
> Se houver apenas um construtor, essa anotação é opcional.

#### Passo 4: Criar um endpoint GET

Adicione o método para expor a funcionalidade via URL:

```java
package com.juhmaran.springcoredemo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public DemoController(Coach myCoach) {
        this.myCoach = myCoach;
    }

    @GetMapping("/dailyworkout")
    public String getDailyWorkout() {
        return myCoach.getDailyWorkout();
    }
}
```

Acesse no navegador: [http://localhost:8080/dailyworkout](http://localhost:8080/dailyworkout)

Você verá a mensagem: "Pratique boliche rápido por 15 minutos."

### Dica: Habilitar recarregamento automático no IntelliJ

Se o DevTools não estiver recarregando automaticamente:
1. Vá em **File > Settings (ou Preferences no macOS)**.
2. Acesse **Advanced Settings**:
   - Marque a opção **"Allow auto-make..."**.
3. Em **Build, Execution, Deployment > Compiler**:
   - Marque a opção **"Build project automatically"**.

Com essas opções ativadas, alterações salvas no código serão recarregadas automaticamente.

