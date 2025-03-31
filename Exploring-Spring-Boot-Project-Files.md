## Explorando os Arquivos do Projeto Spring Boot

O **Spring Boot** organiza seus projetos seguindo o padrão do **Maven**, o que facilita a estruturação do código-fonte, arquivos de configuração e testes. Além disso, utiliza o **Maven Wrapper (mvnw)** para rodar o projeto sem necessidade de instalação manual do Maven. O **pom.xml** gerencia as dependências do projeto e inclui os **Starters do Spring Boot **, que simplificam a compatibilidade entre bibliotecas.

O **arquivo application.properties** centraliza configurações do aplicativo, como porta do servidor e propriedades personalizadas. O Spring Boot também gerencia recursos estáticos e suporta motores de templates como **Thymeleaf** para renderização de páginas dinâmicas. Por fim, os testes unitários são organizados na pasta **src/test/java**, garantindo a qualidade da aplicação.

### Estrutura do Projeto (Baseada no Maven)

- **src/main/java** → Código-fonte Java do aplicativo.
- **src/main/resources** → Arquivos de configuração (ex.: `application.properties`).
- **src/test/java** → Código para testes unitários.

### Maven Wrapper (mvnw)

- Permite rodar o projeto sem instalar o Maven manualmente.
- Se necessário, baixa automaticamente a versão correta do Maven.
- **Comandos principais:**
    - Windows: `mvnw clean compile test`
    - Linux/Mac: `./mvnw clean compile test`
- Se o Maven já estiver instalado, os arquivos `mvnw` podem ser ignorados.

### Arquivo pom.xml (Gestão de Dependências)

- Define configurações do projeto (**groupId, artifactId, version**).
- Inclui **Starters do Spring Boot**, que agrupam dependências compatíveis (ex.: `spring-boot-starter-web`).
- Garante que todas as bibliotecas tenham versões adequadas.

### Spring Boot Maven Plugin

- Facilita o empacotamento e execução do projeto.
- **Comandos principais:**
    - **Empacotar** → `mvn package` ou `./mvnw package`
    - **Executar** → `mvn spring-boot:run` ou `./mvnw spring-boot:run`

### Código-fonte do Projeto

- **MycoolappApplication.java** → Classe principal gerada pelo Spring Initializr.
- **FunRestController.java** → Controlador REST simples criado anteriormente.

### Propriedades da Aplicação (`application.properties`)

- Arquivo central para configurações do Spring Boot.
- Criado automaticamente pelo Spring Initializr, mas inicia vazio.
- Permite configurar, por exemplo:
    - Porta do servidor → `server.port=8585`
    - Propriedades personalizadas → `treinador.nome=Mickey`

### Conteúdo Estático

- Arquivos estáticos devem ser colocados em **`src/main/resources/static`**.
- Exemplo de recursos:
    - **HTML, CSS, JavaScript, imagens, PDFs**.
- **Atenção:** Não utilize `src/main/webapp` se o projeto for empacotado como **JAR**.

### Templates (Motores de Modelos)

- Spring Boot suporta motores de template como:
    - **Thymeleaf** (mais utilizado no curso)
    - **FreeMarker**
    - **Mustache**
- Os templates devem ser armazenados em **`src/main/resources/templates`**.

### Testes Unitários

- Arquivos de testes ficam em **`src/test/java`**.
- Criados automaticamente pelo Spring Initializr.
- O arquivo **MycoolapplicationTest.java** contém um teste básico e pode ser expandido.

### Conclusão

- O **Spring Boot** segue a estrutura do Maven para organizar projetos de forma eficiente.
- O **Maven Wrapper (mvnw)** facilita a execução sem instalação manual do Maven.
- O **pom.xml** gerencia dependências e usa **Starters** para garantir compatibilidade.
- O **arquivo `application.properties`** centraliza configurações.
- O Spring Boot facilita a manipulação de **recursos estáticos e templates**.
- Testes unitários são importantes e bem integrados ao projeto.