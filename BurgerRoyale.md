Esta documentação tem como finalidade descrever os principais endpoints e sua utilização na solução da gestão de produtos e pedidos.
Importante mencionar que além de usuários não autenticados/anônimos, existem 3 perfis que serão mencionados abaixo: cliente, funcionário e administrador.
O serviço é composto por uma API e por serviços de background para consumo de mensagens.

# API

## Gestão de produtos

Existe a possibilidade listar, ver detalhes, cadastrar, editar ou excluir os produtos da aplicação. Estes endpoints são de uso de usuários autenticados que sejam funcionários ou administradores, com exceção da listage de produtos que permite consulta anônima.

### Listar produtos

`GET /api/Product?productCategory=1`

Os produtos podem ser filtrados por categoria (lanche, acompanhamento, sobremesa ou bebida). Se nenhuma categoria for informada, todos produtos são retornados.

### Cadastrar/editar produto

`POST /api/Product`

`PUT /api/Product/{productId}`

```json
{
  "name": "<string>",
  "category": 3,
  "description": "<string>",
  "price": "<double>",
  "images": [
    {
      "title": "<string>",
      "url": "<string>"
    },
    {
      "title": "<string>",
      "url": "<string>"
    }
  ]
}
```

### Ver detalhes/excluir produto

`GET /api/Product/{productId}`

`DELETE /api/Product/{productId}`

## Gestão de pedidos

Existe a possibilidade listar, criar, atualizar status ou remover pedidos.

### Criar pedido

Para a criação de um pedido é opcional o usuário estar autenticado. Caso o usuário esteja autenticado, automáticamente é obtido o identificador do mesmo e vínculado ao pedido, possibilitando a consulta no histórico de seus pedidos. Caso contrário o pedido é realizado de maneira anônima. A realização de um pedido por usuário autenticado não exige que seja exclusivamente de cliente porque entende-se que qualquer pessoa poderia realizar um pedido, inclusive funcionários e administradores.

A realização do pedido exige que sejam informados os produtos e a quantidade de cada produto desejado.
Após realizado o pedido, uma mensagem com solicitação de pagamento do pedido, contendo o ID do Pedido, valor e ID do usuário, é enviado para fila de processamento de pagamento.

`POST /api/Order`

```json
{
  "orderProducts": [
    {
      "productId": "<uuid>",
      "quantity": "<integer>"
    },
    {
      "productId": "<uuid>",
      "quantity": "<integer>"
    }
  ]
}
```

### Atualizar status do pedido

Endpoint exlusivo para funcionários e administradores.

`PUT /api/Order/{orderId}?orderStatus=1`

### Detalhes do pedido

Endpoint exlusivo para usuários autenticados. Caso seja um cliente, ele terá acesso apenas se o pedido estiver vinculado ao seu usuário.

`GET /api/Order/{orderId}`

### Excluir pedido

Endpoint exlusivo para funcionários e administradores.

`DELETE /api/Order/{orderId}`

### Listar pedidos

Endpoint exlusivo para usuários autenticados. Caso seja um cliente, serão listados apenas os pedidos vinculados ao seu usuário.

`GET /api/Order?orderStatus=2`

Os pedidos podem ser filtrados por status (recebido, em preparação, pronto ou finalizado). Se nenhum status for informado, todos os pedidos são retornados.

***

> Obs.: Sugerimos que, para verificar o payload completo a ser enviado em cada endpoint, assim como outros endpoints disponíveis, seja consultada a documentação do Swagger disponibilizada na API e/ou a collection do Postman disponibilizada no repositório.

# Serviços de Background

## Pagamento realizado

Serviço responsável por consumir mensagem de resposta do serviço de processamento de pagamentos. A mensagem recebida indica o ID do pedido a ser atualizado e se o processamento foi processado com sucesso ou não. Se o pagamento tiver sido processado com sucesso, uma solicitação de preparo do pedido é enviado via mensageria. Caso contrário, apenas o status do pedido é alterado para pagamento reprovado.

```json
{
  "OrderId": "<guid>",
  "ProcessedSuccessfully": "<boolean>"
}
```

## Pedido pronto

Serviço responsável por consumir mensagem de resposta do serviço de processamento de preparo de pedidos. A mensagem recebida indica o ID do pedido a ser atualizado para o status "pronto".

```json
{
  "OrderId": "<guid>"
}
```