# User Stories

## Como ler esta pagina
Cada story abaixo traz objetivo, criterios de aceite, impacto tecnico, endpoints relacionados e referencia cruzada para casos de teste.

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

**Endpoints relacionados**
- `POST /v1/auth/admin/login`
- `GET /v1/campaigns`
- `POST /v1/campaigns`

**Casos de teste relacionados**
- `CT-US01-01`
- `CT-US01-02`
- `CT-US01-03`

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

**Endpoints relacionados**
- `POST /v1/users/register`
- `POST /v1/auth/user/login`

**Casos de teste relacionados**
- `CT-US02-01`
- `CT-US02-02`
- `CT-US02-03`

## KAN-7 - US03 - Visualizar lista de campanhas
**Objetivo**
Como gestor, quero visualizar uma lista de campanhas para acompanhar quais estao ativas ou pausadas.

**Criterios de aceite**
- exibir nome, percentual, valor minimo e status
- permitir identificar campanhas ativas e pausadas
- carregar campanhas cadastradas

**Endpoints relacionados**
- `GET /v1/campaigns`
- `GET /v1/campaigns/{campaignId}`

**Casos de teste relacionados**
- `CT-US03-01`
- `CT-US03-02`

## KAN-8 - US04 - Criar campanha de cashback
**Objetivo**
Como gestor, quero cadastrar uma nova campanha informando nome, percentual de cashback e valor minimo de compra para disponibilizar novas promocoes.

**Criterios de aceite**
- campos obrigatorios: nome, percentual, valor minimo
- campanha fica disponivel na listagem apos salvar
- sistema confirma criacao

**Endpoints relacionados**
- `POST /v1/campaigns`
- `GET /v1/campaigns`

**Casos de teste relacionados**
- `CT-US04-01`
- `CT-US04-02`

## KAN-9 - US05 - Validar regras no cadastro de campanha
**Objetivo**
Como gestor, quero que o sistema valide os dados da campanha para evitar regras invalidas.

**Criterios de aceite**
- nao permitir percentual menor ou igual a zero
- nao permitir valor minimo negativo
- nao permitir nome em branco
- exibir mensagens claras de validacao

**Endpoints relacionados**
- `POST /v1/campaigns`
- `PUT /v1/campaigns/{campaignId}`

**Casos de teste relacionados**
- `CT-US05-01`
- `CT-US05-02`
- `CT-US05-03`
- `CT-US05-04`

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

**Endpoints relacionados**
- `PATCH /v1/campaigns/{campaignId}/status`
- `DELETE /v1/campaigns/{campaignId}`
- `DELETE /v1/users/me/campaigns/{campaignId}`
- `GET /v1/campaigns`

**Casos de teste relacionados**
- `CT-US06-01`
- `CT-US06-02`
- `CT-US06-03`
- `CT-US06-04`
- `CT-US06-05`

## KAN-11 - US07 - Simular cashback com campanhas ativas
**Objetivo**
Como gestor, quero informar um valor de compra no simulador para calcular o cashback aplicavel com base nas campanhas ativas.

**Criterios de aceite**
- considerar apenas campanhas ativas
- calcular cashback com base na campanha elegivel
- exibir valor da compra, campanha aplicada e cashback gerado

**Endpoints relacionados**
- `POST /v1/simulations/cashback`

**Casos de teste relacionados**
- `CT-US07-01`
- `CT-US07-02`

## KAN-13 - US08 - Respeitar valor minimo no simulador
**Objetivo**
Como gestor, quero que o simulador so aplique cashback quando o valor da compra atingir o minimo da campanha para refletir corretamente a regra de negocio.

**Criterios de aceite**
- compras abaixo do minimo nao recebem cashback
- sistema informa que a compra nao atende ao valor minimo
- compras iguais ao minimo sao elegiveis

**Endpoints relacionados**
- `POST /v1/simulations/cashback`

**Casos de teste relacionados**
- `CT-US08-01`
- `CT-US08-02`

## KAN-12 - US09 - Bloquear valores invalidos no simulador
**Objetivo**
Como gestor, quero que o simulador rejeite valores invalidos para evitar calculos incorretos.

**Criterios de aceite**
- nao aceitar valores negativos
- nao aceitar campo vazio
- exibir mensagem apropriada

**Endpoints relacionados**
- `POST /v1/simulations/cashback`

**Casos de teste relacionados**
- `CT-US09-01`
- `CT-US09-02`
- `CT-US09-03`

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

**Endpoints relacionados**
- `POST /v1/auth/user/login`
- `GET /v1/users/me/campaigns`
- `DELETE /v1/users/me/campaigns/{campaignId}`
- `POST /v1/simulations/cashback`

**Casos de teste relacionados**
- `CT-US10-01`
- `CT-US10-02`
- `CT-US10-03`
- `CT-US10-04`
