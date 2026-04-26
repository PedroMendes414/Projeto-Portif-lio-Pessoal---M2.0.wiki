# Projeto-Portif-lio-Pessoal---M2.0

## Resumo
Este projeto implementa uma API REST para gestao de campanhas de cashback em marketplace com foco em autenticacao, controle por perfil, cadastro de campanhas, simulacao de cashback e restricao de acesso por tipo de usuario.

O escopo funcional foi estruturado a partir do epico [KAN-4 - Gestao de Campanhas de Cashback para Marketplace](https://pedrooliverio4.atlassian.net/browse/KAN-4).

## O que voce encontra nesta wiki
- [Visao Geral do Projeto](Visao-Geral-do-Projeto)
- [Backlog Funcional](Backlog-Funcional)
- [User Stories](User-Stories)
- [Regras de Negocio](Regras-de-Negocio)
- [API e Contratos](API-e-Contratos)
- [Casos de Teste](Casos-de-Teste)
- [Testes Automatizados](Testes-Automatizados)
- [Fluxos de Uso](Fluxos-de-Uso)
- [Decisoes Tecnicas](Decisoes-Tecnicas)
- [Glossario](Glossario)

## Objetivo do epico KAN-4
Como area de negocio, queremos gerenciar campanhas de cashback e permitir a simulacao das regras promocionais para garantir operacao segura e correta das campanhas no marketplace.

## Escopo do produto
- login administrativo para gestores
- login de usuario comum
- cadastro de usuario comum
- listagem de campanhas com status
- criacao de campanhas com regras de negocio
- pausa, reativacao e exclusao de campanhas com controle por perfil
- simulacao de cashback baseada em campanhas ativas
- validacoes de negocio e validacoes de entrada
- restricao para usuario comum visualizar apenas as proprias campanhas

## Mapa rapido das user stories
| Chave | Titulo | Tema |
| --- | --- | --- |
| KAN-5 | US01 - Login administrativo | Autenticacao |
| KAN-6 | US02 - Cadastro de usuario comum | Usuarios |
| KAN-7 | US03 - Visualizar lista de campanhas | Campanhas |
| KAN-8 | US04 - Criar campanha de cashback | Campanhas |
| KAN-9 | US05 - Validar regras no cadastro de campanha | Validacoes |
| KAN-10 | US06 - Pausar, reativar e excluir campanha | Campanhas |
| KAN-11 | US07 - Simular cashback com campanhas ativas | Simulacao |
| KAN-13 | US08 - Respeitar valor minimo no simulador | Simulacao |
| KAN-12 | US09 - Bloquear valores invalidos no simulador | Simulacao |
| KAN-14 | US10 - Login de usuario comum e visualizacao das proprias campanhas | Autenticacao / Restricao |

## Links uteis
- Repositorio: [Projeto-Portif-lio-Pessoal---M2.0](https://github.com/PedroMendes414/Projeto-Portif-lio-Pessoal---M2.0)
- Wiki: [Home](https://github.com/PedroMendes414/Projeto-Portif-lio-Pessoal---M2.0/wiki)
- Epic Jira: [KAN-4](https://pedrooliverio4.atlassian.net/browse/KAN-4)
