# ResponseEntity

### HTTP 204 No Content
- O uso da classe ResponseEntity no método de exclusão permite controlar a resposta devolvida pela API. No código apresentado, o método de exclusão retorna um ResponseEntity com o código HTTP 204 No Content, indicando que a exclusão foi realizada com sucesso e sem conteúdo. Isso garante uma resposta adequada para a requisição de exclusão. O noContent() cria um objeto e chamamos o build() para construir o objeto ResponseEntity.

### HTTP 200 Ok
- No método de listagem apresentado, o ResponseEntity é utilizado para retornar a lista de médicos ativos. O código retorna um ResponseEntity contendo a lista de médicos no formato de página, com o código HTTP 200 OK. Isso garante uma resposta adequada para a requisição de listagem.

### HTTP 201 Created
- O código de resposta HTTP 201 Created é utilizado para indicar que uma requisição de criação foi bem-sucedida. No contexto do código apresentado, o ResponseEntity com o código 201 é retornado no método de cadastro de um novo médico, indicando que o cadastro foi realizado com sucesso. Isso garante uma resposta adequada para a requisição de criação.

- O Created pode retornar um cabeçalho, o cabeçalho Location, que indica o endereço do recurso cadastrado na API. Ele é utilizado para informar ao cliente onde encontrar o recurso recém-criado.