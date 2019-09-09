# Índice

1. [Users](#Users)
2. [Authentication](#Autenticação)
3. [Withdrawals](#Withdrawals)
4. [Transfers](#Transfers)
5. [Reports](#Backoffice)

***

# Contexto

A API sempre utilizará o usuário autenticado, como contexto (conforme descrito em na sessão de autenticação). Ou seja, para saques e transferências, o dinheiro sacado sairá da carteira do usuário de contexto. 

***


### Users
**Criação de usuários**

```http
POST /api/v1/users
```

**Parâmetros**:


| Parâmetro | Descrição                                  | Obrigatório |
|-----------|--------------------------------------------|--------------
| email     | Um email válido no formato `user@mail.com` | Sim         |
| password  | Qualquer sequência de caracteres           | Sim         |
| name      | O nome do usuário                          | Sim         |

**Exemplo de requisição válida**

```json
{
  "email": "user@mail.com",
  "password": "userpassword",
  "name": "User"
}
```

**Response de sucesso**

```http
status_code: 201

{
  "id": 1,
  "email": "user@mail.com",
  "name": "User"
}
```

**Em caso de parâmetros inválidos**

```http
status_code: 400

{
  "errors": {
    "email": ["has invalid format"]
  }
}
```

**Nota**: A criação de usuário deposita automaticamente R$1000,00 em sua carteira.


***


### Autenticação
**Gerando um token de autenticação apartir de um usuário válido**

```http
POST /api/v1/auth-token
```

**Parâmetros**:


| Parâmetro | Descrição                                  | Obrigatório |
|-----------|--------------------------------------------|--------------
| email     | O email de um usuário existente            | Sim         |
| password  | A senha do usuário                         | Sim         |


**Exemplo de requisição válida**

```json
{
  "email": "user@mail.com",
  "password": "userpassword"
}
```

**Response de sucesso**

```http
status_code: 200

{
  "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJhdXRoIiwiZXhwIjoxNTY5ODQ4NjUxLCJpYXQiOjE1Njc0Mjk0NTEsImlzcyI6ImF1dGgiLCJqdGkiOiI5MWRkNjExZi1mODM5LTQyMjEtYWUxNC05MWUyM2Y4ZmQwYzciLCJuYmYiOjE1Njc0Mjk0NTAsInN1YiI6IjMiLCJ0eXAiOiJhY2Nlc3MifQ.giy-IuBFpaifUJRXox0SQKy3rtFtCehIfRpq1WBQpf1dQdnLpZYyUvNN65U-5uf8Hqky__NC6AA1F0gJndCppg"
}
```

**Em caso de credenciais incompletas ou inválidas**

```http
status_code: 400

{
  "errors": {
    "email": ["has invalid format"]
  }
}
```

**Em caso de credenciais incorretas**

```http
status_code: 401

{
  "errors": {
    "detail": "Unauthorized"
  }
}
```

Para todos os endpoints, com exceção de `POST /api/v1/users` e `POST api/v1/auth-token`, será necessário
que o header **Authorization** seja passado da seguinte maneira:


`Authorization: Bearer VALID_TOKEN`

Caso contrário, a API responderá com `status_code 401`.

**Sobre o usuário autenticado**

A API utilizará o usuário autenticado como contexto para as ações. Dessa forma, em saques e trânsferências, o usuário será identificado como o solicitador da ação.

***

### Wallet
**Leitura da quantidade de fundos na conta do usuário autenticado**

```http
GET /api/v1/wallet
```

**Response de sucesso**

```http
status_code: 200

{
  "balance": "R$1.000,00"
}
```

***

### Withdrawals
**Saque de dinheiro da carteira do usuário autenticado**

```http
GET /api/v1/withdrawals
```

**Parâmetros**


| Parâmetro | Descrição                                  | Obrigatório |
|-----------|--------------------------------------------|--------------
| amount    | A quantidade de dinheiro a ser sacada      | Sim         |


É necessário que o `amount` seja um float ou uma uma string com um valor numérico que
use virgula como separador. É importante saber que os valores são [arredondados](https://pt.wikipedia.org/wiki/Arredondamento) e que apenas
duas casas decimais são utilizadas.


**Exemplo de requisição válida**

```json
{
  "amount": "1000,00"
}
```

**Response de sucesso**

```http
status_code: 201

{
  "amount": "R$1.000,00",
  "id": 7,
  "withdrawn_at": "2019-09-07T23:28:29"
}
```

**Em casos onde o `amount` seja inválido**

```http
status_code: 400

{
  "errors": {
    "amount": ["is invalid"]
  }
}
```

**Em caso de saldo insuficiente**

```http
status_code: 400

{
  "errors": "insufficient funds"
}
```

**Nota: O `amount` deverá ser um valor positivo**

***

### Transfers
**Trasferência de dinheiro entre o usuário autenticado e um usuário de destino**

```http
GET /api/v1/transfers
```

**Parâmetros**


| Parâmetro              | Descrição                                   | Obrigatório |
|------------------------|---------------------------------------------|--------------
| amount                 | A quantidade de dinheiro a ser transferida  | Sim         |
| destination_user_id    | O id do usuário que receberá a trasferência | Sim         |

Um `amount` válido segue as mesmas regras descritas em [withdrawals](#Withdrawals)

**Exemplo de requisição válida**

```json
{
  "amount": "50,0",
  "destination_user_id": 3
}
```

**Response de sucesso**

```http
status_code: 201

{
  "amount": "R$50,00",
  "destination_user_id": 3,
  "id": 1
}
```

**Em caso de usuário de destino inexistente**

```http
status_code: 400

{
  "errors": {
    "destination_user_id": ["doesn't exist"]
  }
}
```

**Em caso de `amount` inválido**

```http
status_code: 400

{
  "errors": {
    "amount": ["is invalid"]
  }
}
```

**Em caso de `amount` negativo**

```http
status_code: 400

{
  "errors": {
    "amount": ["must be positive"]
  }
}
```

**Em caso de saldo insuficiente**

```http
status_code: 400

{
  "errors": "insufficient funds"
}
```

***

### Backoffice
**Relatório contendo o total transacionado**

```http
GET /api/backoffice/v1/reports
```

**Parâmetros (Filtragem por dia)**

| Parâmetro              | Descrição                                   | Omitido     |
|------------------------|---------------------------------------------|-------------|
| day                    | O dia a ser filtrado                        | Não         | 
| month                  | O mês a ser filtrado                        | Não         |
| year                   | O ano a ser filtrado                        | Não         |

**Exemplo de requisição**
```http
GET /api/backoffice/v1/reports?day=10&month=10&year=2019
```

**Parâmetros (Filtragem por mês)**

| Parâmetro              | Descrição                                   | Omitido     |
|------------------------|---------------------------------------------|--------------
| day                    | Não deve ser passado nesse caso             | Sim         |
| month                  | O mês a ser filtrado                        | Não         |
| year                   | O ano a ser filtrado                        | Não         |

**Exemplo de requisição**

```http
GET /api/backoffice/v1/reports?month=10&year=2019
```

**Parâmetros (Filtragem por Ano)**

| Parâmetro              | Descrição                                   | Omitido     |
|------------------------|---------------------------------------------|--------------
| day                    | Não deve ser passado nesse caso             | Sim         |
| month                  | Não deve ser passado nesse caso             | Sim         |
| year                   | O ano a ser filtrado                        | Não         |

**Exemplo de requisição**
```http
GET /api/backoffice/v1/reports?year=2019
```

**Response de sucesso**

```http
status_code: 200

{
  "system_credit": "R$5.000,00",
  "total": "R$6.620,00",
  "transfers": "R$1.320,00",
  "withdrawals": "R$300,00"
}

```
| Campo                  | Descrição                                   |
|------------------------|---------------------------------------------|
| system_credit          | Total de origem interna ao sistema, como por exemplo o crédito inicial |
| transfers              | Total de transações de transferência |
| withdrawals            | Total de transações de saque |
| total                  | system_credit + transfers + withdrawals |

**Erros**

O sistema é capaz de identificar o tipo de relatório desejado pela combinação de filtro passada como parâmetro.
Caso a combinação de filtros não seja reconhecida, será retornado um erro como descrito abaixo.

| Error                          | Response                                      | status_code |
|--------------------------------|-----------------------------------------------|--------------
| Data inválida                  | chave "errors" com os problemas de cada campo | 404         |
| Combinação de filtros inválida | Not found                                     | 404         |

***

