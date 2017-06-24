## 1. Relato da _Sprint_

<p align="justify">&emsp;&emsp;De uma forma geral, a <i>Sprint</i> 4 foi realizada com êxito. No decorrer da <i>sprint</i>, foi necessário um ajuste nas histórias escolhidas, pois uma delas, (Remover Formulário) dependia de outra que estaria sendo concebida na mesma <i>sprint</i> (Visualizar Formulário). Os testes de aceitação deixaram de ser um problema para a equipe na <i>sprint</i> 3, e várias dívidas técnicas que dependiam de testes de aceitação puderam ser quitadas.
<p align="justify">&emsp;&emsp;Uma história não foi concluída (Enviar Notificação), entretanto, a equipe conseguiu concluir as demais histórias planejadas, e também as histórias adicionadas para a <i>sprint</i>, e diminuir consideravelmente a dívida técnica que a equipe acumulou por histórias entregues sem testes de aceitação, pois de acordo com a política de Gerência de Configuração, histórias só serão aceitas com testes.
<p align="justify">&emsp;&emsp;A dificuldade em concluir 100% do planejado se deve ao fato de que o envio de notificações possui nível técnico e de complexidade altos, e requer mais tempo e pesquisa por parte do time de desenvolvimento para ser concluído.</p>
<p align="justify">&emsp;&emsp; Nessa <i>sprint</i>, diversas dívidas técnicas remanescentes de <i>sprints</i> passadas foram quitadas. Foram integralizadas 3 histórias de usuário e uma história técnica. Uma história técnica foi acrescentada e implementada no meio da <i>sprint</i>. Assim, foram integralizados 12 pontos planejados, 3 pontos adicionados, e 8 pontos de dívidas passadas, deixando 13 pontos planejados sem integralizar.</p>

------------

## 2. Fechamento da _Sprint_

### 2.1 Backlog da Sprint

| US | História | Pontos | Status
|:-----: | ------- | :----: | :----:
| US08 | Eu, como **administrador**, desejo **remover fórum** para **cancelar possível fórum**. |3|:white_check_mark: |
| US11 | <p align="justify">Eu, como <b>administrador</b>, desejo <b>visualizar formulário</b> para <b>ter acesso às informações detalhadas do formulário</b> específico. | 8 |:white_check_mark: |
| US39 | <p align="justify">Eu, como <b>desenvolvedor</b>, desejo <b>alterar a API</b> para que os <b>formulários possam ser criados sem a necessidade do fórum</b>.</p> |3|:white_check_mark:|
| US40 | <p align="justify">Eu, como <b>usuário</b>, desejo <b>receber notificação</b> a respeito do próximo fórum, para <b>me manter informado a respeito das datas de ocorrência</b> dos mesmos e tratando-se a respeito dos formulários desejo ser notificado quando forem alterados/criados.</p> |13|:x:|
| US42 | <p align="justify">Eu, como <b>administrador</b>, desejo <b>listar formulários existentes</b> para ter o <b>controle de todos os formulários do sistema</b>.</p> | 1|:white_check_mark: |   

#### 2.2 Dívidas Técnicas Quitadas

| US | História | Pontos |
|:-----:| ------- | :----: |
| US04 |Eu, como **administrador**, desejo **remover um usuário do sistema** para **desvinculá-lo do contexto do aplicativo**.|2 |
| US05 |Eu, como **administrador**, desejo **visualizar um usuário do sistema** para **ter acesso às informações detalhadas** do mesmo.|3|
| US08 |Eu, como **administrador**, desejo **remover fórum** para **cancelar possível fórum**. |3|


#### 2.3 Histórias Acrescentadas

| US | História | Pontuação |
|:----:| ------- | :----: |
|US43 | <p align="justify">Eu, como <b>desenvolvedor</b>, desejo <b>alterar a API</b> para que <b>formulários criados tenham data de vencimento</b>.</p>| 3 |

### 2.3 Pontuação Final

* __Pontuação Total:__ 36 Pontos
* __Pontos Concluídos:__ 23 Pontos Concluídos
* __Pontos Não Agregados:__  13 Pontos

------------

## 3. _Burndown Chart_

![Burndown Sprint 4](imagens/burndown-sprint-4.png)

------------

## 4. Velocity

![Velocity Sprint 4](imagens/velocity-sprint-4.png)

------------

## 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos à Melhorar |
| :--------------: | :--------------: | :----------------: |			
| Scrum Master (Mariana) e Product Owner (Clarissa)  | Deixar trabalho pra reunião            | Alguns membros do grupo não levam a metodologia à sério |
| PR's aceitos com testes de aceitação | Pontualidade                           |Dívidas pendentes  |
| Comunicação de notícias importantes  | Disponibilidade                        | Wiki***    |
| Decisão do local das reuniões        | Falta de disposição no final do semestre | Métricas                    |
| Teste de aceitação                   | Conhecimento                            | Deploy                 |
| API testada                          | Pareamento                              | Foco                            |
| Comunicação da equipe                | Planejamento                            | Disponibilidade de iPhone             |
| Comunicação com o cliente            | PR aceito antes da reunião              | Problemas com o ambiente                      |
| Cobertura de testes                  | Dificuldade de hospedar o banco de dados pelo cliente(CPD)   | Conhecimento não disseminado                    |
| Integrantes dispostos a ajudar       | Capacidade técnica                      | Priorização das histórias |
|                                      | Participação de membros em GPP          | Daily |
|                                      | Demora para atualizar Planejamento e Resultados da Wiki   |Pareamento não gerou os resultados esperados |
|                                      | Ausência nas reuniões                   | Falta de tempo pra estudo (pessoal) |
|                                      |                                         | Kanban |
|                                      |                                         | Licença |
|                                      |                                         | Histórias mal pontuadas |
|                                      |                                         | Inserir data de conclusão nas tasks e fazer tasks testáveis |
|                                      |                                         | Notificações |



