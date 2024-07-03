Esta documentação tem como finalidade descrever e exemplificar a utilização da solução de gestão e processamento de pagamentos de pedidos.
O serviço é composto por uma API e por serviços de background para consumo de mensagens.

# Serviços de Background

## Solicitação de pagamento de pedido

Serviço responsável por consumir mensagem enviado pelo serviço de Orders após a realização de um pedido. A mensagem recebida indica o ID do pedido a ser pago, o valor do pedido e, opcionalmente, a identificação do usuário que realizou o pedido. Essa requisição é salva em banco de dados e permanece no aguardo de uma indicação da realização do pagamento.

```json
{
  "OrderId": "<guid>",
  "Amount": "<decimal>",
  "UserId": "<guid?>"
}
```

# API

## Gestão de pagamentos

Existe a possibilidade listar, ver detalhes, solicitar ou efetuar um pagamento de pedido.

### Listar solicitações

`GET /api/payments`

### Realizar solicitação de pagamento

`POST /api/payments`

```json
{
  "orderId": "<uuid>",
  "amount": "<double>",
  "userId": "<uuid>"
}
```

### Ver detalhes

`GET /api/payments/{paymentId}`

### Efetuar pagamento

`POST /api/payments/{paymentId}/pay`

Atualiza a solicitação de pagemento e notifica, via mensageria, a efetivação com sucesso do pagamento do pedido, possibilitando a sequência no processo de preparo.

### Rejeitar pagamento

`POST /api/payments/{paymentId}/reject`

Atualiza a solicitação de pagemento e notifica, via mensageria, a rejeijão do pagamento do pedido, não seguindo com a sequência do preparo.

***

> Obs.: Sugerimos que, para verificar o payload completo a ser enviado em cada endpoint, assim como outros endpoints disponíveis, seja consultada a documentação do Swagger disponibilizada na API e/ou a collection do Postman disponibilizada no repositório.