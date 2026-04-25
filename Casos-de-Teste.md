# Casos de Teste

## Estrategia
A estrategia de testes do projeto combina validacao funcional da API com cobertura de regras de negocio e controle de acesso.

### Objetivos
- garantir aderencia ao epico KAN-4 e as stories derivadas
- validar comportamento por perfil de usuario
- confirmar regras de elegibilidade e simulacao de cashback
- impedir regressao em validacoes e autorizacao

### Niveis recomendados
- testes unitarios para validadores, regras de simulacao e transicoes de status
- testes de integracao para rotas Express e middlewares
- testes de contrato comparando respostas com `docs/swagger.yaml`
- testes manuais exploratorios para cenarios de fluxo e mensagens de erro

### Prioridade de execucao
1. autenticacao e autorizacao
2. cadastro e validacoes de usuario
3. gestao de campanhas
4. simulacao de cashback
5. cenarios negativos e bordas

### Massa de dados minima sugerida
- 1 admin valido
- 1 usuario comum valido
- 1 campanha ativa
- 1 campanha pausada
- 1 campanha com valor minimo configurado
- 1 usuario sem elegibilidade para determinada campanha

## Matriz formal de testes
| Caso | Story | Prioridade | Pre-condicao | Passos resumidos | Resultado esperado | Endpoint |
| --- | --- | --- | --- | --- | --- | --- |
| CT-US01-01 | KAN-5 | Alta | admin seed existente | enviar credenciais validas | token Bearer e perfil ADMIN retornados | `POST /v1/auth/admin/login` |
| CT-US01-02 | KAN-5 | Alta | nenhuma | enviar senha invalida | retorno 401 com erro de credenciais | `POST /v1/auth/admin/login` |
| CT-US01-03 | KAN-5 | Alta | nenhuma | acessar rota admin sem token | retorno 401 ou 403 | rotas `/v1/campaigns` |
| CT-US02-01 | KAN-6 | Alta | email inedito | cadastrar usuario valido | retorno 201 com usuario criado | `POST /v1/users/register` |
| CT-US02-02 | KAN-6 | Alta | email ja cadastrado | repetir cadastro | retorno 409 | `POST /v1/users/register` |
| CT-US02-03 | KAN-6 | Media | usuario comum criado | autenticar e tentar rota admin | acesso negado | rotas `/v1/campaigns` |
| CT-US03-01 | KAN-7 | Alta | admin autenticado | consultar listagem | campanhas retornadas paginadas | `GET /v1/campaigns` |
| CT-US03-02 | KAN-7 | Media | campanhas com status distintos | consultar listagem | status refletido corretamente | `GET /v1/campaigns` |
| CT-US04-01 | KAN-8 | Alta | admin autenticado | criar campanha valida | retorno 201 e campanha aparece na listagem | `POST /v1/campaigns` |
| CT-US04-02 | KAN-8 | Media | admin autenticado | criar campanha com campos minimos | criacao bem-sucedida | `POST /v1/campaigns` |
| CT-US05-01 | KAN-9 | Alta | admin autenticado | informar cashback zero | retorno 422 | `POST /v1/campaigns` |
| CT-US05-02 | KAN-9 | Alta | admin autenticado | informar valor minimo negativo | retorno 422 | `POST /v1/campaigns` |
| CT-US05-03 | KAN-9 | Alta | admin autenticado | informar nome em branco | retorno 422 | `POST /v1/campaigns` |
| CT-US05-04 | KAN-9 | Media | admin autenticado | informar datas invalidas | retorno 422 | `POST /v1/campaigns` |
| CT-US06-01 | KAN-10 | Alta | campanha ativa existente | pausar campanha | status muda para PAUSED | `PATCH /v1/campaigns/{id}/status` |
| CT-US06-02 | KAN-10 | Alta | campanha pausada existente | reativar campanha | status muda para ACTIVE | `PATCH /v1/campaigns/{id}/status` |
| CT-US06-03 | KAN-10 | Alta | admin autenticado | excluir campanha | retorno 204 e campanha some da listagem | `DELETE /v1/campaigns/{id}` |
| CT-US06-04 | KAN-10 | Alta | usuario autenticado com campanha visivel | ocultar campanha | retorno 204 e campanha some apenas da lista pessoal | `DELETE /v1/users/me/campaigns/{id}` |
| CT-US06-05 | KAN-10 | Alta | usuario autenticado sem permissao | tentar excluir campanha de terceiro | retorno 403 | `DELETE /v1/users/me/campaigns/{id}` |
| CT-US07-01 | KAN-11 | Alta | campanha ativa elegivel | simular compra valida | cashback calculado corretamente | `POST /v1/simulations/cashback` |
| CT-US07-02 | KAN-11 | Media | duas campanhas elegiveis | simular compra | prioridade e empilhamento respeitados | `POST /v1/simulations/cashback` |
| CT-US08-01 | KAN-13 | Alta | campanha com minimo configurado | compra abaixo do minimo | sem cashback, retorno de inelegibilidade | `POST /v1/simulations/cashback` |
| CT-US08-02 | KAN-13 | Alta | campanha com minimo configurado | compra igual ao minimo | campanha elegivel | `POST /v1/simulations/cashback` |
| CT-US09-01 | KAN-12 | Alta | nenhuma | enviar valor negativo | retorno 422 | `POST /v1/simulations/cashback` |
| CT-US09-02 | KAN-12 | Alta | nenhuma | enviar campo vazio | retorno 422 | `POST /v1/simulations/cashback` |
| CT-US09-03 | KAN-12 | Media | nenhuma | enviar purchaseDate invalida | retorno 422 | `POST /v1/simulations/cashback` |
| CT-US10-01 | KAN-14 | Alta | usuario comum existente | login com credenciais validas | token CUSTOMER retornado | `POST /v1/auth/user/login` |
| CT-US10-02 | KAN-14 | Alta | usuario autenticado | listar campanhas pessoais | apenas campanhas do proprio contexto | `GET /v1/users/me/campaigns` |
| CT-US10-03 | KAN-14 | Alta | usuario autenticado | acessar rota admin | retorno 403 | rotas `/v1/campaigns` |
| CT-US10-04 | KAN-14 | Media | usuario autenticado com campanhas ocultas e visiveis | simular com contexto proprio | apenas campanhas elegiveis/visiveis consideradas | `POST /v1/simulations/cashback` |

## Casos negativos prioritarios
- token ausente ou invalido
- cadastro com email existente
- campanha com datas invalidas
- simulacao sem customerId valido
- exclusao por perfil nao autorizado
- acesso de usuario comum a endpoints administrativos

## Rastreabilidade recomendada
- cada alteracao em autenticacao deve reexecutar CT-US01 e CT-US10
- cada alteracao em campanhas deve reexecutar CT-US03 a CT-US06
- cada alteracao em simulacao deve reexecutar CT-US07 a CT-US09
