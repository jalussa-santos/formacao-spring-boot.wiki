#  Spring

### Spring Framework 

Framework desenvolvido de maneira modular, na qual cada recurso que ele disponibiliza é representado por um módulo, que pode ser adicionado em uma aplicação java conforme as necessidades. Criado em meados de 2002 por Rod Johnson, que se tornou bastante popular e adotado ao redor do mundo devido a sua simplicidade e facilidade de integração com outras tecnologias. Exemplos de módulos: 

* Spring MVC: módulo para desenvolvimento de aplicações Web e API's Rest; o módulo Security;

* Spring Security: módulo para lidar com controle de autenticação e autorização da aplicação;

* Spring Transactions: módulo para gerenciar o controle transacional;

* Spring Boot: módulo de configurações do Spring.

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