------------

## 6. Quadro de Conhecimento    

![quadro conhecimento sprint 4](https://cloud.githubusercontent.com/assets/17709034/26766748/fd72de7a-496d-11e7-84cc-fa73b7384740.png)

------------
## 7 Análise das Métricas
A partir dessa sprint, os dados foram recolhidos e exportados através da ferramenta disponibilizada no Visual Studio. Durante as sprints anterioes todos os dados eram gerados pelo Visual Studio, porém eram exportados para a planilha a mão.
Cajo haja alguma dúvida a respeito da nova modelagem da tabela, acesse a página de [indicadores](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/Indicadores-M%C3%A9tricas)

A planilha contendo o resultado das métricas encontra-se nesse link:
https://docs.google.com/spreadsheets/d/1KWjYuBSgxrsuUAXnqMVLkOtW6eS1aqrbrA8P-h487rM/edit?usp=drive_web

### 7.1 Acoplamento de Classes

Como apresentado na planilha, e de acordo com as margens de qualidade levantadas, todas as classes possuem resultado **bom**. Esse resultado se deu pela divisão das classes sobrecarregadas em duas novas classes, o que reduziu o acoplamento e aumentou a facilidade de manutenção do código.

### 7.2 Linhas de Código

A quantidade de linhas de código nessa sprint também teve um resultado satisfatório, com ressalva para os métodos **AppMasterViewModel()**, **GetFormParser(string, string)**, **GetFormsParser(string)**, **PostFormAnswerBuilder(FormAnswer)**, **PostFormbuilder(NewFormViewModel)**, **AppMasterViewModel(IPageService)**, **NewFormViewModel(IUserDialogs, IPageService)**, que estão com análise **média** de acordo com as margens.

### 7.3 Complexidade Ciclomática

A complexidade ciclomática das classes em comparação à sprint anterior não apresentaram grandes variações, em consequência a isso seu resultado é satisfatório.

------------

## 8. EVM

<p align="justify">Por meio do EVM da Sprint 4, podemos perceber que, em relação à Sprint anterior, foi um pouco melhor relacionado ao valor agregado e os indicadores. Apesar disso, a equipe queimou menos pontos do que os planejados, mas foram queimadas dívidas técnicas. A equipe não agregou o tanto que planejou, deixando um débito na Sprint de 13 pontos. Esses pontos resultaram na queda dos valores de Valor Agregado (EV), CPI e SPI onde a equipe agregou menos do que planejou.</p>

<p align="justify">Em resumo, a equipe agregou menos do que o que planejou, ou seja, entregou um valor inferior ao ideal, devido ao acúmulo de dívidas técnicas em relação aos pontos planejados.</p>

![evm s4](imagens/evm-sprint-4.png)

![evm s4-1](imagens/evm-sprint-4.1.png)

![ev s4](imagens/evm-pv-sprint-4.png)

![cpi s4](imagens/evm-cpi-sprint-4.png)

![cv s4](imagens/evm-cv-sprint-4.png)

## 9. Registros de Presença nas _Dailies_    

| Nome  | Domingo |Segunda Feira | Terça Feira | Quarta Feira | Quinta Feira | Sexta Feira |     
|:-----:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
|Arthur| :x: | :x: | :white_check_mark: | :x: |:white_check_mark: |:white_check_mark: |
|Breno|:x:| :x: | :white_check_mark: | :x: |:white_check_mark: | :white_check_mark: |
|Clarissa|:x:| :white_check_mark: | :white_check_mark: | :white_check_mark: |:white_check_mark: | :x:|
|Danilo|:x: | :x: | :white_check_mark: | :white_check_mark: |:x: | :white_check_mark: |
|Felipe|:x: |:white_check_mark:| :white_check_mark: | :white_check_mark: |:white_check_mark: | :x: |
|Lucas|:x:|:x: |:x: | :x: |:white_check_mark: | :x: |
|Mariana|:x:| :white_check_mark: | :white_check_mark: | :white_check_mark: |:white_check_mark: | :white_check_mark: |
|Romeu|:x:| :white_check_mark: | :white_check_mark: | :x: |:x: | :x: |
|Thiago|:x: | :x: | :white_check_mark: | :white_check_mark: |:white_check_mark: | :white_check_mark: |
|Vitor Bertulucci|:x:| :white_check_mark: | :white_check_mark: | :white_check_mark: |:white_check_mark: | :white_check_mark: |
|Vitor Falcão|:x:| :x: | :x: |:white_check_mark: |:white_check_mark: | :x: |
