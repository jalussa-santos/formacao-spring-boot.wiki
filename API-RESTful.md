#  Configurações iniciais

### Spring Initializr

- O Spring Initializr, acessado pelo site https://start.spring.io/, é o primeiro passo para criar o projeto. Essa ferramenta serve para criar o projeto com toda estrutura inicial necessária. 

- É possível incluir as configurações necessárias para iniciar, como por exemplo:

1. Linguagem de programação: Java 17 
2. Módulo de configurações do Spring: Spring Boot 3.3.0
3. Gestão de dependências e de build: Gradle

- Dependências:

1. Spring Boot DevTools: módulo do Spring Boot que serve para não precisarmos reiniciar a aplicação a cada alteração feita no código. Isto é, toda vez que salvarmos as modificações feitas no código, ele subirá automaticamente.
2. Lombok: ferramenta para gerar códigos, como esses códigos verbosos do Java, de getter e setter, baseado em anotações. Usaremos o Lombok para deixarmos o código mais simples e menos verboso.
3. Spring Web: Módulo do Spring para desenvolvimento de aplicações Web e API's Rest
