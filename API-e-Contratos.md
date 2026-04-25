# API e Contratos

## Base da API
- base path local: `http://localhost:3000/v1`
- documentacao OpenAPI: `docs/swagger.yaml`
- Swagger UI: `http://localhost:3000/docs`
- guia operacional: [Como Executar a API](Como-Executar-a-API)

## Endpoints de autenticacao
- `POST /auth/admin/login`
- `POST /auth/user/login`

## Endpoints de usuarios
- `POST /users/register`
- `GET /users/me/campaigns`
- `DELETE /users/me/campaigns/{campaignId}`

## Endpoints de campanhas
- `GET /campaigns`
- `POST /campaigns`
- `GET /campaigns/{campaignId}`
- `PUT /campaigns/{campaignId}`
- `DELETE /campaigns/{campaignId}`
- `PATCH /campaigns/{campaignId}/status`

## Endpoint de simulacao
- `POST /simulations/cashback`

## Principais entidades
- AdminUser
- UserResponse / AuthenticatedUser
- CampaignResponse
- CampaignStatus
- CashbackSimulationRequest
- CashbackSimulationResponse

## Observacoes de contrato
- autenticacao utiliza Bearer JWT
- respostas de erro usam `code`, `message` e `timestamp`
- erros de validacao usam `fieldErrors`

## Relacao com as user stories
- autenticacao admin: KAN-5
- cadastro de usuario comum: KAN-6
- campanhas: KAN-7, KAN-8, KAN-9, KAN-10
- simulacao: KAN-11, KAN-12, KAN-13
- autenticacao e escopo do usuario comum: KAN-14
