## 1. Relato da _Sprint_

<p align="justify">&emsp;&emsp;A <i>Sprint</i> foi marcada pela dificuldade dos membros em conciliar o tempo necessário para a dedicação em outras disciplinas com o andamento do trabalho - ao longo da <i>Sprint</i> alguns membros tinham provas de outras disciplinas. Apesar disso, o time reuniu esforços para aliviar a falta de tempo de alguns membros, o que foi eficiente e significativo para os resultados obtidos.

<p align="justify">&emsp;&emsp;O avanço nas histórias foi significativo, principalmente considerando o nível de dificuldade das mesmas, tendo sido a maior parte delas entregue e com certa antecedência. De acordo com a experiência adquirida durante a <i>Sprint</i> passada, o time optou por dividir a história de notificar usuários em duas histórias de 8 pontos: uma para <i>Android</i> e outra para <i>iOS</i>, sendo a realização da primeira desejada para esta <i>Sprint</i>. No entanto, mesmo com a melhor organização das histórias, não foi possível a conclusão desta, principalmente devido à falta de tempo dos membros do time e da escassez de informações sobre a implementação usando <i>Xamarin</i>. Assim, dos 25 pontos planejados, foram integralizados 17.

------------

## 2. Fechamento da _Sprint_

### 2.1 Backlog da Sprint

| US | História | Pontos | Status
|:-----: | ------- | :----: | :----:
| US13 | Eu como **administrador**, desejo **remover formulário** para **dispensar formulários considerados desnecessários**. |3|:white_check_mark: |
| US46 | <p align="justify">Eu, como **desenvolvedor** desejo **aumentar a cobertura de teste**, para **garantir a integridade do software**. | 3 |:white_check_mark: |
| US15 | <p align="justify">Eu, como **coordenador**, desejo **responder formulário** para **contribuir com as informações a serem coletadas**.> |8|:white_check_mark:|
| US47 | <p align="justify">Eu, como **desenvolvedor**, desejo **refatorar as telas do software** para **melhorar a experiência do usuário**. |3|:white_check_mark:|
| US44 | <p align="justify">Eu, como **usuário**, desejo **receber notificações na plataforma Android a respeito de novos fóruns** para **me manter informado a respeito das datas de ocorrência dos mesmos**. |8|:x:|

### 2.2 Pontuação Final
* __Pontos Concluídos:__ 17 Pontos Concluídos
* __Pontos Não Agregados:__  8 Pontos

------------

## 3. _Burndown Chart_

![Burndown Sprint 5](imagens/burndown-sprint-5.png)

------------

## 4. Velocity

![Velocity Sprint 5](imagens/velocity-sprint-5.png)

------------

## 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos à Melhorar |
| :--------------: | :--------------: | :----------------: |			
| Cobertura de testes 				                       | Deixar trabalho pra reunião            | Disponibilidade de iPhone |
| PR's aceitos com testes de aceitação                     | Pontualidade                           | Conhecimento não disseminado  |
| Integrantes dispostos a ajudar	                       | Disponibilidade                        | Foco    |
| Pareamento 				                               | Ausência nas reuniões				    | Licença				 |
| PR aceito antes da reunião                               | Conhecimento                           | Histórias mal pontuadas		|
| Rapidez para atualizar Planejamento e Resultados da Wiki | Decisão do local das reuniões          | Inserir data de conclusão nas tasks e fazer tasks testáveis |
| Papel de Scrum na daily			   | GPP sem tempo na semana				                 | Notificações             |
| Controle das dailies				   | Comunicação com o cliente				                 | Falta de disposição no final do semestre |
| Proatividade MDS				       | Alguns membros do grupo não levam a metodologia à sério | Participação de GPP	 |
|                                      | Dívidas pendentes				                         | Prova de desenho				 |
|                                      | Wiki				                                     | Deploy				 |
|                                      | Métricas				                                 |Poucos pontos agregados na <i>Sprint</i> |
|                                      | Problemas com o ambiente				                 | Presença na Daily				 |
|                                      | Priorização das histórias 				      | CPD não provendo servidor e ambiente de produção |
|                                      | Daily				                          | View de listview (Xamarin não possui suporte para tal) |
|                                      | Pareamento não gerou os resultados esperados |  |
|                                      | Kanban				                          |  |
|                                      | Formulário na API			                  |  |



------------

## 6. Quadro de Conhecimento

![quadro conhecimento 5](https://user-images.githubusercontent.com/17709034/27190897-566348d8-51cc-11e7-8f43-f06cf224b5f2.png)

------------
## 7 Análise das Métricas

A planilha contendo o resultado das métricas encontra-se nesse link:
https://docs.google.com/spreadsheets/d/1KWjYuBSgxrsuUAXnqMVLkOtW6eS1aqrbrA8P-h487rM/edit?usp=drive_web

### 7.1 Acoplamento de Classes

Como apresentado na planilha, e de acordo com as margens de qualidade levantadas, todas as classes possuem resultado **bom**.

### 7.2 Linhas de Código

A quantidade de linhas de código nessa sprint também teve um resultado satisfatório, com ressalva para os métodos **AppMasterViewModel()**, **GetFormParser(string, string)**, **GetFormsParser(string)**, **PostFormAnswerBuilder(FormAnswer)**, **PostFormbuilder(NewFormViewModel)**, **AppMasterViewModel(IPageService)**, **NewFormViewModel(IUserDialogs, IPageService)**, que estão com análise **média** de acordo com as margens. Após a análise desses métodos, concluiu-se que não é possível realizar refatoração dos mesmos.

### 7.3 Complexidade Ciclomática

A complexidade ciclomática das classes em comparação à sprint anterior não apresentaram grandes variações, em consequência a isso seu resultado é satisfatório.

------------

## 8. EVM

Reparando no EVM, a equipe deixou de agregar 8 pontos. Isso se deu devido a notificação no Xamarin não ser totalmente consolidada de forma nativa. Isso refletiu diretamente no custo, onde a equipe fechou a Sprint agregando R$49,28 a menos do que o planejado. Apesar disto, pela Índice de Desempenho de Custo, nota-se que esse valor foi menos de 1% do custo que estava planejado.

![evm s5](imagens/evm-sprint-5.png)

![evm s5-1](imagens/evm-sprint-5.1.png)

![ev s5](imagens/evm-pv-sprint-5.png)

![cpi s5](imagens/evm-cpi-sprint-5.png)

![cv s5](imagens/evm-cv-sprint-5.png)

## 9. Registros de Presença nas _Dailies_    
| Nome  |Segunda-feira | Terça-feira | Quarta-feira | Quinta-feira | Sexta-feira |     
|:-----:|:-------:|:-------:|:-------:|:-------:|:-------:|
|Arthur          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x:                | :x:                |
|Breno           | :white_check_mark: | :x:                | :white_check_mark: | :white_check_mark: | :x:                |
|Clarissa        | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Danilo          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Felipe          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Lucas           | :x:                | :white_check_mark: | :x:                | :white_check_mark: | :white_check_mark: |
|Mariana         | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Romeu           | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Thiago          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Vitor Bertulucci| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x:                |
|Vitor Falcão    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x:                | :x:                |
