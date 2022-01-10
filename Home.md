# Documentação para API
<p>Documentação da API do Desafio proposto para implementação de um sistema Backend utilizando o padrão restful, linguagem typescript, sequelize como ORM . </p>

## Dependências utilizadas:

<p> Nesta seção serão abordadas as dependências utilizadas para a construção do código fonte.</p>

### Dependências typescript:

|Dependência  |Versão     |
|:------------|:----------|
|@types/node  |17.0.8     |
|@types/validator|13.7.1  |
|@types/express|2.0.15    |
|typescript   |4.5.4      |
|express      | 4.17.2    |
|sequelize    | 6.12.5    |
|sequelize-cli| 6.3.0     |
|mysql2       |2.3.3      |

### Dependências javascript:

|Dependência  |Versão     |
|:------------|:----------|
|express      | 4.17.2    |
|sequelize    | 6.12.5    |
|sequelize-cli| 6.3.0     |
|mysql2       |2.3.3      |
|nodemon      |2.0.15     |

##Executando o código
###Typescript
<p>Para executar o código utilizado typescript deve-se executar os seguintes comandos:</p>

```console 
D:/Vaga_backend/backend_typescript> tsc
```

<p>Após a execução deste comando será gerado uma diretório "./dist", que contém os arquivos .js que foram transpilados.<br/>
Para executar a API basta executar o arquivo "server.js" utilizando o comando:
</p>

``` console
D:/Vaga_backend/backend_typescript> node dist/server.js
```
###Javascript
<p>Para executar o código utilizado Javascript deve-se executar os seguintes comandos:</p>
 
```console
D:/Vaga_backend/backend_typescript> npm start
```
##Urls:

|methods|urls|Descrição|
|:------|:---|:--------|
|get    |/users| retorna todos os usuários|
|get    |/users/:id| retorna o usuário referente ao valor do id|
|post   |/users| cadastra um novo usuário|
|put    |/users/:id| altera o usuário referente ao id|
|delete |/users/:id| deleta o usuário referente ao id|
|get    |/roles| retorna todos os roles|
|get    |/roles/:id| retorna a role referente ao valor do id|
|post   |/roles| cadastra uma nova role|
|put    |/roles/:id| altera a role referente ao id|
|delete |/roles/:id| deleta a role referente ao id|

## JSON
<p> Nesta seção serão descritos os dados JSON utilizados para a comunicação com a API.</p>

### Roles
<p> Para a criação e alteração de uma role, basta seguir o exemplo abaixo:</p>

```JS
        {
        "name": "Role T1 versao4",
        "description": "descrição para Role 1",
        "status": "Active"
        }
```

<p>Uma busca por roles retorna as seguintes informações: </p>

```JS
        {
        "id":1,
        "name": "Role T1 versao4",
        "description": "descrição para Role 1",
        "status": "Active",
        "created_at": "2021-05-21T20:03:37.000Z",
        "updated_at": "2021-05-21T20:03:37.000Z"
        }
```

### Users

<p> Para a criação e alteração de um usuário, basta seguir o exemplo abaixo:</p>

 ```JS
       {
        "name": "user",
        "lastName": "lastName"
        "email":"user@lastName.com",
        "userName":"lastName",
        "roleId": "1",
       }
```
<p>Quando realizado uma busca por um usuário será retornado suas informações bem como a role em que ele participa, como no exemplo abaixo:</p>

```JS
        {
        "id":1,
        "name": "user",
        "lastName": "lastName"
        "email":"user@lastName.com",
        "userName":"lastName",
        "created_at": "2021-05-21T20:03:37.000Z",
        "updated_at": "2021-05-21T20:03:37.000Z"
        "roleId": "1",
        "Roles":[
                 {
                  "id":1,
                  "name": "Role T1 versao4",
                  "description": "descrição para Role 1",
                  "status": "Active",
                  "created_at": "2021-05-21T20:03:37.000Z",
                  "updated_at": "2021-05-21T20:03:37.000Z"
                 }         
                ]
        }
```

## Mensagens de erro

### GET
<p> Em uma requisição GET serão enviadas duas mensagens de erro representadas a baixo:
</p>

* 500: caso ocorra um erro do lado do servidor;
* JSON: informando que não foi encontrado um ou mais elementos no banco de dados, como no exemplo a baixo:

```JS
 { "error": "Not Fond"}
```
### UPDATE
<p> Em uma requisição UPDATE serão enviadas duas mensagens de erro representadas a baixo:
</p>

* 500: caso ocorra um erro do lado do servidor;
* JSON: informando que existe algum valor inválido, como no exemplo a baixo:

```JS
 { "error": "Entrada inválida"}
```
### POST
<p> Em uma requisição POST serão enviadas duas mensagens de erro representadas a baixo:
</p>

* 500: caso ocorra um erro do lado do servidor;
* JSON: informando que existe algum valor inválido, como no exemplo a baixo:

```JS
 { "error": "Entrada inválida"}
```
### DELETE
<p> Em uma requisição DELETE será enviada uma mensagem de erro informando um status 500.
</p>

