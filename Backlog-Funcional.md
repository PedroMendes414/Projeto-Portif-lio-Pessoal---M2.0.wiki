# Backlog Funcional

## Epic
- **KAN-4** - Gestao de Campanhas de Cashback para Marketplace

## Agrupamento funcional
### Autenticacao e controle de acesso
- KAN-5 - US01 - Login administrativo
- KAN-14 - US10 - Login de usuario comum e visualizacao das proprias campanhas

### Usuarios
- KAN-6 - US02 - Cadastro de usuario comum

### Gestao de campanhas
- KAN-7 - US03 - Visualizar lista de campanhas
- KAN-8 - US04 - Criar campanha de cashback
- KAN-9 - US05 - Validar regras no cadastro de campanha
- KAN-10 - US06 - Pausar, reativar e excluir campanha

### Simulacao e regras promocionais
- KAN-11 - US07 - Simular cashback com campanhas ativas
- KAN-13 - US08 - Respeitar valor minimo no simulador
- KAN-12 - US09 - Bloquear valores invalidos no simulador

## Backlog resumido
| Chave | Story | Objetivo principal | Dependencias |
| --- | --- | --- | --- |
| KAN-5 | US01 | Permitir login administrativo | API de autenticacao |
| KAN-6 | US02 | Cadastrar usuario comum | Validacao de usuario |
| KAN-7 | US03 | Visualizar campanhas | Autenticacao admin |
| KAN-8 | US04 | Criar campanha | US03, validacoes |
| KAN-9 | US05 | Impedir regras invalidas | US04 |
| KAN-10 | US06 | Controlar status e exclusao | US03, US04 |
| KAN-11 | US07 | Simular cashback | Campanhas ativas |
| KAN-13 | US08 | Aplicar valor minimo | US07 |
| KAN-12 | US09 | Rejeitar entradas invalidas | US07 |
| KAN-14 | US10 | Restringir experiencia do usuario comum | US01, US02 |

## Rastreabilidade com API
- autenticacao: `/v1/auth/admin/login`, `/v1/auth/user/login`
- usuarios: `/v1/users/register`, `/v1/users/me/campaigns`, `/v1/users/me/campaigns/{campaignId}`
- campanhas: `/v1/campaigns`, `/v1/campaigns/{campaignId}`, `/v1/campaigns/{campaignId}/status`
- simulacao: `/v1/simulations/cashback`
