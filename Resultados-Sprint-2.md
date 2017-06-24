## 1. Relato da _Sprint_

<p align="justify">&emsp;&emsp;Ao longo da <i>Sprint</i> 2 a equipe de GPP percebeu que um erro estava sendo cometido ao longo de todas as <i>sprints</i> realizadas. O planejamento estava sendo elaborado levando-se em conta a pontuação das dívidas técnicas, porém essas mesmas eram calculadas juntamente com o burndown, o que ocasionava em um erro de valor agregado. Infelizmente esse erro foi encontrado somente no final da <i>sprint</i> e por isso, nesse relatório o planejamento e burndown serão apresentados de maneira semelhante aos anteriores, com a ressalva de que os mesmos erros não serão cometidos novamente durante as próximas <i>sprints</i>. Outro problema que a equipe teve ao longo desta semana foi a prova da disciplina de Desenho de Software, onde todos os membros do time de GPP não estiveram disponíveis para auxiliar a equipe de MDS e ministrar suas atividades. Porém, graças à maturidade da equipe de MDS, esta conseguiu concluir suas atividades sem muitos problemas.

<p align="justify">&emsp;&emsp;Foram planejadas 4 histórias de usuário e 1 dívida técnica, sendo totalizados 23 pontos planejados e 2 de dívida técnica.</p>

<p align="justify">&emsp;&emsp;Ao decorrer da <i>Sprint</i> foram integralizadas 4 histórias de usuário, 1 dívida técnica remanescente da sprint 0, deixando 1 história de divida técnica para as próximas sprints. Com tudo, uma história foi acrescentada e implementada no meio da sprint. Sendo assim foram integralizados 13 pontos planejados, 5 de dívida passada e 8 pontos extras da história não planejada, deixando 2 pontos planejados sem integralizar.</p>

<p align="justify">&emsp;&emsp;A dívida técnica se deu pela política adotada de Gerência de Configuração, onde não é aceito um Pull Request (história de usuário) sem testes. Sendo assim, a história por mais completa que estivesse, porém sem testes, não agregou valor para a aplicação.</p>

<p align="justify">&emsp;&emsp;Um fator que impediu o sucesso total foi a percepção do erro cometido ao longo das sprints.</p>

------------

## 2. Fechamento da _Sprint_

### 2.1 Backlog da Sprint

| ID | História | Status |
|:--:| ------- | :----: |
| US23 | Eu como **desenvolvedor**, desejo **acrescentar a validação de campos para os dados**, para **que os mesmos estejam de acordo com o desejado**. | :white_check_mark: |
| US24 | Eu, como **administrador**, desejo **criar uma pergunta múltipla escolha**, para **montar um formulário**. | :white_check_mark: |
| US26 | Eu, como **administrador**, desejo **criar uma pergunta discursiva**, para **montar um formulário**. |:white_check_mark:|
| US32 | Eu, como desenvolvedor, desejo criar métodos requisição para formulário para acessar, salvar e atualizar dados em persistência global. |:x:|
| US34 | Eu, como desenvolvedor, desejo refatorar a view de coordenador, para melhorar sua usabilidade. | :x: |
| US35 | Eu, como desenvolvedor, desejo realizar testes de aceitação, para garantir que o aplicativo esteja com todas as funcionalidades corretas. | :x: |
| US36 | Eu, como **desenvolvedor**, desejo **controlar a permissão de usuário**, para **que o mesmo possa utilizar de suas funcionalidades exclusivamente**. | :white_check_mark: |
| US100 | Eu, como desenvolvedor, desejo elaborar testes na API para garantir a persistência dos dados. | :x: |


#### 2.2 Histórias Acrescentadas

| ID | História | Pontuação | Status |
|:--:| ------- | :----: | :----: |
| US10 | Eu, como **administrador**, desejo **criar um formulário**, para **poder desenvolver o questionário a respeito de diversos temas**. | 8 pts | :white_check_mark: |

### 2.3 Pontuação Final

* __Pontuação Total:__ 45 Pontos
* __Pontos Concluídos:__ 31 Pontos Concluídos
* __Pontos Não Agregados:__ 14 Pontos

------------

## 3. _Burndown Chart_

![Burndown Sprint 2](imagens/burndown-sprint-2.png)

------------

## 4. Velocity

