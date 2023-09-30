## Dependências 

Para a configuração do projeto backend, vai ser preciso ter instalado o VSCode, e instalar as extensões do Spring e as Extensões do Java.

[ Spring Boot Tools]( https://spring.io/tools )

[ Java 17 ]( https://www.azul.com/downloads/?package=jdk#zulu )

[ MongoDB ]( https://www.mongodb.com/try/download/community )

### Propriedades do projeto: 

**Arquivo**: application.properties 

1. **spring.data.mongodb.host** <br>
   Valor: localhost
2. **spring.data.mongodb.port** <br>
   Valor: 27017
3. **spring.data.mongodb.database** <br>
   Valor: [Nome do banco]
4. **spring.security.oauth2.client.registration.google.clientId** <br>
   * Descrição: ClientID do google. 
   * Exemplo: BATATINHA@123
5. **security.jwt.token.secret-key** <br>
   * Descrição: Chave utilizada para criptografar o token.
   * Exemplo: BATATINHA@123