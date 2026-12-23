# Liberdade API

API para acompanhar uma carteira de investimentos, registrar aportes e compras e estimar o tempo até uma meta de renda mensal. O projeto também inclui rotinas de atualização de dados de mercado e envio de notificações via ntfy.sh.

## Exemplo de projeção

Abra no Swagger a operação `GET /api/carteira/previsao`. Após autenticar com um usuário do ambiente local, informe um aporte mensal hipotético de R$ 1.500 e uma meta de renda de R$ 450 por mês:

```http
GET /api/carteira/previsao?AporteMensal=1500&MetaRendaMensal=450
Authorization: Bearer <token-local>
```

A simulação parte das posições registradas na carteira e usa a taxa mensal esperada do ativo de referência. Quando a taxa de referência está ausente ou é inválida, o código usa 0,85% ao mês. Esse valor é uma premissa da simulação. O retorno inclui patrimônio atual, patrimônio necessário, renda mensal estimada e prazo projetado para atingir a meta. A data calculada depende do patrimônio cadastrado e da taxa usada.

## Como executar localmente

Com Git e o SDK .NET 9 instalados:

```bash
git clone https://github.com/caio-arthur/liberdade-api.git
cd liberdade-api
dotnet dev-certs https --trust
dotnet run --project src/API
```

Abra [https://localhost:8080/swagger](https://localhost:8080/swagger), ou use o endereço indicado no terminal. Para testar as rotas protegidas no Swagger, obtenha um token em `POST /api/auth/login` com um usuário configurado no ambiente local.

## Outras operações

| Operação | Finalidade |
| --- | --- |
| `GET /api/carteira/posicao` | Acompanhar a posição da carteira |
| `GET /api/carteira/historico/patrimonio` | Consultar o histórico patrimonial |
| `GET /api/ativos` | Consultar os ativos cadastrados |
| `POST /api/transacoes/aporte` | Registrar um aporte |
| `POST /api/transacoes/compra` | Registrar a compra de um ativo |
| `POST /api/rotinas/atualizar-mercado` | Acionar a atualização dos dados de mercado |

## Arquitetura

A API ASP.NET Core usa .NET 9, Entity Framework Core com SQLite, CQRS com MediatR e Gridify. A solução separa [Domain](src/Domain), [Application](src/Application), [Infrastructure](src/Infrastructure) e [API](src/API). Os [workers](src/API/Workers) executam rotinas em segundo plano. O [cálculo da projeção](src/Application/Handlers/Previsoes/Queries/GetPrevisaoQuery.cs) fica na camada de aplicação.

Para gerar uma migração com a ferramenta `dotnet-ef` 9:

```bash
dotnet ef migrations add NomeDaMigracao --project src/Infrastructure --startup-project src/API --output-dir Migrations
```
