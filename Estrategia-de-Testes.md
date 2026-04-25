# Estrategia de Testes

## Objetivo
Definir como validar a API de campanhas de cashback de forma progressiva, rastreavel e alinhada ao epico KAN-4.

## Principios
- testar comportamento observavel antes da implementacao interna
- priorizar cenarios criticos de autenticacao, autorizacao e simulacao
- manter rastreabilidade entre user stories, endpoints e casos de teste
- cobrir cenarios positivos, negativos e de borda

## Piramide recomendada
### Testes unitarios
Cobrem validadores, funcoes de elegibilidade, calculo de cashback, transicoes de status e regras de visibilidade.

### Testes de integracao
Cobrem rotas Express, middlewares, respostas HTTP e interacao entre service, route e validacao.

### Testes de contrato
Comparam requests e responses da API com o contrato descrito em `docs/swagger.yaml`.

### Testes exploratorios manuais
Verificam mensagens, ergonomia do Swagger, clareza dos erros e fluxos completos.

## Escopo prioritario por modulo
### Autenticacao e autorizacao
- login admin
- login usuario comum
- tokens invalidos
- bloqueio por perfil

### Usuarios
- cadastro valido
- email/documento duplicado
- sanitizacao do retorno

### Campanhas
- criacao
- listagem
- atualizacao
- mudanca de status
- exclusao global e exclusao da lista pessoal

### Simulacao
- campanhas ativas
- valor minimo
- meio de pagamento
- segmentacao
- prioridade e empilhamento

## Dados de teste recomendados
- 1 gestor valido
- 2 usuarios comuns
- 1 campanha ativa global
- 1 campanha pausada
- 1 campanha segmentada por estado
- 1 campanha com valor minimo acima da compra de teste

## Gatilhos de regressao
Sempre reexecutar os casos abaixo quando houver alteracoes:
- autenticacao: CT-US01 e CT-US10
- campanhas: CT-US03 a CT-US06
- simulacao: CT-US07 a CT-US09

## Evidencias esperadas
- payload de request usado
- response body
- status HTTP
- observacao do comportamento
- vinculacao com a story e caso de teste

## Relacao com outras paginas
- detalhes dos casos: [Casos de Teste](Casos-de-Teste)
- backlog funcional: [Backlog Funcional](Backlog-Funcional)
- rastreabilidade de historias: [User Stories](User-Stories)
