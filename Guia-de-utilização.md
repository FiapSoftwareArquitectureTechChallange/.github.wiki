Este guia tem o objetivo de orientar em ordem as chamadas a cada endpoint, de modo que simule o fluxo de um pedido da lanchonete.

Lembrando que possuímos duas aplicações:
- BurgerRoyale: Gestão de produtos e pedidos
- BurgerRoyale Auth: Gestão de usuários e autenticação

# Fluxo cliente anônimo

## Consulta de produtos

1. [Consulta de produtos disponíveis](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#listar-produtos)
    
    a. Os produtos podem ser filtrados por tipo
    
    b. Copiar o id dos produtos desejados no pedido

## Realização do pedido

2. [Realizar pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#criar-pedido)

    a. Passar os ids dos produtos desejados no pedido, junto da quantidade

    b. Na realização do pedido, será retornado o id do pedido.

    c. O status do pedido estará como "Recebido"

# Fluxo cliente autenticado

## Autenticação

1. (Opcional) [Realizar cadastro](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale-Auth#cadastro-de-cliente)

2. [Realizar autenticação](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale-Auth#autentica%C3%A7%C3%A3o-de-usu%C3%A1rio)

    a. Utilizar dados informados no cadastro

    b. Copiar o token retornado e passar como Authorization no header de todas as requisições seguintes

## Consulta de produtos

3. [Consulta de produtos disponíveis](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#listar-produtos)
    
    a. Os produtos podem ser filtrados por tipo
    
    b. Copiar o id dos produtos desejados no pedido

## Realização do pedido

4. [Realizar pedido](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#criar-pedido)

    a. Passar os ids dos produtos desejados no pedido, junto da quantidade

    b. Na realização do pedido, será retornado o id do pedido.

    c. O status do pedido estará como "Recebido"

5. [Listar todos seus pedidos](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#listar-pedidos)

6. [Detalhes do pedido realizado](https://github.com/FiapSoftwareArquitectureTechChallange/.github/wiki/API-BurgerRoyale#detalhes-do-pedido)

    a. Este endpoint pode ser utilizado para verificar o status do pedido