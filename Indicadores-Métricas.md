# 1. Indicadores de Qualidade do Processo

## 1.1 _Burndown_

<p align="justify">O Burndown é um artefato utilizado por equipes <i>Scrum</i> para obter a quantidade de pontos queimados pelo tempo da Sprint. Ele é calculado por Sprint e é utilizado como um dos indicadores para o planejamento das mesmas. </p>
<p align="justify">Idealmente, os pontos são queimados pelo que a equipe define como pronto, ou seja, por tasks pontuadas dentro de cada história, sendo elas testáveis. Caso uma <i>task</i> da História tenha sido concluída e testada, os pontos dela podem ser computados no Burndown.</p>
<p align="justify">Inicialmente, a equipe estava calculando o Burndown por meio de pontuação de tasks, independente das mesmas serem testadas ou não, o que era errado. Conversando com a professora da disciplina, a equipe então teve que modificar a estratégia de queima de pontos e comunicar a equipe das modificações. Segue o exemplo do Burndown da Sprint 0:</p>

![Burndown Sprint 0](imagens/sprint0_burndown.png)

## 1.2 _Velocity_

<p align="justify">O Velocity é um dos indicadores mais importantes dentro do planejamento de equipes ágeis, visto que ele mostra qual é a produtividade da equipe por Sprint. Ele é calculado como sendo a soma dos pontos queimados por todas as Sprints dividido pelo total das Sprints. Com isso, tem-se a média de queima de pontos por Sprint.</p>
<p align="justify">Com os cálculos do Velocity feitos e a média de pontos em mãos, é possível planejar a Sprint selecionando histórias que, somando seus pontos, se aproximem ao máximo da média calculada no Velocity. Com isso, a equipe pode aumentar as chances de entregar todos os pontos e agregar o valor planejado para o cliente. Segue o exemplo do Velocity até a Sprint 2:</p>

![Velocity](imagens/sprint2_velocity.png)

## 1.3 Retrospectiva

<p align="justify">De acordo com os rituais do Scrum, existe a Retrospectiva de Sprint. Nela a equipe pode definir o que deve ser discutido com a finalidade de melhorar algo que possa estar sendo um empecilho. A equipe então decidir por discutir os pontos positivos ou "Bom", pontos negativos ou "Ruim" e pontos "A melhorar". Esse ritual é feito anonimamente, e cada tópico é aberto para discussão para a equipe acordar ou desacordar sobre o que foi proposto. Essa discussão permite definir o que a equipe está de acordo, considerando esses três pontos, para melhorar tanto a qualidade da equipe quanto o relacionamento dos membros. Segue um exemplo de Quadro de Retrospectiva:</P>

<img src="https://cloud.githubusercontent.com/assets/17709034/26566045/78537494-44c6-11e7-8663-a16bff9cf398.png" width="800" height="280"/>

## 1.4 Quadro de Conhecimento

<p align="justify">O quadro de conhecimento mostra, em forma de tabela, o conhecimento de cada membro sobre as tecnologias que estão sendo utilizadas no projeto. Ele permite que a equipe de planejamento, baseando-se na metodologia Extreme Programming (XP), possa definir as duplas de pareamento de acordo com o conhecimento de cada integrante, para conseguir realizar a divisão de conhecimento e nivelar a equipe de desenvolvimento.</p>

Legenda para o Quadro de Conhecimento:

| Legenda | Significado |
|:--:|:--:|
| <img src="http://i.imgur.com/Sau4qzV.png" width="50" height="50"/> | Ótimo |
| <img src="http://i.imgur.com/U7LIaUl.png" width="50" height="50"/> | Bom |
| <img src="http://i.imgur.com/5SFdx9s.png" width="50" height="50"/> | Regular |
| <img src="http://i.imgur.com/t8atsBj.png" width="50" height="50"/> | Ruim |
| <img src="http://i.imgur.com/FOON9x5.png" width="50" height="50"/> | Péssimo |

Quadro de Conhecimento inicial:

