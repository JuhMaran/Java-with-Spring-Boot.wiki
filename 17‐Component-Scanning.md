## 38. Varredura de Componentes (Component Scanning) – Visão Geral

### O que é a varredura de componentes?

O Spring escaneia suas classes Java em busca de **anotações especiais**, como `@Component`, **e registra automaticamente os beans (componentes)** no contêiner do Spring.

### Código-fonte Java

No nosso projeto, temos os seguintes arquivos:

- `SpringcoredemoApplication.java`: classe principal da aplicação Spring Boot. Ela é criada automaticamente quando usamos o Spring Initializr.
- `DemoController.java`: um `RestController` que criamos em um vídeo anterior.

**Arquivo: `SpringcoredemoApplication.java`**

```java
package com.juhmaran.springcoredemo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringcoredemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringcoredemoApplication.class, args);
	}
}
```

Essa anotação `@SpringBootApplication` ativa três recursos importantes:

- Configuração automática
- Varredura de componentes
- Outras configurações adicionais

Essa anotação é composta por:

| Anotação                   | Descrição                                                              |
|:---------------------------|:-----------------------------------------------------------------------|
| `@EnableAutoConfiguration` | Ativa a configuração automática do Spring Boot.                        |
| `@ComponentScan`           | Ativa a varredura de componentes no pacote atual e em subpacotes.      |
| `@Configuration`           | Permite registrar beans extras com `@Bean` ou importar outras classes. |

A classe `SpringApplication` inicializa sua aplicação: ela cria o **Application Context**, registra todos os beans encontrados e inicia o servidor embutido (como o Tomcat).

### Entendendo melhor a varredura de componentes

Por padrão, o Spring Boot **começa a varredura a partir do mesmo pacote da classe principal** (a que tem o `@SpringBootApplication`) e também escaneia todos os subpacotes recursivamente.

Isso significa que você **não precisa configurar o nome do pacote base manualmente**, desde que tudo esteja organizado dentro do mesmo pacote raiz.

**Exemplo:**

Se sua aplicação principal estiver em:

```java
com.juhmaran.springcoredemo
```

O Spring também vai escanear automaticamente:

```java
com.juhmaran.springcoredemo.common
com.juhmaran.springcoredemo.controller
com.juhmaran.springcoredemo.entity
com.juhmaran.springcoredemo.repository
com.juhmaran.springcoredemo.rest
com.juhmaran.springcoredemo.service
```

### Erro comum – Pacotes fora da estrutura principal

Se você criar pacotes fora do pacote principal, o Spring **não vai escaneá-los automaticamente**. Exemplo:

```java
src/main/java/com/juhmaran/demo/utils
```

Esse pacote está fora da estrutura `com.juhmaran.springcoredemo`, portanto o Spring não vai escanear esse local automaticamente. Isso pode causar erros difíceis de identificar, como dependências que não são injetadas.

### E se eu quiser escanear outros pacotes?

Se você quiser que o Spring escaneie pacotes fora do padrão, você pode **informar isso manualmente**, usando o parâmetro `scanBasePackages`:

```java
@SpringBootApplication(
	scanBasePackages = {
		"com.juhmaran.springcoredemo",
		"com.juhmaran.utils",
		"org.exemplo.carrinho",
		"edu.universidade.sistema"
	})
public class SpringcoredemoApplication {
	public static void main(String[] args) {
		SpringApplication.run(SpringcoredemoApplication.class, args);
	}
}
```

Assim, você informa ao Spring exatamente quais pacotes ele deve escanear em busca de componentes.

### Conclusão

* O Spring escaneia suas classes para encontrar componentes automaticamente.
* A anotação `@SpringBootApplication` facilita muito isso.
* Por padrão, ele escaneia apenas o pacote principal e seus subpacotes.
* Se quiser usar pacotes diferentes, você precisa configurá-los manualmente usando `scanBasePackages`.

## 39. Component Scanning - Coding - Part 1

```java
```

## 40. Component Scanning - Coding - Part 2

```java
```








