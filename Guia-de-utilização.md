Este guia tem o objetivo de orientar em ordem as chamadas a cada endpoint, de modo que simule o fluxo de um pedido da lanchonete.

Lembrando que possuímos quatro serviços que compõe nossa aplicação:
- BurgerRoyale Orders: Gestão de produtos e pedidos
- BurgerRoyale Auth: Gestão de usuários e autenticação
- BurgerRoyale Payment: Gestão de pagamento dos pedidos
- BurgerRoyale Kitchen: Gestão do preparo dos pedidos

# Fluxo cliente anônimo

## Consulta de produtos

> Aplicação: BurgerRoyale Orders

1. [Consulta de produtos disponíveis](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders#listar-produtos)
    
    a. Os produtos podem ser filtrados por tipo
    
    b. Copiar o id dos produtos desejados no pedido

## Realização do pedido

> Aplicação: BurgerRoyale Orders

2. [Realizar pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders#criar-pedido)

    a. Passar os ids dos produtos desejados no pedido, junto da quantidade

    b. Na realização do pedido, será retornado o id do pedido.

    c. O status do pedido estará como "Pagamento pendente"

> Aplicação: BurgerRoyale Payments

3. [Realizar pagamento do pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Payment#efetuar-pagamento)

# Fluxo cliente autenticado

## Autenticação

> Aplicação: BurgerRoyale Auth

1. (Opcional) [Realizar cadastro](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Auth#cadastro-de-cliente)

2. [Realizar autenticação](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Auth#autentica%C3%A7%C3%A3o-de-usu%C3%A1rio)

    a. Utilizar dados informados no cadastro

    b. Copiar o token retornado e passar como Authorization no header de todas as requisições seguintes

## Consulta de produtos

> Aplicação: BurgerRoyale Orders

3. [Consulta de produtos disponíveis](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders#listar-produtos)
    
    a. Os produtos podem ser filtrados por tipo
    
    b. Copiar o id dos produtos desejados no pedido

## Realização do pedido

> Aplicação: BurgerRoyale Orders

4. [Realizar pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders#criar-pedido)

    a. Passar os ids dos produtos desejados no pedido, junto da quantidade

    b. Na realização do pedido, será retornado o id do pedido.

    c. O status do pedido estará como "Pagamento pendente"

> Aplicação: BurgerRoyale Payments

5. [Realizar pagamento do pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Payment#efetuar-pagamento)

> Aplicação: BurgerRoyale Orders

6. [Listar todos seus pedidos](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders#listar-pedidos)

7. [Detalhes do pedido realizado](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders#detalhes-do-pedido)

    a. Este endpoint pode ser utilizado para verificar o status do pedido

# Fluxo funcionário/administrador

## Autenticação

> Aplicação: BurgerRoyale Auth

1. [Realizar autenticação](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Auth#autentica%C3%A7%C3%A3o-de-usu%C3%A1rio)

    a. Copiar o token retornado e passar como Authorization no header de todas as requisições seguintes

## Gestão de pedidos

> Aplicação: BurgerRoyale Kitchen

2. [Listagem de todos pedidos para preparo](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Kitchen#listar-pedidos)

3. [Atualização de status do preparo do pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Kitchen#atualizar-status)

    a. Atualizar o pedido para "Em preparo", status 1
    
    b. Atualizar o pedido para "Pronto", status 2

> Aplicação: BurgerRoyale Orders

4. [Atualização de status do pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders#atualizar-status-do-pedido)
    
    a. Atualizar o pedido para "Finalizado", status 4

# Observações

Para consultar a documentação completa das APIs, verificar as seguintes documentações:

- [BurgerRoyale Auth](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Auth)

- [BurgerRoyale Orders](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Orders)

- [BurgerRoyale Payments](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Payment)

- [BurgerRoyale Kitchen](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/BurgerRoyale-Kitchen)