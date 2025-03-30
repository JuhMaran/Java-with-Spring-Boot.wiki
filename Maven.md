
## Introdução

O **Maven** é uma ferramenta de gerenciamento de projetos amplamente utilizada no desenvolvimento Java. Ele simplifica a **gestão de dependências e o processo de 'build'** (compilação e execução), automatizando tarefas que, sem ele, teriam que ser feitas manualmente.

Ao criar um projeto no [Spring Initializr](https://start.spring.io/), é possível gerar um projeto **Maven**, que facilita o gerenciamento das bibliotecas e 'frameworks' necessários.

## O que é Maven?

* É uma ferramenta de **gerenciamento de projetos**.
* Seu uso mais comum é para **gerenciar builds e dependências**.

### Problemas que o Maven resolve

* Projetos Java costumam precisar de **arquivos JAR** adicionais (ex.: Spring, Hibernate, JSON).
* Sem o Maven, o desenvolvedor teria que:
    * **Baixar manualmente** cada JAR do site oficial.
    * **Adicionar esses arquivos ao projeto** e configurar o classpath.

### Como o Maven facilita a vida do desenvolvedor?

* Você apenas informa ao Maven **quais bibliotecas** precisa (ex.: Spring Hibernate).
* O Maven **busca e baixa automaticamente** as dependências necessárias.
* Ele também **gerencia dependências transitivas** (se o Spring precisa do Commons Logging, o Maven baixa ambos automaticamente).

### Como o Maven funciona?

1. **O desenvolvedor configura um arquivo (pom.xml)** com a lista de dependências.
2. **O Maven verifica primeiro o repositório local** (cache no seu computador).
3. **Se não encontrar a dependência, baixa do repositório central** do Maven na internet.
4. **Armazena os arquivos no repositório local** para reutilização futura.
5. **Compila e executa a aplicação, configurando automaticamente o classpath**.

### Conclusão

O Maven elimina o trabalho manual de baixar e configurar dependências, permitindo que o desenvolvedor fique focado no código. Com ele, gerenciar bibliotecas se torna muito mais rápido, eficiente e automático.

---

## Estrutura de um projeto Maven

O **Maven** fornece uma **estrutura de diretórios padrão** para projetos Java. Isso evita que cada equipe crie sua própria organização de arquivos, tornando mais fácil para novos desenvolvedores entenderem a estrutura do projeto.

### Problema antes do Maven

* Cada equipe criava a sua própria estrutura de diretórios.
* Isso dificultava a integração de novos desenvolvedores.

### Solução do Maven: Estrutura Padrão

| **Diretório**      | **Descrição**                                        |
|:-------------------|:-----------------------------------------------------|
| src/main/java      | Código-fonte Java                                    |
| src/main/resources | Arquivos de configuração (properties, YAML, YML, XML |
| src/main/webapp    | Arquivos web (JSP, CSS, JS, imagens)                 |
| src/test           | Código de testes unitários e integração              |
| target/            | Código compilado e artefatos gerados pelo Maven      |

### Exemplo de Estrutura de Projeto

my-super-cool-app
|-- pom.xml
|-- src/
| |-- main/
| | |-- java/
| | |-- resources/
| | |-- webapp/
| |-- test/
|-- target/

### Benefícios da Estrutura Padrão

* Facilita a navegação no projeto.
* Ajuda novos desenvolvedores a localizar rapidamente código, arquivos de configuração e testes.
* A maioria das **IDEs** (Eclipse, IntelliJ, NetBeans) **suporta projetos Maven nativamente**.
* **Projetos são portáteis** entre diferentes IDEs sem necessidade de ajustes.

### Outras Vantagens do Maven

* **Gerenciamento de Dependências**
    * O Maven encontra e baixa os arquivos JAR automaticamente.
    * Não há mais problemas com JARs faltando.

* **Facilidade no Build e Execução**
    * Configura **classpath e build path automaticamente**.
    * Basta rodar um comando para compilar e executar o projeto.

* **Maior Produtividade**
    * Com um conhecimento básico de Maven, você pode rapidamente integrar a novos projetos.
    * Pouca configuração local é necessária, pois o Maven baixa e organiza tudo.

### Conclusão

O **Maven** padroniza a estrutura dos projetos, simplifica o gerenciamento de dependências e facilita o build e a execução do código. Com ele, os desenvolvedores podem se concentrar mais na condição e menos em configurações manuais.

---

## Principais conceitos do Maven