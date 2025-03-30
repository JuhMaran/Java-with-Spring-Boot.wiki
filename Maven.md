
### O que é Maven?

- Maven é uma ferramenta de gerenciamento de projetos para aplicações Java.
- Seu principal uso é gerenciar **dependências** e **construção de projetos**.

### Problema que o Maven Resolve

- Antes do Maven, os desenvolvedores precisavam **baixar manualmente** cada arquivo JAR e adicioná-los ao projeto.
- O Maven **automatiza** esse processo, baixando e gerenciando dependências automaticamente.

### Como o Maven Funciona?

- O desenvolvedor cria um arquivo de configuração (`pom.xml`) listando as dependências necessárias.
- O Maven verifica primeiro um **repositório local** (cache do computador).
- Caso não encontre os arquivos, ele busca no **Maven Central Repository** e armazena localmente para uso futuro.

### Estrutura de um Projeto Maven

- O Maven fornece uma **estrutura de diretórios padrão**, facilitando a organização e a colaboração entre desenvolvedores.
- Principais diretórios:
    - `src/main/java`: código-fonte do projeto.
    - `src/main/resources`: arquivos de configuração e propriedades.
    - `src/main/webapp`: arquivos web como HTML, CSS e JSP.
    - `src/test/java`: código de testes unitários.
    - `target/`: saída do projeto compilado.

### Benefícios do Maven

- **Gerenciamento de dependências** automático, sem necessidade de baixar JARs manualmente.
- **Facilidade de construção e execução** de projetos sem configurar manualmente o classpath.
- **Portabilidade**, permitindo abrir projetos em diferentes IDEs como Eclipse, IntelliJ e NetBeans sem problemas.
- **Facilidade de onboarding**, pois um novo desenvolvedor pode rapidamente entender a estrutura do projeto.

### O Arquivo POM (`pom.xml`)

- **Projeto Model Object (POM)** é o arquivo central de configuração do Maven.
- Contém:
    - **Metadados do projeto** (nome, versão, empacotamento).
    - **Dependências** (bibliotecas necessárias).
    - **Plugins** (tarefas adicionais como relatórios de testes).

### Coordenadas do Projeto

- Cada dependência no Maven é identificada por três atributos:
    - **Group ID**: Nome da organização/projeto (ex: `org.springframework`).
    - **Artifact ID**: Nome da biblioteca específica (ex: `spring-core`).
    - **Version**: Versão específica do artefato (ex: `5.3.10`).
- Essas coordenadas são essenciais para que o Maven saiba exatamente qual biblioteca baixar.

### Onde Encontrar Dependências Maven?

- **Sites oficiais** dos projetos (ex: site do Spring, Hibernate).
- **Maven Central Repository** (`https://search.maven.org`) – um local único para buscar bibliotecas e suas versões.

### Conclusão

O Maven é uma ferramenta poderosa que **simplifica o gerenciamento de dependências, padroniza a estrutura de projetos** e **torna a construção e execução mais eficiente**. Isso o torna essencial para qualquer desenvolvedor Java moderno.