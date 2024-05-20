Esta documentação tem como finalidade descrever os principais endpoints e sua utilização na solução da gestão e autenticação de usuários.
Além de usuários anônimos, existem 3 tipos de perfis:
* 0 - Administrador
* 1 - Cliente
* 2 - Funcionário

## Contas de usuário

### Autenticação de usuário

Um usuário com uma conta no sistema pode se autenticar utilizando o CPF ou o email, além da sua senha. Para utilizar o CPF, deve-se manter o campo email vazio. Caso deseje utilizar o email como método de autenticação, deve-se manter o campo CPF vazio.

`POST /api/Account/Login`

```json
{
  "cpf": "<string>",
  "email": "<string>",
  "password": "<string>"
}
```

Como retorno o usuário recebe algumas informações do seu perfil, além de um token JWT que deve ser passado como Bearer Token no header das requisições de rotas autorizadas.

![Bearer token](https://github.com/FiapSoftwareArquitectureTechChallange/.github/assets/15067098/128ba8eb-73bd-493f-bbc5-555626d6a20b)

> Obs.: Apenas com a finalidade de facilitar o processo de testes, três usuários padrão são inserido automaticamante pelo sistema com os acessos listados abaixo. Lembrando que quando determinada funcionalidade é oferecida, por segurança, sugere-se que ao menos a senha do usuário seja alterada.

> Administrador
> - Email: admin@burgerroyale.com
> - Senha: admin

> Cliente
> - Email: customer@burgerroyale.com
> - Senha: customer

> Funcionário
> - Email: employee@burgerroyale.com
> - Senha: employee

### Cadastro de cliente

Um usuário anônimo pode realizar a criação de uma conta de cliente. Para isso ele deve informar o CPF, nome, email, senha e confirmação de senha. Seu perfil é automaticamente criado como cliente.

`POST /api/Account/Register`

```json
{
  "cpf": "<string>",
  "name": "<string>",
  "email": "<string>",
  "password": "<string>",
  "passwordConfirmation": "<string>"
}
```

### Atualização de conta

Qualquer usuário autenticado pode realizar atualização do nome, email e senha da sua conta. Para isso deve passar as seguintes informações: nome, email, senha atual, nova senha e confirmação de nova senha.

`PUT /api/Account/Update/{userId}`

```json
{
  "name": "<string>",
  "email": "<string>",
  "currentPassword": "<string>",
  "newPassword": "<string>",
  "newPasswordConfirmation": "<string>"
}
```

## Gestão de usuários

Estes endpoints são de uso exclusivo de administradores autenticados.

### Criação de usuário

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


***

> Obs.: Sugerimos que, para verificar o payload completo a ser enviado em cada endpoint, assim como outros endpoints disponíveis, seja consultada a documentação do Swagger disponibilizada na API e/ou a collection do Postman disponibilizada no repositório.