## Histórico de Revisão

|    Data    | Versão |                  Descrição                 |             Autor             |
|:----------:|:------:|:------------------------------------------:|:-----------------------------:|
| 28/03/2017 |   1.0  |            Criação do documento            |          Danilo Barros        |


----
## Índice

[1. Introdução](#1-introdução)

[2. Modelo para desenvolvimento do Cronograma do Projeto](#2-Processo-para-o-gerenciamento-do-cronograma-do-projeto)

[2.1 Ferramenta](#21-ferramenta)

[3. Precisão e unidades de medidas](#3-precisão-e-unidades-de-medidas)

[4. Procedimentos organizacionais relacionados](#4-procedimentos-organizacionais-relacionados)

[5. Processos para definição e manutenção do cronograma](#5-processos-para-definição-e-manutenção-do-cronograma)

[6. Regras para medição de desempenho](#6-regras-para-medição-de-desempenho)

[7. Cronograma](#7-cronograma)

----

## 1. Introdução

<p align="justify"> &emsp;&emsp; Segundo o PMBOK 5ª edição, planejar o gerenciamento do cronograma é o processo de estabeleer as políticas, os procedimentos e a documentação para o planejamento, desenvolvimento, gerenciamento, execução e controle do cronograma do projeto. Sendo assim, esse documento tem como principal objetivo descrever o processo de gerenciamento, explanando todo o processo descrito acima com o intuito de genrenciar o cumprimento correto e pontual do projeto.</p>

## 2. Processo para o gerenciamento do cronograma do projeto

<p align="justify">&emsp;&emsp; O processo e suas atividades para o gerenciamento do cronograma são exemplificados abaixo: </p>

![Processo de gerenciamento de tempo](imagens/gerenciamento_tempo.png)

* **Definir atividades:** Essa atividade se concentra em definir quais são as atividades a serem cumpridas durante o projeto e listá-las. Essa atividade deve ser realizada em equipe, pela gerência, para que em comum acordo as atividades sejam definidas. Para o projeto essa atividade se baseará na metodologia tradicional RUP.
* **Definir marcos:** Essa atividade consiste em colocar marcos importantes do projeto, como entregas de software, no cronograma, para que a equipe se baseie nesses marcos para que possa atingir os objetivos especificos de cada marco.
* **Sequenciar atividades:** Representa o esforço alocado para colocar as atividades listadas em ordem de prioridade para execução, levando em conta os marcos encontrados.
* **Estimar duração e recursos:** A equipe de gerência deve estimar a duração e recursos das atividades listadas, baseando-se nas experiências e opiniões especializadas. A estimação dos recursos está principalmente ligada a quantas pessoas serão necessárias para realizar dada tarefa, assim atribui-se responsáveis para realizar as tarefas listadas, que podem ser tanto da equipe de gerência, quanto da de  desenvolvimento. Já para a estimação da duração, a equipe de gerência deve estimar a duração com base na experiência especializada de projetos semelhantes, assim como na análise PERT, que estima durações otimistas, pessimistas e esperadas, e ao final gera a média ponderada de tais durações. Após definida a duração, deve-se então definir datas para início das atividades.
* **Desenvolver cronograma:** Com as atividades listadas, sequenciadas, estimadas e alocadas para responsáveis, deve-se construir o cronograma com base nessas informações.
* **Controlar cronograma:** Tal atividade consiste em analisar o cumprimento e execução das atividades definidas no cronograma criado. Também deve-se analisar se os recursos alocados para as atividades estão corretos, assim como a duração estimada. Caso haja divergência entre o executado e o estimado, deve-se então solicitar mudança no cronograma, que será realizada pela equipe de gerência durante a manutenção do cronograma.

### 2.1 Ferramenta

<p align="justify"> &emsp;&emsp; A ferramenta escolhida para desenvolvimento do cronograma foi o <i>Google Spreadsheets</i> na plataforma <i>Google Drive</i>, por proporcionar edição online e simultânea entre todos os membros do grupo e também por permitir um controle maior quanto a customização de fórmulas e edições específicas para datas.</p>

## 3. Precisão e unidades de medidas

<p align="justify"> &emsp;&emsp; A análise das atividades a serem relizadas e suas unidades de medidas serão por meio de sua duração em dias ou horas.
<p align="justify">
&emsp;&emsp;A medida em dias define o prazo em que a atividade sera desenvolvida, dessa forma especificando uma data de começo e uma de termino. Já a medida em horas tem como objetico definir uma medição mais minunciosa da realização das tarefas, para que dessa forma o cálculo dos custos seja mais preciso. É possível visualizar tais medidas de forma mais detalhada no <a href="https://docs.google.com/spreadsheets/d/1clVDx4y_hfg1jNFferZGLET8KvC2lXvmjC_KZQSLhy4/edit#gid=1752697095">Cronograma</a>.</p>

## 4. Procedimentos organizacionais relacionados

<p align="justify"> &emsp;&emsp; Para controlar o cronograma, se tomará por base o <a href="https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/Plano-de-Gerenciamento-do-Projeto">Plano de Gerenciamento do Projeto</a>, o <a href="https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/Cronograma">Cronograma</a> e as informações de desempenho coletadas durante a execução ao longo do projeto.
<p align="justify">   
&emsp;&emsp; Com Plano de Gerenciamento do Projeto, a linha base do cronograma e usando como base a <a href="https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/EAP">EAP</a>, que descreve as atividades a serem realizadas e em qual momento do projeto isso deve ocorrer, se compara com dados reais com o objetivo de julgar se é necessário a tomada de uma ação corretiva, preventiva ou uma mundança. </p>

## 5. Processos para definição e manutenção do cronograma

<p align="justify"> &emsp;&emsp; O processo de manutenção do cronograma ocorre sempre que se julga necessário uma mudança nas atividades do cronograma, durante a execução da atividade de [controlar o cronograma](#2-Processo-para-o-gerenciamento-do-cronograma-do-projeto). O processo de manutenção pode ser visto abaixo: </p>

![Processo de gerenciamento de tempo](imagens/processo_mudanca_tempo.png)

* **Analisar mudança e seu motivo:** A equipe de gerência tem que entender a razão daquela mudança estar sendo solicitada (se houve erro na aloação de recursos ou na estimativa da duração) e o porquê dela ser necessária para o projeto.
* **Analisar impactos:** A equipe de gerência tem que conhecer as consequências que a mudança acarretará no projeto, em questões de custo, duração e alocação de recursos. A partir dessa análise a equipe deve ser capaz de julgar se a mudança é realmente necessária, caso seja julgado como negativo o processo de manutenção acaba, caso contrário o processo segue em suas tarefas.
* **Replanejar ativiades:** Essa atividade se baseia em redefinir durações, datas e recursos das atividades afetadas pela mudança.
* **Atualizar o cronograma:** A equipe de gerência deve então atualizar o cronograma baseando-se nos resultados e decisões tomadas nas atividades anteriores.

## 6. Regras para medição de desempenho

<p align="justify"> &emsp;&emsp; Segundo o PMBOK a análise de desemoenho medem, comparam e analisam o desempenho de cronograma, para tal, podem ser utilizadas técnicas como a análise das tendências, método do caminho crítico, método da corrente crítica e gerenciamento do valor agregado.</p>

<p align="justify"> &emsp;&emsp; Para esse projeto a medição será dada pelo gerenciamento do valor agregado (GVA). Tal gerenciamento indica se o projeto está atrasado ou adiantado com base no tempo. Sendo assim, se baseará pela variação do cronograma (SV ou <i>Schedule Variance</i>) e no índice de desempenho de prazos (SPI ou <i>Schedule Performance Index</i>).</p>

<p align="justify"> &emsp;&emsp; A variação do cronograma é dada pela diferença entre o valor agregado (EV ou <i>Earned Value</i>) e o valor planejado (PV ou <i>Planned Value</i>).</p>
<p align="center">SV = EV - PV</p>

<p align="justify"> &emsp;&emsp; O índice de desempenho de prazos é dado pela razão entre o valor agregado e o valor planejado.</p>
<p align="center">SPI = EV/PV</p>

## 7. Cronograma

O cronograma do projeto pode ser acessado através do [link](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Cronograma).

## Referências Bibliográficas

<p align="justify">PMBOK, GUIA. "Um guia do conjunto de conhecimentos em gerenciamento de projetos.", 5a. ed.- EUA: <i>Project Management Institute</i>, 2013.</p>