## SPRING BOOT INITIALIZR DEMO

O vídeo demonstra como usar o **Spring Boot Initializr** para criar rapidamente um projeto Spring Boot. Ele também
explica brevemente o papel do **Maven** na gestão de dependências e apresenta o processo de configuração, importação e
execução de um projeto Spring Boot.

### Spring Boot Initializr

* Ferramenta online para criar projetos Spring Boot rapidamente: [Spring Initializr](https://start.spring.io/)
* Permite selecionar dependências e configura automaticamente o projeto.
* Gera um projeto **Maven** ou **Gradle**, pronto para importar no IDE (Eclipse, IntelliJ, NetBeans).

![Imagem - Spring initializr]()

### Maven - O Gerenciador de Dependências

* Facilita a inclusão de bibliotecas no projeto (ex.: Spring, Hibernate, JSON).
* Evita downloads e configurações manuais dos arquivos JAR.
* Automaticamente baixa e gerencia dependências necessárias para compilação e execução.

### Passo a passo para Criar um Projeto Spring Boot

1. Configurar o projeto no Spring Boot Initializr
    * Tipo (Project): Maven
    * Linguagem (Language): Java Versão (Spring Boot): Escolher a mais recente estável (evitar Snapshot)
    * Grupo (Group): `com.luv2code.springboot.demo`
    * Artefato (Artifact): `mycoolapp`
    * Dependências (Dependencies): Spring Web

   ![Imagem - Spring initializr - campos preenchidos]()

2. Baixar o arquivo ZIP

    * Clicar em **Generate** para baixar o projeto gerado.

3. Descompactar o arquivo ZIP

    * Criar um diretório para organizar os projetos (ex.: dev-spring-boot)

4. Importar o projeto no IDE

    * Abrir o IDE e importar o projeto **Maven**
    * Aguardar a importação e o ‘download’ das dependências

### Executando o Projeto Spring Boot

* O projeto possui um arquivo principal `MycoolappApplication.java.`
* Utiliza a anotação `@SpringBootApplication` para inicializar a aplicação.
* O Spring Boot possui um **servidor embutido (Tomcat)**.
* Para rodar a aplicação, basta executá-la como um **aplicativo Java**.
* O servidor inicia na porta **8080** (`localhost:8080`)
* Inicialmente, retorna uma **página de erro** porque ainda não há código implementado.

### Conclusão

O Spring Boot Initializr é uma ferramenta essencial para iniciar projetos de forma rápida e organizada. O Maven
simplifica a gestão de dependências, e a execução do projeto é facilitada pelo servidor embutido no Spring Boot. Nos
próximos passos, é necessário adicionar **controladores e páginas** para tornar a aplicação funcional.
