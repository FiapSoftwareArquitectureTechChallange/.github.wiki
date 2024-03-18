Este guia tem o objetivo de orientar em ordem as chamadas a cada endpoint, de modo que simule o fluxo de um pedido da lanchonete.

Lembrando que possuímos duas aplicações:
- BurgerRoyale: Gestão de produtos e pedidos
- BurgerRoyale Auth: Gestão de usuários e autenticação

# Fluxo cliente anônimo

## Consulta de produtos

> Aplicação: BurgerRoyale

1. [Consulta de produtos disponíveis](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#listar-produtos)
    
    a. Os produtos podem ser filtrados por tipo
    
    b. Copiar o id dos produtos desejados no pedido

## Realização do pedido

> Aplicação: BurgerRoyale

2. [Realizar pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#criar-pedido)

    a. Passar os ids dos produtos desejados no pedido, junto da quantidade

    b. Na realização do pedido, será retornado o id do pedido.

    c. O status do pedido estará como "Recebido"

# Fluxo cliente autenticado

## Autenticação

> Aplicação: BurgerRoyale Auth

1. (Opcional) [Realizar cadastro](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale-Auth#cadastro-de-cliente)

2. [Realizar autenticação](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale-Auth#autentica%C3%A7%C3%A3o-de-usu%C3%A1rio)

    a. Utilizar dados informados no cadastro

    b. Copiar o token retornado e passar como Authorization no header de todas as requisições seguintes

## Consulta de produtos

> Aplicação: BurgerRoyale

3. [Consulta de produtos disponíveis](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#listar-produtos)
    
    a. Os produtos podem ser filtrados por tipo
    
    b. Copiar o id dos produtos desejados no pedido

## Realização do pedido

> Aplicação: BurgerRoyale

4. [Realizar pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#criar-pedido)

    a. Passar os ids dos produtos desejados no pedido, junto da quantidade

    b. Na realização do pedido, será retornado o id do pedido.

    c. O status do pedido estará como "Recebido"

5. [Listar todos seus pedidos](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#listar-pedidos)

6. [Detalhes do pedido realizado](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#detalhes-do-pedido)

    a. Este endpoint pode ser utilizado para verificar o status do pedido

# Fluxo funcionário/administrador

## Autenticação

> Aplicação: BurgerRoyale Auth

1. [Realizar autenticação](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale-Auth#autentica%C3%A7%C3%A3o-de-usu%C3%A1rio)

    a. Copiar o token retornado e passar como Authorization no header de todas as requisições seguintes

## Gestão de pedidos

> Aplicação: BurgerRoyale

2. [Listagem de todos pedidos](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#listar-pedidos)

3. [Detalhes de pedido específico](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#detalhes-do-pedido)

4. [Atualização de status do pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#atualizar-status-do-pedido)

    a. Atualizar o pedido para "Pagamento aprovado", status 1
    
    b. Atualizar o pedido para "Em preparação", status 2

    c. Atualizar o pedido para "Pronto", status 3

    d. Atualizar o pedido para "Finalizado/Entregue", status 4

# Observações

Para consultar a documentação completa das APIs, verificar as seguintes documentações:

- [BurgerRoyale API](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale)

- [BurgerRoyale Auth API](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale-Auth)