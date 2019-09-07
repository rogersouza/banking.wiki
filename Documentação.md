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
status_code: 200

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

**Nota: A criação de usuário deposita automaticamente R$1000,00 em sua carteira**

