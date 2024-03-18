Esta documentação tem como finalidade descrever os principais endpoints e sua utilização na solução da gestão e autenticação de usuários.
Além de usuários anônimos, existem 3 tipos de perfis:
* 0 - Administrador
* 1 - Cliente
* 2 - Funcionário

## Gestão de usuários

Estes endpoints são de uso exclusivo de administradores autenticados.

### Cadastro de usuário

O cadastro do cliente é realizado pelo endpoint de cadastro de usuário, informando o CPF, nome, email, senha e tipo do usuário. Esse endpoint é responsável pelo cadastro de qualquer tipo de usuário, não exclusivamente de clientes.

`POST /api/User`

```json
{
  "cpf": "<string>",
  "name": "<string>",
  "email": "<string>",
  "password": "<string>",
  "userRole": 0
}
```

### Atualização de usuário

A atualização exige os mesmos campos que o cadastro, com exceção do CPF que não pode ser alterado.

`PUT /api/User/{userId}`

```json
{
  "name": "<string>",
  "email": "<string>",
  "password": "<string>",
  "userRole": 0
}
```

### Listar usuários

`GET /api/User?userType=0`

Os usuários podem ser filtrados pelo tipo (admin, cliente ou funcionário). Se nenhum tipo for informado, todos clientes são retornados.

### Ver detalhes/Excluir usuário

`GET /api/User/{userId}`
`DELETE /api/User/{userId}`