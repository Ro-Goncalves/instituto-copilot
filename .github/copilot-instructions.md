## Visão Geral do Projeto

Este projeto é um site pessoal e blog para "Rodrigo Gonçalves | RG Brain Labs". O propósito é servir como um portfólio digital para apresentar projetos, habilidades e um blog técnico com artigos. O público-alvo é a comunidade de tecnologia interessada nos artigos publicados.

As funcionalidades principais são:

- **Página Inicial:** Apresenta uma introdução sobre o autor e sua marca "RG Brain Labs".
- **Sistema de Artigos:** Permite a publicação de artigos escritos em Markdown, com metadados gerenciados via JSON.
- **Navegação de Conteúdo:** Oferece múltiplas visualizações para os artigos, incluindo um índice, uma visão geral, uma página de estudo e a leitura por seções individuais.
- **Design Responsivo:** O site se adapta a diferentes tamanhos de tela, com um menu específico para dispositivos móveis.

## Stack de Tecnologia

- **Backend:**
  - **Linguagem:** Java 17
  - **Framework:** Spring Boot 3
  - **Template Engine:** Thymeleaf
  - **Processamento de Markdown:** CommonMark-java
- **Frontend:**
  - **Linguagens:** HTML, CSS, JavaScript
  - **Frameworks/Bibliotecas:** Bootstrap 5 (via CDN), Font Awesome (via CDN)
- **Build & Automação:**
  - **Ferramenta de Build:** Maven
- **Testes:**
  - **Frameworks:** JUnit 5, Mockito
- **Infraestrutura:**
  - **Containerização:** Docker, Docker Compose

## Diretrizes de Codificação

- **Arquitetura:** O projeto segue o padrão Ports and Adapters (Arquitetura Hexagonal), com uma separação clara entre controller, domain e infrastructure.

- **Gerenciamento de Conteúdo:** Os artigos são mantidos como arquivos Markdown, com metadados centralizados em articles-metadata.json. A lógica de negócio (como navegação entre seções) deve ser centralizada na camada de domain (ArticleService).

- **Templates (Thymeleaf):** Todas as páginas devem utilizar um layout base (base.html) e definir seu conteúdo principal dentro de um fragmento `<main th:fragment="main-content">`.

- **Mensagens de Commit:** Devem seguir um padrão estrito de Conventional Commits, com tipo, escopo e descrição em português, conforme detalhado no arquivo .prompts/commit-message.md.

- **Estilo de Código:** O código Java segue as convenções padrão do Spring Boot. O CSS é organizado em style.css utilizando variáveis CSS para o tema.

## Estrutura do Projeto

A estrutura do projeto está organizada para refletir a arquitetura Ports and Adapters.

- **portifolio:** Raiz do código-fonte Java.
  - **controller/:** Camada de entrada (Adapter). Expõe os endpoints HTTP (ArticleController, HomeController).
  - **domain/:** Camada central. Contém a lógica de negócio e orquestração (ArticleService).
  - **infrastructure/:** Camada de saída (Adapter). Responsável por interações externas, como leitura de arquivos e conversão de dados (ArticleRepository, MarkdownConverter, ArticleMapper).

- **resources:** Recursos da aplicação.
  - **articles/:** Contém os arquivos .md dos artigos, organizados em subdiretórios por articleId.
  - **static/:** Arquivos estáticos (CSS, JS, imagens).
  - **templates/:** Templates Thymeleaf.
    - **layout/:** Fragmentos reutilizáveis como base.html, header.html e footer.html.
  - **articles-metadata.json:** Arquivo central com os metadados de todos os artigos.

- **java/:** Código dos testes unitários e de integração.

- **Dockerfile:** Define o ambiente para build e execução da aplicação em um contêiner.

## Recursos Disponíveis

Os seguintes comandos e ferramentas estão disponíveis para gerenciar o ciclo de vida do projeto:

- **Execução (Desenvolvimento):** mvn spring-boot:run - Inicia a aplicação com hot-reload via Spring Boot DevTools.

- **Build:** mvn package - Compila o código e empacota a aplicação em um arquivo .jar executável.

- **Testes:** mvn test - Executa a suíte de testes do projeto (JUnit/Mockito).

- **Containerização (Docker):**
  - docker-compose up --build: Constrói a imagem Docker e inicia os serviços definidos no docker-compose.yml (perfis hml e prd).
  - docker-compose down: Para e remove os contêineres.