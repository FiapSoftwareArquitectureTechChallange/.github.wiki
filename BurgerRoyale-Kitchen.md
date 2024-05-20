Esta documentação tem como finalidade descrever e exemplificar a utilização da solução de gestão e processamento de preparo de pedidos.
O serviço é composto por uma API e por serviços de background para consumo de mensagens.

# Serviços de Background

## Solicitação de preparo de pedido

Serviço responsável por consumir mensagem enviado pelo serviço de Orders após a confirmação de pagamento de um pedido efetuado. A mensagem recebida indica o ID do pedido a ser preparado, os produtos e sua quantidade e, opcionalmente, a identificação do usuário que realizou o pedido. Essa requisição é salva em banco de dados e é utilizada para controle interno da cozinha até finalização do seu preparo.

```json
{
  "OrderId": "<uuid>",
  "OrderProducts": [
    {
      "ProductId": "<uuid>",
      "ProductName": "<string>",
      "Quantity": "<integer>"
    },
    {
      "ProductId": "<uuid>",
      "ProductName": "<string>",
      "Quantity": "<integer>"
    }
  ],
  "UserId": "<uuid?>"
}
```

# API

## Gestão de preparos

Existe a possibilidade listar, atualiza ou adicionar uma solicitação de pedido.

### Listar pedidos

`GET /api/order`

### Realizar solicitação de pagamento

`POST /api/order`

```json
{
  "OrderId": "<uuid>",
  "OrderProducts": [
    {
      "ProductId": "<uuid>",
      "ProductName": "<string>",
      "Quantity": "<integer>"
    },
    {
      "ProductId": "<uuid>",
      "ProductName": "<string>",
      "Quantity": "<integer>"
    }
  ],
  "UserId": "<uuid?>"
}
```

### Atualizar status

`POST /api/order/{orderId}/update?orderStatus={statusEnum}`

Atualiza o status do preparo do pedido e, caso o pedido esteja pronto, notifica via mensageria o pedido pronto.

***

> Obs.: Sugerimos que, para verificar o payload completo a ser enviado em cada endpoint, assim como outros endpoints disponíveis, seja consultada a documentação do Swagger disponibilizada na API e/ou a collection do Postman disponibilizada no repositório.