![Quadro de Conhecimento](http://i.imgur.com/giQv9Ij.png)

# 2. Indicadores de Qualidade de Código

## 2.1 Métricas

Para a realização e análise das métricas, relacionadas à qualidade do código, foi utilizada a ferramenta de análise estática nativa do Visual Studio. A ferramenta, dentre outras métricas, analisa:

* **Complexidade Ciclomática:** Calcula o número de diferentes caminhos de código no fluxo do programa, quanto maior esse número pior é para se obter uma boa cobertura de código e consequentemente uma boa manutenibilidade. Para o nosso caso utilizaremos o número total calculado para que este possa ser comparado aos números de cada classe do projeto.

* **Acoplamento da Classe:** Calcula a quantidade de referências que uma classe é chamada, quanto maior a dependência, mais difícil eh o desacoplamento e, consequentemente, a manutenção. Classes com um bom índice de acoplamento possuem no **máximo** 30 referências.

* **Linhas de Código:** Indica o número de linhas no código que estão sendo executadas em cada método que está sendo utilizado, com essa métrica pode-se analisar os métodos que estão fazendo muito trabalho para que os mesmo possam ser divididos. Métodos com um bom índice de linhas de código possuem no **máximo** 20 linhas sendo executadas.

As métricas serão apresentadas nesta [planilha](https://docs.google.com/spreadsheets/d/1KWjYuBSgxrsuUAXnqMVLkOtW6eS1aqrbrA8P-h487rM/edit?usp=drive_web) e interpretadas à cada Sprint nos resultados.


## 2.2 Análise das métricas

A análise será analizada de acordo com a tabela abaixo:

[![](imagens/complexidade.png)](imagens/complexidade.png)

**Legenda:** <br>
**Xn-1** = Número coletado da sprint anterior <br>
**Xn** = Número coletado da sprint atual <br>
**(+20)** = Números acima de 20

[![](imagens/acoplamento.png)](imagens/acoplamento.png)

[![](imagens/linhas.png)](imagens/linhas.png)

Os números correspondentes às margens de qualidade são baseados em padrões levantados de acordo com a documentação disponível no site oficial da Microsoft.

https://msdn.microsoft.com/en-us/library/bb385914.aspx

### ERRATA:

A partir dessa sprint, os dados foram recolhidos e exportados através da ferramenta disponibilizada no Visual Studio. Durante as sprints anterioes todos os dados eram gerados pelo Visual Studio, porém eram exportados para a planilha a mão.

Planilha antes:
[![](imagens/metricas_exemplo_old.png)](imagens/metricas_exemplo_old.png)

Planilha depois:
[![](imagens/metricas_exemplo_atual.png)](imagens/metricas_exemplo_atual.png)

Com esse novo modelo de importação, são calculados os valores para todos os namespaces, classes e métodos, por isso alguns valores não serão levados em consideração com relação a metricas de complexidade ciclomática, acoplamento de classes e linhas de código. As linhas que não serão levadas em consideração na tabela estarão de acordo com a imagem a baixo:
[![](imagens/metricas_exemplo_colunas.png)](imagens/metricas_exemplo_colunas.png)

# 3. Agile EVM

<p align="justify">Earned Value Management (EVM) é uma técnica de gerenciamento de projetos incremental, utilizada em projetos ágeis, que integra Escopo, Cronograma e Recursos. No Agile EVM em específico, ele calcula valores presentes também no EVM tradicional, mas adaptado ao seu contexto e utilizando suas métricas específicas. Uma adaptação, por exemplo, é a utilização de pontos por história de usuário, que afere o seu esforço, basicamente, podendo nortear a equipe em relação ao planejamento. Tudo isso é mostrado em algumas tabelas do Agile EVM.</p>
<p align="justify">A imagem abaixo mostra o exemplo do Agile EVM da equipe, onde é melhor explicado neste <a href="https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/Earned-Value-Management-(EVM)">link</a>:</p>

![evm](imagens/evm-metricas.jpg)
