# Casos de Teste

## Estrategia
Os casos abaixo fazem a rastreabilidade entre user story, regra de negocio e endpoint da API.

## Matriz resumida
| Caso | Story | Cenario | Endpoint |
| --- | --- | --- | --- |
| CT-US01-01 | KAN-5 | login admin com sucesso | `POST /v1/auth/admin/login` |
| CT-US01-02 | KAN-5 | login admin invalido | `POST /v1/auth/admin/login` |
| CT-US01-03 | KAN-5 | acesso admin sem token | rotas `/v1/campaigns` |
| CT-US02-01 | KAN-6 | cadastro de usuario com sucesso | `POST /v1/users/register` |
| CT-US02-02 | KAN-6 | impedir email duplicado | `POST /v1/users/register` |
| CT-US03-01 | KAN-7 | listar campanhas cadastradas | `GET /v1/campaigns` |
| CT-US03-02 | KAN-7 | visualizar status corretamente | `GET /v1/campaigns` |
| CT-US04-01 | KAN-8 | criar campanha valida | `POST /v1/campaigns` |
| CT-US05-01 | KAN-9 | bloquear percentual zero | `POST /v1/campaigns` |
| CT-US05-02 | KAN-9 | bloquear valor minimo negativo | `POST /v1/campaigns` |
| CT-US05-03 | KAN-9 | bloquear nome em branco | `POST /v1/campaigns` |
| CT-US06-01 | KAN-10 | pausar campanha ativa | `PATCH /v1/campaigns/{id}/status` |
| CT-US06-02 | KAN-10 | reativar campanha pausada | `PATCH /v1/campaigns/{id}/status` |
| CT-US06-03 | KAN-10 | excluir campanha por admin | `DELETE /v1/campaigns/{id}` |
| CT-US06-04 | KAN-10 | ocultar campanha da lista do usuario | `DELETE /v1/users/me/campaigns/{id}` |
| CT-US07-01 | KAN-11 | simular cashback com campanha ativa | `POST /v1/simulations/cashback` |
| CT-US08-01 | KAN-13 | compra abaixo do minimo nao elegivel | `POST /v1/simulations/cashback` |
| CT-US08-02 | KAN-13 | compra igual ao minimo elegivel | `POST /v1/simulations/cashback` |
| CT-US09-01 | KAN-12 | rejeitar valor negativo | `POST /v1/simulations/cashback` |
| CT-US09-02 | KAN-12 | rejeitar campo vazio | `POST /v1/simulations/cashback` |
| CT-US10-01 | KAN-14 | login usuario comum com sucesso | `POST /v1/auth/user/login` |
| CT-US10-02 | KAN-14 | usuario ve apenas campanhas proprias | `GET /v1/users/me/campaigns` |
| CT-US10-03 | KAN-14 | usuario nao acessa funcoes admin | rotas `/v1/campaigns` |

## Casos negativos prioritarios
- token ausente ou invalido
- cadastro com email existente
- campanha com datas invalidas
- simulacao sem customerId valido
- exclusao por perfil nao autorizado
- acesso de usuario comum a endpoints administrativos
