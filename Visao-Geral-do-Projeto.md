# Visao Geral do Projeto

## Contexto
O sistema foi concebido para permitir o gerenciamento de campanhas promocionais de cashback em um marketplace. A plataforma precisa atender dois perfis principais: gestores administrativos e usuarios comuns.

## Problema que o projeto resolve
- centralizar a criacao e o controle de campanhas de cashback
- impedir operacoes fora do perfil permitido
- permitir simulacao das regras promocionais antes da aplicacao real
- garantir validacoes de negocio antes de aceitar campanhas ou simulacoes

## Perfis de usuario
### Gestor administrativo
Pode autenticar, listar campanhas, criar, atualizar, alterar status e excluir campanhas globalmente.

### Usuario comum
Pode autenticar, visualizar apenas campanhas elegiveis para seu proprio cadastro e remover campanhas apenas da propria lista.

## Capacidades funcionais principais
- autenticacao de admin
- autenticacao de usuario comum
- cadastro de usuario comum
- listagem administrativa de campanhas
- listagem de campanhas visiveis ao usuario autenticado
- criacao e atualizacao de campanha
- transicao de status de campanha
- exclusao global por admin
- exclusao da lista pessoal por usuario comum
- simulacao de cashback

## Fora de escopo atual
- persistencia em banco relacional
- painel web definitivo em producao
- workflow de aprovacao de campanhas
- auditoria historica completa
- integracao com pagamento real

## Fontes de referencia
- epico KAN-4
- user stories KAN-5 a KAN-14
- contrato OpenAPI em `docs/swagger.yaml`
