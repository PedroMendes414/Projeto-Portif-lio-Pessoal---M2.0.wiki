# API e Contratos

## Base da API
- base path local: `http://localhost:3000/v1`
- documentacao OpenAPI: `docs/swagger.yaml`
- Swagger UI: `http://localhost:3000/docs`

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
