## Descrição

Nosso projeto é composto de uma API representando o serviço de gestão da lanchonete utilizando banco de dados SQL Server, um serviço de autorização responsável pela gestão e autenticação de usuários, também utilizando banco de dados SQL Server, além de dois serviços utilizando banco de dados NoSQL MongoDB para gestão de pagamentos e preparo de pedidos.

No serviço de autorização é possível o usuário realizar autenticação ou um cliente realizar seu próprio cadastro. Além dos administradores da aplicação realizarem a gestão geral dos usuários.

Já a API de gestão de pedidos e produtos possibilita a realização de pedidos pelos clientes, estando eles autenticados ou não. Estando autenticado é possível o cliente acessar seu histórico de pedidos realizado.
Além disso, a API possibilita a gestão de produtos e acompanhamento de pedidos pelos funcionários e administradores do sistema.
Após o pedido realizado, uma solicitação de pagamento é enviada ao serviço de pagamentos via mensageria e, após realizado o pagamento, o preparo é solicitado ao serviço de preparo. Toda a comunicação entre os serviços é realizado de maneira assíncrona utilizando AWS SQS para envio de mensagens.

## SAGA Pattern baseada em coreografia

Pelo fato de nossa aplicação ser dividido em distintos serviços, cada qual com uma responsabilidade dentro do ciclo de vida de um pedido da lanchonete, foi utilizado o padrão arquitetural SAGA para realizar a execução dos passos na sequência correta. Para a definição do tipo de SAGA a ser utilizada, levou-se em consideração os seguintes fatores:

1. Cada microserviço possui suas responsabilidades bem definidas e com baixa complexidade, com fluxo de entrada e saída de dados bem definido.
2. A comunicação entre os microserviços é realizado com mensageria e de maneira assíncrona, isso gera um fraco acoplamento entre os serviços, sendo necessário apenas a definição do contrato a ser enviado/recebido pelos serviços.

Tendo em vista esses pontos e pensando na organização das atividades dos time, entendeu-se a possibilidade de optarmos pela **SAGA baseada em coreografia**. Dessa forma foi possível atuar no desenvolvimento dos microserviços de maneira paralela, sem gerar grandes complexidades para o produto como um todo.

Abaixo podem ser verificados os digramas de sequência do padrão SAGA nos dois fluxos principais da aplicação: o fluxo de sucesso, desde a realização do pedido até a comunicação da finalização de sua produção, e outro com problema/falha na realização do pagamento.

### Cenário de sucesso

![SAGA_Diagrama_Sequencia_Sucesso](https://github.com/FiapSoftwareArquitectureTechChallange/.github/assets/15067098/542630b3-8361-4d7c-8175-684c321d9c36)

### Cenário de falha no pagamento

![SAGA_Diagrama_Sequencia_Falha](https://github.com/FiapSoftwareArquitectureTechChallange/.github/assets/15067098/76555525-62dd-4afb-ab05-2feaf8cf7dff)

> Obs.: As setas tracejadas entre os serviços representam a comunicação assíncrona realizada através de mensageria.

## Banco de dados

Dada a natureza do projeto, que envolve autenticação de usuário, seleção de produtos, processamento de pagamentos e rastreamento de status de pedidos, optamos por um banco de dados SQL, especificamente o SQL Server. As razões incluem:
* Dados Estruturados: A aplicação lida com dados estruturados que se encaixam bem no modelo relacional.
* Conformidade ACID: As transações financeiras envolvidas na aplicação, mesmo que utilizando uma API externa, requerem a confiabilidade e consistência fornecidas pela conformidade ACID.
* Dados Relacionais: Os relacionamentos entre usuários, pedidos, produtos e status de pagamento são adequados ao modelo relacional.
* Suporte nativo: Tanto o SQL Server quanto o .NET são desenvolvidos pela Microsoft, possuindo boa integração, incluindo o ORM Entity Framework.

_Banco de dados BurgerRoyale_

![Banco de dados BurgerRoyale](https://github.com/FiapSoftwareArquitectureTechChallange/.github/assets/15067098/3d4eb1f8-fb4f-4550-a52e-8aee72325329)

_Banco de dados da aplicação Lambda BurgerRoyale Auth_

![Banco de dados da aplicação Lambda BurgerRoyale Auth](https://github.com/FiapSoftwareArquitectureTechChallange/.github/assets/15067098/1f57d381-fa54-4927-bc97-e6e2150bb1d9)

_Banco de dados da aplicação BurgerRoyale Payment e Kitchen_

Para os serviços de pagamentos e de preparo, optou-se pela utilização do banco de dados não relacional baseado em documentos MongoDB, pela simplicidade da aplicação frente a necessidade dos serviços, que é de apenas armazenar o status atual dos pedidos e informações relevantes para cada etapa, visto que toda as informações dos pedidos já é armazenado no banco de dados SQL Server do serviço de pedido. Os bancos de dados são estruturados em bases isoladas para cada serviço, ambos rodando no mesmo cluster. Cada banco de dados é composto apenas de uma collection.

## Arquitetura na AWS

A figura abaixo demonstra a organização da arquitetura de nossa solução na AWS.
* Uma Lambda Function destinado ao serviço de gestão de usuários e autenticação (BurgerRoyale.Auth). Utiliza um RDS SQL Server para armazenamento de dados.
* Um EKS destinado ao serviço de API de gestão de produtos e pedidos da aplicação (BurgerRoyale.Orders). Utiliza um RDS SQL Server para armazenamento de dados.
* Um EKS destinado ao serviço de gestão de pagamento dos pedidos (BurgerRoyale.Payment). Utiliza um banco de dados MongoDB.
* Um EKS destinado ao serviço de gestão de pedidos na cozinha (BurgerRoyale.Kitchen). Utiliza um banco de dados MongoDB.
* Os bancos de dados SQL Server foram criados em uma mesma instância do AWS RDS SQL Server.
* Os bancos de dados NoSQL Mongo permancem em um mesmo cluster criado no serviço MongoDB Atlas.
* A comunicação entre os serviços de pedidos, pagamento e de cozinha é realizada de maneira assíncrona utilizando o serviço AWS SQS para envio de mensagens em filas.

![Arquitetura AWS](https://github.com/FiapSoftwareArquitectureTechChallange/.github/assets/15067098/39c748ca-8a82-43af-af4d-b8ea629c7803)


