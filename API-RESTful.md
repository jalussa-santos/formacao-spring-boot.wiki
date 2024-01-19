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

### Reiniciando a aplicação automaticamente

- Com o Spring Boot DevTools, ao salvar uma mudança no código o projeto se reunicia automaticamente, mas para isso é necessário configurar o devtools na IDE:

1. `File > Settings > Build, Execution, Deployment > Compiler`: Marcar a opção `Build project automatically`
2. `File > Settings > Advanced Settings`: Marcar a opção `Allow auto-make to start even if developed application is currently running`

### Executando e subindo a aplicação localmente

- Na packge `main`, existe uma classe `application` para dar o start da aplicação. Em projetos tradicionais precisamos de um servidor de aplicação (TomCat, Jetty, Glassfish e Weblogic), e colocávamos o projeto dentro do servidor e o inicializavámos. Dessa forma, ele fazia toda configuração e disponibilizava a aplicação. No Spring Boot, por padrão, o projeto vem com o TomCat como servidor de aplicação e ele já está embutido dentro das dependências do módulo web. Ele não aparece no arquivo de dependências porque está no xml do Spring Boot herdado.

- A classe `application`, possui uma anotação @SpringBootApplication, com um método main. Este chama um método estático denominado run de uma classe do Spring nomeada SpringApplication. Portanto, para rodar o projeto, basta rodar essa classe com o método main, que estamos chamando essa classe do Spring SpringApplication com o método run. É este método que inicializa o projeto.

- Para acessar a aplicação, basta acessar a URL `localhost:8080`

#  Mapeando requisições

###  @RestController
- A anotação @RestController é essencial para que o Spring Boot reconheça a classe como um controlador REST, o que permite que as requisições HTTP sejam devidamente mapeadas para os métodos dentro da classe. Sem essa anotação, o Spring não consegue expor os endpoints da API, o que pode levar ao erro 404 - Not Found ao tentar acessar o recurso. Continue assim, prestando atenção aos detalhes das anotações e ao funcionamento do Spring Boot.

###  @GetMapping
- A anotação @GetMapping é usada para mapear uma requisição HTTP GET para um método específico em um controller. No contexto do projeto, o método olaMundo() na classe HelloController possui a anotação @GetMapping e é mapeado para a URL /hello. Quando você acessar `localhost:8080/hello` no navegador, a mensagem "Hello World!" será exibida.


### @RequestMapping
- A anotação @RequestMapping é usada para mapear uma requisição HTTP para um método específico em um controller. No contexto do projeto, a classe HelloController possui a anotação @RequestMapping("/hello"), o que significa que todos os métodos dentro dessa classe serão mapeados para a URL /hello. Portanto, quando você acessar localhost:8080/hello no navegador, o método correspondente será executado e a mensagem "Hello World!" será exibida.