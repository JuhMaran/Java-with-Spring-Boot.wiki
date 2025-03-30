## Explorando os Arquivos do Projeto Spring Boot

O curso apresenta a estrutura de um projeto Spring Boot gerado pelo **Spring Initializr**. Ele explica os diretórios e arquivos principais, incluindo sua função e importância dentro do projeto. Além disso, aborda conceitos como **Maven Wrapper**, **arquivo POM**, **propriedades da aplicação**, **recursos estáticos**, **motores de template** e **testes unitários**.

### Estrutura de Diretórios no Spring Boot

- **`src/main/java`** → Código-fonte principal do aplicativo.
- **`src/main/resources`** → Arquivos de configuração, incluindo o `application.properties`.
- **`src/test/java`** → Arquivos para testes unitários.
- O Spring Boot segue a estrutura padrão do **Maven**.

### Maven Wrapper (`mvnw` e `mvnw.cmd`)

- Permite executar projetos **Maven** sem precisar instalar o Maven localmente.
- Baixa automaticamente a versão correta do Maven quando necessário.
- `mvnw.cmd` (Windows) e `mvnw.sh` (Linux/Mac).
- Se o Maven já estiver instalado, esses arquivos podem ser ignorados ou removidos.

### Arquivo POM (`pom.xml`)

- Contém informações sobre o projeto (Group ID, Artifact ID, etc.).
- Lista **dependências** do projeto, organizadas em **Spring Boot Starters** (coleções de dependências compatíveis).
- Inclui o **Spring Boot Maven Plugin**, usado para empacotar e executar o aplicativo.
- Comandos principais:
    - **Empacotamento:** `mvn package`
    - **Execução:** `mvn spring-boot:run`

### Configuração do Aplicativo (`application.properties`)

- Arquivo principal para configurar o comportamento da aplicação.
- Exemplo de configuração da porta:
  ```properties
  server.port=8585
  ```  
- Suporta **propriedades personalizadas**, que podem ser injetadas via `@Value`.
  ```java
  @Value("${treinador.nome}")
  private String nome;
  ```  

### Recursos Estáticos

- Colocados no diretório **`/static`** (ex: HTML, CSS, JS, imagens, PDFs).
- O Spring Boot os carrega automaticamente.
- **Atenção:** O diretório **`src/main/webapp`** deve ser evitado se a aplicação for empacotada como **JAR**.

### Motores de Template*

- Spring Boot suporta **Thymeleaf, FreeMarker e Mustache** para renderização de páginas dinâmicas.
- Os templates devem ser armazenados em **`/templates`**.

### Testes Unitários

- O Spring Initializr cria um arquivo de teste básico (`Mycoolapplicationtest.java`).
- Pode ser expandido com testes personalizados utilizando JUnit e Mockito.

### Conclusão

O vídeo apresenta um panorama da estrutura de um projeto Spring Boot, destacando a importância de cada diretório e arquivo. Ele também ensina boas práticas sobre configuração, gerenciamento de dependências e execução do projeto. Nos vídeos seguintes, o curso aprofunda cada um desses tópicos.