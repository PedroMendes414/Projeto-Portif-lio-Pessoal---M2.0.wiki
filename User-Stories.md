# User Stories

## KAN-5 - US01 - Login administrativo
**Objetivo**
Como gestor de campanhas, quero acessar a aplicacao com login administrativo para que apenas usuarios autorizados possam gerenciar campanhas.

**Criterios de aceite**
- usuario autenticado acessa as telas administrativas
- usuario invalido recebe mensagem de erro
- sessao protegida impede acesso sem login

**Impacto tecnico**
- emissao de JWT para perfil ADMIN/MANAGER
- middleware de protecao para rotas administrativas

## KAN-6 - US02 - Cadastro de usuario comum
**Objetivo**
Como administrador, quero cadastrar usuarios comuns no sistema para permitir acesso controlado a aplicacao conforme o perfil definido.

**Criterios de aceite**
- cadastrar nome, email, senha e perfil
- nao permitir email ja existente
- confirmar cadastro com mensagem de sucesso
- usuario comum acessa apenas funcionalidades permitidas

**Impacto tecnico**
- validacao de email unico
- resposta sanitizada sem expor senha

## KAN-7 - US03 - Visualizar lista de campanhas
**Objetivo**
Como gestor, quero visualizar uma lista de campanhas para acompanhar quais estao ativas ou pausadas.

**Criterios de aceite**
- exibir nome, percentual, valor minimo e status
- permitir identificar campanhas ativas e pausadas
- carregar campanhas cadastradas

## KAN-8 - US04 - Criar campanha de cashback
**Objetivo**
Como gestor, quero cadastrar uma nova campanha informando nome, percentual de cashback e valor minimo de compra para disponibilizar novas promocoes.

**Criterios de aceite**
- campos obrigatorios: nome, percentual, valor minimo
- campanha fica disponivel na listagem apos salvar
- sistema confirma criacao

## KAN-9 - US05 - Validar regras no cadastro de campanha
**Objetivo**
Como gestor, quero que o sistema valide os dados da campanha para evitar regras invalidas.

**Criterios de aceite**
- nao permitir percentual menor ou igual a zero
- nao permitir valor minimo negativo
- nao permitir nome em branco
- exibir mensagens claras de validacao

## KAN-10 - US06 - Pausar, reativar e excluir campanha
**Objetivo**
Como gestor, quero alterar o status de uma campanha entre ativa e pausada e tambem excluir campanhas quando necessario para controlar sua vigencia operacional e manter a base organizada.

**Criterios de aceite**
- pausar campanha ativa
- reativar campanha pausada
- refletir mudanca na listagem e no simulador
- admin exclui qualquer campanha
- usuario comum exclui apenas campanhas do proprio contexto
- usuario comum nao exclui campanhas de terceiros
- campanha excluida nao aparece na listagem nem no simulador
- sistema solicita confirmacao antes de excluir

## KAN-11 - US07 - Simular cashback com campanhas ativas
**Objetivo**
Como gestor, quero informar um valor de compra no simulador para calcular o cashback aplicavel com base nas campanhas ativas.

**Criterios de aceite**
- considerar apenas campanhas ativas
- calcular cashback com base na campanha elegivel
- exibir valor da compra, campanha aplicada e cashback gerado

## KAN-13 - US08 - Respeitar valor minimo no simulador
**Objetivo**
Como gestor, quero que o simulador so aplique cashback quando o valor da compra atingir o minimo da campanha para refletir corretamente a regra de negocio.

**Criterios de aceite**
- compras abaixo do minimo nao recebem cashback
- sistema informa que a compra nao atende ao valor minimo
- compras iguais ao minimo sao elegiveis

## KAN-12 - US09 - Bloquear valores invalidos no simulador
**Objetivo**
Como gestor, quero que o simulador rejeite valores invalidos para evitar calculos incorretos.

**Criterios de aceite**
- nao aceitar valores negativos
- nao aceitar campo vazio
- exibir mensagem apropriada

## KAN-14 - US10 - Login de usuario comum e visualizacao das proprias campanhas
**Objetivo**
Como usuario comum, quero acessar a aplicacao com meu login para consultar apenas as campanhas que me pertencem e usar somente as funcionalidades permitidas pelo meu perfil.

**Criterios de aceite**
- login com email e senha validos
- erro para credenciais invalidas
- sessao protegida sem autenticacao
- visualizar apenas campanhas associadas ao proprio cadastro
- nao visualizar campanhas de outros usuarios
- nao acessar funcoes administrativas
- simulador considera apenas campanhas visiveis e elegiveis
