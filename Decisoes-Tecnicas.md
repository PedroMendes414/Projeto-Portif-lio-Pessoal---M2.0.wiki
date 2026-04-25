# Decisoes Tecnicas

## Stack atual
- Node.js
- Express
- JWT para autenticacao
- Swagger UI para documentacao
- armazenamento em memoria para dados seed

## Estrutura da aplicacao
- `src/routes` para rotas HTTP
- `src/services` para regras de negocio
- `src/middlewares` para autenticacao e erros
- `src/utils` para validacoes e respostas
- `docs/swagger.yaml` como contrato principal

## Decisoes relevantes
- perfis separados por token e middleware
- API-first guiada por contrato OpenAPI
- dados em memoria para simplificar o escopo academico
- validacoes centralizadas para manter consistencia de regras

## Limitacoes conhecidas
- sem persistencia definitiva
- sem trilha de auditoria completa
- sem observabilidade estruturada
- sem suite automatizada de testes integrada na wiki

## Melhorias futuras
- adicionar banco de dados
- adicionar testes automatizados
- registrar historico de transicoes de campanha
- expandir segmentacao de audiencia
