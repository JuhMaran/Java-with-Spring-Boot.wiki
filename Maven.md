
## Introdução

O **Maven** é uma ferramenta de gerenciamento de projetos amplamente utilizada no desenvolvimento Java. Ele simplifica a
**gestão de dependências e o processo de 'build'** (compilação e execução), automatizando tarefas que, sem ele, teriam
que ser feitas manualmente.

Ao criar um projeto no [Spring Initializr](https://start.spring.io/), é possível gerar um projeto **Maven**, que
facilita o gerenciamento das bibliotecas e 'frameworks' necessários.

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
* Ele também **gerencia dependências transitivas** (se o Spring precisa do Commons Logging, o Maven baixa ambos
  automaticamente).

### Como o Maven funciona?

1. **O desenvolvedor configura um arquivo (pom.xml)** com a lista de dependências.
2. **O Maven verifica primeiro o repositório local** (cache no seu computador).
3. **Se não encontrar a dependência, baixa do repositório central** do Maven na internet.
4. **Armazena os arquivos no repositório local** para reutilização futura.
5. **Compila e executa a aplicação, configurando automaticamente o classpath**.

### Conclusão

O Maven elimina o trabalho manual de baixar e configurar dependências, permitindo que o desenvolvedor fique focado no
código. Com ele, gerenciar bibliotecas se torna muito mais rápido, eficiente e automático.

---

## Estrutura de um projeto Maven

---

## Principais conceitos do Maven