# Testes Automatizados

![Continuous Integration](https://github.com/PedroMendes414/Projeto-Portif-lio-Pessoal---M2.0/actions/workflows/ci.yml/badge.svg)

## Objetivo
Registrar como a suite automatizada valida a API de campanhas de cashback, quais ferramentas sao usadas e onde consultar as evidencias geradas pela integracao continua.

## Ferramentas
| Ferramenta | Uso no projeto |
| --- | --- |
| Mocha | Orquestracao dos cenarios automatizados de API |
| Playwright APIRequestContext | Cliente HTTP usado pelos testes para chamar a API |
| Mochawesome | Geracao do relatorio HTML e JSON da execucao |
| GitHub Actions | Execucao automatica da suite a cada push ou pull request |
| GitHub Pages | Publicacao visual do relatorio Mochawesome da branch `main` |

## Como executar localmente
```bash
npm ci
npm test
```

Os testes sobem a aplicacao Express em uma porta livre, executam os cenarios de API e gravam o relatorio em `reports/api`.

## Execucao na integracao continua
O workflow [Continuous Integration](https://github.com/PedroMendes414/Projeto-Portif-lio-Pessoal---M2.0/actions/workflows/ci.yml) roda automaticamente em:

- push para `main`;
- pull request direcionado para `main`;
- execucao manual pela aba Actions.

Etapas executadas:

1. checkout do repositorio;
2. instalacao limpa com `npm ci`;
3. execucao da suite com `npm run test:ci`;
4. validacao em Node.js 20.x e 22.x;
5. publicacao do relatorio como artifact por 7 dias;
6. deploy do relatorio Mochawesome no GitHub Pages quando a branch `main` passa nos testes.

## Relatorio visual
O relatorio HTML do Mochawesome fica publicado no GitHub Pages:

[Abrir relatorio visual](https://pedromendes414.github.io/Projeto-Portif-lio-Pessoal---M2.0/)

Quando uma nova alteracao e enviada para `main`, a pagina e atualizada automaticamente apos a conclusao da pipeline.

Para o primeiro deploy visual funcionar, o GitHub Pages precisa estar habilitado no repositorio em `Settings > Pages > Build and deployment > Source > GitHub Actions`. Se essa configuracao ainda nao estiver ativa, a CI continua passando e informa no resumo da execucao que o deploy visual foi pulado.

## Evidencias por execucao
Os artifacts de cada execucao ficam disponiveis na aba Actions:

[Consultar execucoes da CI](https://github.com/PedroMendes414/Projeto-Portif-lio-Pessoal---M2.0/actions/workflows/ci.yml)

Use os artifacts quando precisar comparar uma execucao especifica ou baixar o pacote completo `reports/api`.

## Cobertura funcional atual
| Area | Exemplos de validacao |
| --- | --- |
| Autenticacao | login administrativo, login de usuario comum, credenciais invalidas |
| Autorizacao | bloqueio de rotas administrativas para usuario comum ou sem token |
| Campanhas | criacao, listagem, pausa, reativacao e exclusao |
| Simulacao | calculo de cashback, campanhas ativas, valor minimo e payload invalido |
| Usuarios | cadastro, duplicidade e acesso as campanhas proprias |

Na ultima validacao local antes da configuracao da CI, a suite executou 48 cenarios com sucesso.

## Relacao com outras paginas
- estrategia geral: [Estrategia de Testes](Estrategia-de-Testes)
- casos detalhados: [Casos de Teste](Casos-de-Teste)
- como executar a API: [Como Executar a API](Como-Executar-a-API)
