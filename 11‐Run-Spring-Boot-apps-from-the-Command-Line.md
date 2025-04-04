## 23. Executando aplicações Spring Boot pela Linha de Comando - Visão Geral

### Executando pela Linha de Comando

Durante o desenvolvimento, usamos muito a IDE (como IntelliJ, Eclipse ou NetBeans). Mas, às vezes, queremos rodar nossa aplicação Spring Boot **fora da IDE**, direto no terminal. Isso pode ser útil para testes, produção ou integração contínua.

#### Vantagens:

- Não é preciso abrir a IDE.
- Como usamos Spring Boot, o **servidor já está embutido** no arquivo `.jar`.
- A aplicação é **auto-contida** (self-contained), ou seja:
    - O `.jar` inclui o seu código **e** o servidor (como Tomcat).
    - Não precisa instalar nada a mais.

#### Existem duas formas de executar a aplicação:

- **Opção 1:** Usar o comando `java -jar`
- **Opção 2:** Usar o plugin Maven do Spring Boot com o comando `mvnw spring-boot:run`

### Opção 1: Usar `java -jar`

```bash
java -jar minha-aplicacao.jar
```

Explicação:

- `java`: inicia a JVM.
- `-jar`: executa um arquivo `.jar` (junto com o servidor embutido).
- `minha-aplicacao.jar`: nome do arquivo `.jar` da sua aplicação.

> Sua aplicação já está pronta para rodar com esse comando, sem necessidade de servidor externo ou IDE.

### Opção 2: Usar o Plugin Maven do Spring Boot

Se o projeto tiver o **Maven Wrapper**, você pode usar:

```bash
./mvnw spring-boot:run   # Linux/Mac
mvnw.cmd spring-boot:run # Windows
```

#### O que é o Maven Wrapper?

- Arquivos `mvnw` (Linux/Mac) e `mvnw.cmd` (Windows) são fornecidos no projeto.
- Com eles, **você não precisa ter o Maven instalado**.
- Se o Maven não estiver disponível, o wrapper baixa automaticamente a versão correta.
- Se você já tem o Maven instalado, pode **usar o comando normalmente**:

```bash
mvn clean compile test
```

### Plugin Spring Boot Maven no `pom.xml`

Esse plugin já vem configurado no `pom.xml` quando criamos o projeto pelo Spring Initializr:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

Esse plugin permite:

- Gerar um arquivo `.jar` executável com `mvnw package`
- Executar a aplicação com `mvnw spring-boot:run`

### Processo de Desenvolvimento (passo a passo)

1. Feche sua IDE (IntelliJ, Eclipse etc.).
2. Gere o `.jar` com o comando:
   ```bash
   ./mvnw package
   ```
3. Execute com:
   ```bash
   java -jar target/minha-aplicacao.jar
   ```
4. Ou, execute direto com:
   ```bash
   ./mvnw spring-boot:run
   ```

Se tiver dúvidas sobre qual opção escolher, use a que for mais prática para você no momento. Ambas são úteis, e conhecer as duas é importante para desenvolvimento, testes e implantação em produção.

## 24. Preparando a Aplicação para Executar na Linha de Comando

Antes de iniciar, siga os passos abaixo:

1. Se sua aplicação estiver rodando na IDE, pare a execução.
2. Abra o arquivo pom.xml e remova dependências desnecessárias, como o Actuator e a Segurança, para simplificar o processo.
3. Salve as alterações.
4. Feche a IDE.

Agora sua aplicação está pronta para ser executada diretamente da linha de comando! Dependendo do seu sistema operacional, os comandos podem variar. Em breve, haverá tutoriais específicos para Windows, Mac e Linux.

## 25. Run Spring Boot apps from the Command Line - Microsoft Windows

Xxxxxxxxxxxxxxx

## 26. Run Spring Boot apps from the Command Line - macOS / Linux

Xxxxxxxxxxxxxxx