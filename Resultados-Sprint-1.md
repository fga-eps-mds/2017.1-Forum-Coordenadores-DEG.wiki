## 1. Relato da _Sprint_

<p align="justify">&emsp;&emsp;De uma forma geral, a <i>Sprint</i> 1 foi realizada com certo êxito. Foram planejadas 8 histórias de usuário, sendo totalizado 27 pontos planejados.

<p align="justify">&emsp;&emsp;Ao decorrer da <i>Sprint</i> foram integralizadas 5 histórias de usuário, deixando 3 história de divida técnica para as próximas sprints. Sendo assim foram integralizados 19 pontos planejados, deixando 9 pontos planejados sem integralizar.

<p align="justify">&emsp;&emsp;A dívida técnica se deu pela política adotada de Gerência de Configuração, onde não é aceito um Pull Request (história de usuário) sem testes. Sendo assim, a história por mais completa que estivesse, porém sem testes, não agregou valor para a aplicação.

<p align="justify">&emsp;&emsp;Um fator que dificultou o sucesso total foi o início tardio das implementações das tarefas propostas.</p>

------------

## 2. Fechamento da _Sprint_

### 2.1 Backlog da Sprint

| ID | História | Status |
|:--:| ------- | :----: |
| US04 | Eu, como **administrador**, desejo **remover um usuário do sistema** para **desvinculá-lo do contexto do aplicativo** | :x: |
| US05 | Eu, como **administrador**, desejo **visualizar um usuário do sistema** para **ter acesso às informações detalhadas do mesmo** | :x: |
| US08 | Eu, como **administrador**, desejo **remover fórum** para **cancelar possível fórum** | :x: |
| US09 | Eu, como **coordenador**, desejo **informar presença** para **contribuir com levantamento de dados de comparecimento nos fóruns** | :white_check_mark: |
| US20 | Eu como **desenvolvedor** desejo **integrar a API com o sistema** para **conseguir persistir o bancos de dados de maneira remota.** | :white_check_mark: |
| US21 | Eu, como **desenvolvedor**, desejo **refatorar a view da tela inicial**, para **melhorar sua usabilidade**. | :white_check_mark: |
| US31 | Eu, como **desenvolvedor**, desejo **criar métodos requisição de forúm** para **acessar, salvar e atualizar dados em persistência global**. | :white_check_mark: |
| US33 | Eu, como **desenvolvedor**, desejo **refatorar o login**, para **melhorar sua estabilidade**. | :white_check_mark: |


### 2.3 Pontuação Final

* __Pontuação Total:__ 30 Pontos Planejados
* __Pontos Concluídos:__ 22 Pontos Concluídos
* __Pontos Não Agregados:__ 8 Pontos Não Agregados Nessa Sprint

------------

## 3. _Burndown Chart_

![bd s1](https://user-images.githubusercontent.com/17709034/27413279-b7e6045c-56d0-11e7-88de-09dde2e9cd75.PNG)

O Burndown antigo encontra-se neste [link](https://drive.google.com/file/d/0B1YdRF8r-xuQbFdqMjFpeHhvaG8/view?usp=sharing)

------------

## 4. Velocity

![Velocity Sprint 1](imagens/velocity-sprint-1.png)

O Velocity antigo encontra-se neste [link](https://drive.google.com/file/d/0B1YdRF8r-xuQNWc4UThkN01vRXM/view?usp=sharing)

------------

## 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos à Melhorar |
| :--------------: | :--------------: | :----------------: |
| Adequação às Políticas de Git   | Testes de Aceitação             | Pontualidade |
| Estabilidade no Xamarin         | Dívidas Pendentes               | Daily remota |
| Bom relacionamento entre o Time | Demora para início das tarefas  | Disponibilidade |
| Dailies Presenciais             | Demora para Decidir local da reunião | Foco |
| Capacidade Técnica do Time      | Wiki                            | Teste Unitário |
| API                             | Comunicação com o cliente       | Conhecimento |
| Fidelidade com o Protótipo      | Métricas                        | Priorização de Histórias |
|                                 | Deixar trabalho pra reunião     | Início tardio do desenvolvimento |
|                                 | Deploy                          | Uso do Kanban |
|                                 | Disponibilidade de iPhone e Mac | Pull Request Tardio |
|                                 |                                 | Dívidas |
|                                 |                                 | Pareamento |
|                                 |                                 | Dedicação igualitária dos membros |

------------

## 6. Quadro de Conhecimento

![Conhecimento](imagens/quadro-conhecimento-sprint-1.png)

## 7. Análise das Métricas

A planilha contendo o resultado das métricas encontra-se nesse link:
https://docs.google.com/spreadsheets/d/1KWjYuBSgxrsuUAXnqMVLkOtW6eS1aqrbrA8P-h487rM/edit?usp=drive_web

### 7.1 Acoplamento de Classes

Como visto na planilha, e de acordo com as margens de qualidade levantadas, todas as classes tiveram um **bom** resultado de acoplamento de classes, onde nenhuma das classes desenvolvidas possui muitas chamadas ou interações com outras classes.

### 7.2 Linhas de Código

A quantidade de linhas de código nessa sprint também teve um resultado satisfatório, todos os métodos possuem poucas linhas de código o que garante uma boa divisão de atividades sendo realizadas nos mesmos e uma maior facilidade de manutenção.

<<<<<<< HEAD
### 7.3 Complexidade Ciclomática

Nessa sprint, como foi a primeira a ser analisada, a complexidade ciclomática não deverá apresentar nenhum resultado, visto que o calculo para analise exige o resultado da análise da sprint anterior.
=======
Por
>>>>>>> 667ec8cab87f89f68601ecd576fbdb26ed508fbd


## 8. EVM

<p align="justify"> Por meio do EVM da Sprint 1 podemos perceber que a equipe piorou em relação à Sprint anterior. 
Como visto nos resultados acima, a equipe não agregou o tanto que planejou, deixando um débido na Sprint de 8 pontos. Esses pontos, somados aos 2 pontos não entregues da Sprint 0, resultado em 10 pontos planejados não entregues, resultou nos valores de Valor Agregado (EV), CPI e SPI abaixo do idea, onde a equipe agregou menos do que planejou e por isso o valor dela é negativo na Variação dos Custos.</p>

<p align="justify">Em resumo, a equipe agregou menos do que o que planejou, ou seja, entregou um valor inferior ao ideal, devido ao acúmulo de dívidas técnicas em relação aos pontos planejados.</p>

![evm s1](imagens/evm-sprint-1.png)

![evm s1-1](imagens/evm-sprint-1.1.png)

![ev s1](imagens/evm-pv-sprint-1.png)

![cpi s1](imagens/evm-cpi-sprint-1.png)

![cv s1](imagens/evm-cv-sprint-1.png)

## 9. Erratas (27/05/2017)

<p align="justify">Analisando em retrospectiva os resultados da <i>Sprint</i> 1, foi constatado que algumas histórias dadas por completas (<b>US 05, US 04, US 08</b>), estavam sem teste, portanto foram computadas como completas erroneamente. Sendo assim, corrigimos os resultados da <i>Sprint</i> 1 para corresponder com a realidade, resultando assim em uma <b>dívida de 8 pontos</b>, totalizando <b>10 pontos</b> de dívida técnica e um <b>velocity de 19.75</b>.</p>
