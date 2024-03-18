## Descrição

Nosso projeto é composto de uma API representando o serviço de gestão da lanchonete utilizando banco de dados SQL Server.
Além de um serviço de autorização responsável pela gestão e autenticação de usuários, também utilizando banco de dados SQL Server.

No serviço de autorização é possível o usuário realizar autenticação ou um cliente realizar seu próprio cadastro. Além dos administradores da aplicação realizarem a gestão geral dos usuários.

Já a API de gestão de pedidos e produtos possibilita a realização de pedidos pelos clientes, estando eles autenticados ou não. Estando autenticado é possível o cliente acessar seu histórico de pedidos realizado.
Além disso, a API possibilita a gestão de produtos e acompanhamento de pedidos pelos funcionários e administradores do sistema.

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

## Arquitetura na AWS

A figura abaixo demonstra a organização da arquitetura de nossa solução na AWS.
* Uma Lambda Function destinado ao serviço de gestão de usuários e autenticação
* Um EKS destinado ao serviço de API de gestão de produtos e pedidos da aplicação
* Uma instância de SQL Server RDS utilizada tanto pela Lambda Function, como pelo EKS
* Uma única VPC para comunicação dos recursos, estando ela alocada em uma única região
* Um ECR para cada aplicação, responsável por armazenar as imagens Docker das aplicações
* Um API Gateway servindo de trigger para a Lambda Function e uma para as rotas do EKS, servindo de porta de entrada para as aplicações clientes

![Arquitetura AWS](https://github.com/FiapSoftwareArquitectureTechChallange/.github/assets/15067098/eabc0acc-95df-4b4a-b1a2-c190ad2a697a)
