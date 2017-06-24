## 1. Relato da _Sprint_

<p align="justify">&emsp;&emsp;A <i>Sprint</i> foi marcada pelo final do semestre, e com isso o cansaço devido a outras matérias  <i>Sprint</i> alguns membros tinham provas de outras disciplinas. Apesar disso, o time reuniu esforços para aliviar a falta de tempo de alguns membros, o que foi eficiente e significativo para os resultados obtidos.

<p align="justify">&emsp;&emsp;O avanço nas histórias foi significativo, principalmente considerando o nível de dificuldade das mesmas, tendo sido a maior parte delas entregue e com certa antecedência, No entanto não foi possível a conclusão das notificações, principalmente devido à falta de recursos disponibilizados pela universidade, o que faria com que nós alunos tivessemos que tirar do próprio bolso. Outro ponto positivo foi a realização do início do processo de <i>Deploy</i>. Assim, dos 34 pontos planejados, foram integralizados 26.

------------

## 2. Fechamento da _Sprint_

### 2.1 Backlog da Sprint

| US | História | Pontos | Status
|:-----: | ------- | :----: | :----:
| US16 | Eu, como **administrador**, desejo que o sistema **gere os resultados dos formulários** para melhor **compreensão/análise das informações coletadas**. |8|:white_check_mark: |
| US44 | <p align="justify">Eu, como **usuário**, desejo **receber notificações na plataforma Android a respeito de novos fóruns** para **me manter informado a respeito das datas de ocorrência dos mesmos**.> | 8 |:white_check_mark: |
| US48 | <p align="justify">Eu, como **desenvolvedor**, desejo **acrescentar um loading spinner** para **todas as páginas que precisam de carregamento**. |5|:white_check_mark:|
| US49 | <p align="justify">Eu, como **desenvolvedor**, desejo **registrar a resposta de um coordenador para um formulário**. |8|:white_check_mark:|
| US52 | <p align="justify">Quando deletado ou alterado algum item em alguma das listagens do aplicativo, o mesmo deverá ser capaz de recarregar a lista automaticamente. |5|:white_check_mark:|

### 2.2 Pontuação Final
* __Pontos Concluídos:__ 34 Pontos Concluídos
* __Pontos Não Agregados:__  0 Pontos

------------

## 3. _Burndown Chart_

![Burndown Sprint 6](imagens/burndown-sprint-6.png)

------------

## 4. Velocity

![Velocity Sprint 6](imagens/velocity-sprint-6.png)

------------

## 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos à Melhorar | Pontos Negativos |
| :--------------: | :--------------: | :----------------: |			
| Cobertura de Testes | Deploy | Algum Membro do grupo não levou a metodologia à sério |
| PR's aceitos com testes de aceitação				| Pontualidade 				| notificações				|
| Integrantes dispostos a ajudar	| Ausência nas reuniões				| Foco |
| Pareamento 				| Comunicação com o cliente				| CPD não provendo servidor e ambiente de produção				|
| PR aceito antes da reunião		| Dívidas pendentes				| View de listview (Xamarin não possui suporte para tal)	|
| Atualização de Planejamento e Resultados da Wiki tempo hábil				| Wiki				| Papel do PO				|
| Decisão do local das reuniões				| Métricas				| Memória do Java (Notificação p/ o AppVeyor)				|
| Controle das dailies				| Kanban				 | Atribuição de histórias				|
| Proatividade MDS				| Presença na Daily				| Ausência devido a Campus Party				|
| Formulário na API				| EVM				| Resultados da Sprint 2				|
| Loading Spinner | Corrigir burndown				| |
| Scrum Master				| Presença nos fechamentos de Sprint				| |
| Felipe				|  |  |
| Histórias importantes entregues				|  |  |
| TA ACABANDO				| | |  							


------------

## 6. Quadro de Conhecimento

![conhecimento6](https://user-images.githubusercontent.com/17709034/27509832-a1657bf6-58db-11e7-9ee8-08edf759024a.png)

------------

## 7. Análise das Métricas

A planilha contendo o resultado das métricas encontra-se nesse link:
https://docs.google.com/spreadsheets/d/1KWjYuBSgxrsuUAXnqMVLkOtW6eS1aqrbrA8P-h487rM/edit?usp=drive_web

### 7.1 Acoplamento de Classes

Como apresentado na planilha, e de acordo com as margens de qualidade levantadas, a maioria das classes possui um resultado satisfatório de acoplamento de classe, com uma ressalva para as classes **AppMasterViewModel** e **FormDetailViewModel**, que estão com resultados **ruins**, e **CoordinatorMasterPageViewModel**,  **ForumDetailViewModel**, **NewFormViewModel** e **UserEditViewModel**, que estão com resultados "médios".

### 7.2 Linhas de Código

A quantidade de linhas de código nessa sprint também teve um resultado satisfatório, com ressalva para os métodos **AppMasterViewModel()**, **GetFormParser(string, string)**, **GetFormsParser(string)**, **PostFormAnswerBuilder(FormAnswer)**, **PostFormbuilder(NewFormViewModel)**, **AppMasterViewModel(IPageService)**, **NewFormViewModel(IUserDialogs, IPageService)**, que estão com análise **média** de acordo com as margens.

### 7.3 Complexidade Ciclomática

A complexidade ciclomática das classes em comparação à sprint anterior não apresentaram grandes variações, em consequência a isso seu resultado é satisfatório.
------------

## 8. EVM

<p align="justify">Por meio do EVM da Sprint, nota-se que o projeto, em relação ao custo, deu uma evoluída relevante, onde a equipe pôde sair dos valores negativos e agregar mais valor do que o planejado. Isso se deu devido, nesta Sprint, que a equipe entregou 3 vezes mais pontos do que o planejado. No meio da Sprint foi adicionado uma história de 8 pontos, refletindo diretamente no valor agregado. Além disto, foi quitada uma dívida de 5 pontos. Com isso, a equipe fechou a Sprint agregando R$189.34 a mais, sendo por volta de 1% a mais do que o planejado, de acordo com o valor do CPI.</p>

![evm s6](imagens/evm-sprint-6.png)

![evm s6-1](imagens/evm-sprint-6.1.png)

![ev s6](imagens/evm-pv-sprint-6.png)

![cpi s6](imagens/evm-cpi-sprint-6.png)

![cv s6](imagens/evm-cv-sprint-6.png)


## 9. Registros de Presença nas _Dailies_    
| Nome  |Segunda-feira | Terça-feira | Quarta-feira | Quinta-feira | Sexta-feira |     
|:-----:|:-------:|:-------:|:-------:|:-------:|:-------:|
|Arthur          | :white_check_mark: | :white_check_mark: | :x:                | :white_check_mark: | :white_check_mark: |
|Breno           | :x:                | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x:                |
|Clarissa        | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Danilo          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Felipe          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Lucas           | :x:                | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Mariana         | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Romeu           | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x:                |
|Thiago          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Vitor Bertulucci| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|Vitor Falcão    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x:                |