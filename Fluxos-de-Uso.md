# Fluxos de Uso

## Fluxo do gestor
1. autenticar via login administrativo
2. consultar lista de campanhas
3. criar ou editar campanha
4. alterar status conforme necessidade operacional
5. excluir campanha globalmente quando necessario
6. usar simulador para validar comportamento da regra

## Fluxo do usuario comum
1. realizar login com email e senha
2. visualizar apenas campanhas elegiveis ao proprio cadastro
3. ocultar campanha da propria lista quando desejar
4. nao acessar funcoes de gestao

## Fluxo de simulacao
1. informar cliente, seller, valor, data e meio de pagamento
2. sistema localiza campanhas ativas e elegiveis
3. sistema aplica regras de segmentacao, valor minimo e prioridade
4. resultado exibe cashback total e campanhas aplicadas

## Fluxo de exclusao
### Exclusao global
- feita por admin
- remove campanha da listagem e do simulador

### Exclusao da lista pessoal
- feita por usuario comum
- remove campanha apenas da propria visualizacao
- nao remove a campanha do marketplace
