# Regras de Negocio

## Autenticacao
- rotas administrativas exigem token Bearer
- rotas do usuario comum exigem token Bearer de perfil CUSTOMER
- credenciais invalidas devem retornar erro de autenticacao

## Usuarios
- email deve ser unico
- documento deve ser unico
- usuario comum nao pode acessar funcoes administrativas

## Campanhas
- campanha possui status controlado
- campanhas podem ser ativas, pausadas, agendadas, expiradas, canceladas ou arquivadas
- campanhas em certos estados nao devem aceitar alteracao livre
- conflitos por escopo e periodo devem ser bloqueados

## Visibilidade por perfil
- gestor ve e gerencia campanhas do contexto administrativo
- usuario comum ve apenas campanhas elegiveis ao proprio cadastro
- usuario comum pode ocultar campanha da propria lista sem excluir globalmente

## Simulacao
- considerar apenas campanhas ativas/elegiveis no contexto da simulacao
- respeitar valor minimo da compra
- respeitar forma de pagamento permitida
- considerar segmentacao, estado e cliente elegivel
- se existir campanha nao acumulativa, a prioridade determina a aplicacao

## Validacoes de entrada
- campos obrigatorios devem ser validados
- valores numericos invalidos devem ser rejeitados
- datas devem ser validas
- parametros de pagina e filtros tambem devem ser validados