![Velocity Sprint 2](imagens/velocity-sprint-2.png)

------------

## 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos à Melhorar |
| :--------------: | :--------------: | :----------------: |			
| Adequação às ferramentas               | Testes de Aceitação             | Demora ao início das atividades |
| Reuniões Diárias                       | Dívidas Pendentes               | Decisão do local das reuniões   |
| Capacidade técnica                     | Comunicação com o cliente       | Deixar trabalho pra reunião     |
| Dailies Presenciais                    | Problemas com o ambiente        | Pontualidade                    |
| Utilização da API                      | Wiki                            | Disponibilidade                 |
| Fidelidade ao protótipo                | Comunicação com o cliente       | Foco                            |
| PR aceito antes da reunião             | Métricas                        | Cobertura de testes             |
| Histórias importantes já implementadas | Deixar trabalho pra reunião     | Pareamento                      |
| Proatividade de MDS                    | Deploy                          | Planejamento                    |
| Integrantes dispostos a ajudar         | Disponibilidade de iPhone e Mac | Dedicação pessoal para terminar as histórias |
|                                        | GPP sem tempo na semana         |  |
|                                        | Provas de EDA e Desenho         |  |
|                                        | Ausência nas reuniões           |  |
|                                        | Conhecimento do API não disseminado |  |

------------

## 6. Quadro de Conhecimento

Houve uma atualização no quadro de conhecimento, onde foram adicionadas as tecnologias utilizadas na API. Em um primeiro momento, a equipe não viu necessidade em coloca-las no quadro, mas as histórias ficaram muito dependentes da API em certos momentos, então elas foram adicionadas nesta Sprint.

![quadro conhecimento sprint 2](https://cloud.githubusercontent.com/assets/17709034/26517167/58d00434-4269-11e7-9509-25e46fa0fd75.png)

## 7. Análise das Métricas

A planilha contendo o resultado das métricas encontra-se nesse link:
https://docs.google.com/spreadsheets/d/1KWjYuBSgxrsuUAXnqMVLkOtW6eS1aqrbrA8P-h487rM/edit?usp=drive_web

### 7.1 Acoplamento de Classes

Como apresentado na planilha, e de acordo com as margens de qualidade levantadas, a maioria das classes possui um resultado satisfatório de acoplamento de classe, com uma ressalva para a classe **AppMasterViewModel**, que está sendo a classe de maior concentraçao de funcionalidades do projeto, cujo resultado está no médio. Mesmo com essa pequena alta de acoplamento em uma das classes, o projeto ainda não necessita de uma atividade voltada para refatoração do mesmo.

### 7.2 Linhas de Código

A quantidade de linhas de código nessa sprint também teve um resultado satisfatório, com ressalva para o método **AppMasterViewModel()**, que é o construtor da classe **AppMasterViewModel**. Como este método eh responsável por receber informações de outras classes, ele possui um maior número de linhas que estão sendo efetivamente executadas.

### 7.3 Complexidade Ciclomática

A complexidade ciclomática das classes em comparação à sprint anterior não apresentaram grandes variações, em consequência a isso seu resultado é satisfatório.

## 8. EVM

<p align="justify"> Por meio do EVM da Sprint 2 podemos perceber que a equipe melhorou em relação a Sprint anterior. 
Como visto nos resultados acima, a equipe mesmo não entregando a pontuação total da Sprint, gerando dívida técnica, a mesma conseguiu agregar mais pontos do que o planejado, devido à adição de uma história nova que não estava no planejamento da Sprint. Com isso, o Valor Agregado (EV), CPI e SPI estão exatamente iguais ao ideal da Sprint, visto que, somando a PP, temos o valor exatamente igual ao PC, coincidentemente.</p>

<p align="justify">Em resumo, a equipe agregou mais do que o que planejou, ou seja, entregou um valor maior ao ideal, pois agregou mais do que o planejado, independente das histórias não entregues. Em relação aos valores da Sprint, a equipe voltou a estaca zero, agregando exatamente o planejado/real.</p>

![evm s0-1](imagens/evm-sprint-2.png)

![evm s0-2](imagens/evm-sprint-2.1.png)

![ev s0](imagens/evm-pv-sprint-2.png)

![cpi s0](imagens/evm-cpi-sprint-2.png)

![cv s0](imagens/evm-cv-sprint-2.png)
