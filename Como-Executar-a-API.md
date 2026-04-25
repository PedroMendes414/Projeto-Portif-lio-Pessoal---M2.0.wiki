# Como Executar a API

## Requisitos
- Node.js instalado
- dependencias instaladas com `npm install`

## Executando localmente
```bash
npm install
npm start
```

A API sobe por padrao em `http://localhost:3000`.

## Endpoints auxiliares
- healthcheck: `GET http://localhost:3000/health`
- Swagger UI: `http://localhost:3000/docs`
- OpenAPI YAML: `docs/swagger.yaml`

## Credenciais seed
### Admin
```json
{
  "email": "gestor@marketplace.com",
  "password": "<SECRET>"
}
```

### Usuario comum
```json
{
  "id": "11111111-1111-4111-8111-111111111111",
  "email": "cliente@marketplace.com",
  "password": "cliente123",
  "sellerId": "seller-123"
}
```

## Exemplos de uso
### Login administrativo
```bash
curl -X POST http://localhost:3000/v1/auth/admin/login \
  -H "Content-Type: application/json" \
  -d '{"email":"gestor@marketplace.com","password":"<SECRET>"}'
```

### Cadastro de usuario comum
```bash
curl -X POST http://localhost:3000/v1/users/register \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Cliente Novo","email":"novo@marketplace.com","document":"98765432100","password":"cliente123","state":"SP"}'
```

### Criacao de campanha
```bash
curl -X POST http://localhost:3000/v1/campaigns \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Cashback PIX","description":"Campanha promocional para pagamentos via PIX.","sellerId":"seller-123","validity":{"startAt":"2026-04-25T00:00:00.000Z","endAt":"2026-05-25T00:00:00.000Z"},"cashbackRule":{"type":"PERCENTAGE","value":10,"currency":"BRL","minPurchaseAmount":50,"allowedPaymentMethods":["PIX"]},"audience":{"segment":"ALL","states":["SP"]},"stackable":false,"priority":10}'
```

### Simulacao de cashback
```bash
curl -X POST http://localhost:3000/v1/simulations/cashback \
  -H "Content-Type: application/json" \
  -d '{"customerId":"11111111-1111-4111-8111-111111111111","sellerId":"seller-123","purchaseAmount":250,"purchaseDate":"2026-04-25T12:00:00.000Z","paymentMethod":"PIX","isFirstPurchase":false,"state":"SP"}'
```

## Dicas de validacao rapida
- confira `GET /health` antes de testar os endpoints
- use o Swagger UI para validar payloads manualmente
- em rotas protegidas, sempre envie o token Bearer obtido no login
