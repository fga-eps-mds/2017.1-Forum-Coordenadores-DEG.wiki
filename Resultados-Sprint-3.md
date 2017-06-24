## 1. Relato da _Sprint_

<p align="justify">&emsp;&emsp;De uma forma geral, a <i>Sprint</i> 3 foi realizada com êxito. No decorrer da <i>Sprint</i>, viu-se que duas das histórias da mesma não poderiam ser finalizadas, visto que dependia da realização de uma outra história pertencente à mesma Sprint, e por isso precisou de um replanejamento. Essa dependência foi por conta da dificuldade que a equipe teve, desde a Release 1, de realizar testes de aceitação, o que foi sanado nessa Sprint 3. </p>
<p align="justify">&emsp;&emsp;Apesar disso, a equipe conseguiu concluir as demais histórias planejadas, e também as histórias adicionadas para a Sprint, e diminuir bastante a dívida técnica que a equipe acumulou por conta dos erros cometidos e já explicados em outras Sprints.</p>
<p align="justify">&emsp;&emsp;A dificuldade em concluir 100% do planejado se deve ao fato de que a dívida de testes de aceitação impediu que a equipe pudesse finalizar as dívidas das histórias que não foram concluidas, visto que o que faltava das mesmas era o próprio teste de aceitação.</p>

------------

## 2. Fechamento da _Sprint_

### 2.1 Backlog da Sprint

| ID | História | Status | Pontos |
|:--:| ------- | :----: |:----:|
| US08 | Eu, como **administrador**, desejo remover fórum para cancelar possível fórum. | :x: | 3 |
| US05 | Eu, como **administrador**, desejo visualizar um usuário do sistema para ter acesso às informações detalhadas do mesmo. | :x: | 3 |
| US100 | Eu, como **desenvolvedor**, desejo elaborar testes na API para garantir a persistência dos dados. | :white_check_mark: | 5 |
| US34 | Eu, como **desenvolvedor**, desejo **refatorar a view de coordenador**, para **melhorar sua usabilidade**. | :white_check_mark: | 1 |
| US32 | Eu, como **desenvolvedor**, desejo criar métodos requisição para formulário para acessar, salvar e atualizar dados em persistência global. | :white_check_mark: | 3 |
| US35 | Eu, como **desenvolvedor**, desejo realizar testes de aceitação, para garantir que o aplicativo esteja com todas as funcionalidades corretas. | :white_check_mark: | 5 |
| US38 | Eu como **desenvolvedor**, desejo refatorar os testes de validar os campos de cadastro de usuário para garantir a qualidade do código. | :white_check_mark: | 1 |
| US02| Eu, como **administrador**, desejo editar usuários para atualizar e corrigir dados dos coordenadores e administradores. | :white_check_mark: | 5 |

### 2.2 Dívidas Técnicas Quitadas
| ID | História | Status | Pontos |
|:--:| ------- | :----: |:----:|
| US28 | Eu como coordenador, desejo visualizar uma tela inicial com as principais informações para usufruir de todos os recursos da aplicação. | :white_check_mark: | 2 |

### 2.3 Pontuação Final

* __Pontuação Total:__ 5 Pontos Planejados + 23 Dívida Técnica = 28 Pontos
* __Pontos Concluídos:__ 22 Pontos

------------

## 3. _Burndown Chart_

![Burndown Sprint 3](imagens/burndownn-sprint-3.png)

------------

## 4. Velocity

![Velocity Sprint 3](imagens/velocity-sprint-3.png)

------------

## 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos à Melhorar |
| :--------------: | :--------------: | :----------------: |
| Proatividade de MDS | Deixar trabalho pra reunião | Teste de aceitação |
| Fidelidade ao protótipo | Pontualidade | Dívidas pendentes |
| Integrantes dispostos a ajudar | Disponibilidade | Wiki ********* |
| Início das atividades	| Cobertura de testes | Métricas |
| Decisão do local das reuniões | Conhecimento | Deploy |
| Viabilidade do Teste de aceitação | Pareamento | Disponibilidade de iPhone |
| API Testada | Planejamento | Problemas com o ambiente |
| Comunicação da equipe | PR aceito antes da reunião | Conhecimento não disseminado |
| | Reuniões Diárias | Foco |
| | Capacidade técnica | Priorização das histórias |
| | Comunicação com o cliente | Daily |
| | GPP sem tempo na semana | Papel de PO |
| | Ausência nas reuniões | Demora para aceitar os PR |
| | Comunicação de notícias importantes | Kanban |
| | Teste Unitário | Licença |
| | Participação de membros em gpp | Demora para atualizar Planejamento e Resultados da Wiki |
| | Papel de Scrum na daily | Inserir data de conclusão nas tasks e fazer tasks testáveis |		
------------

## 6. Quadro de Conhecimento

![quadro conhecimento sprint 3](https://cloud.githubusercontent.com/assets/17709034/26565044/1dcd25ae-44be-11e7-8f0d-cb7d6e45419b.png)

## 7. Análise das Métricas

A planilha contendo o resultado das métricas encontra-se nesse link:
https://docs.google.com/spreadsheets/d/1KWjYuBSgxrsuUAXnqMVLkOtW6eS1aqrbrA8P-h487rM/edit?usp=drive_web

### 7.1 Acoplamento de Classes

Como apresentado na planilha, e de acordo com as margens de qualidade levantadas, a maioria das classes possui um resultado satisfatório de acoplamento de classe, com uma ressalva para as classes **AppMasterViewModel** e **UsersPageViewModel**. A classe **UsersPageViewModel**, assim como a **AppMasterViewModel**, é onde está concentrado a maior quantidade de funcionalidades feitas nessa sprint, e, durante esse primeiro momento as funcionalidades voltadas para **usuários** deverão se manter nessa classe, porém esta será separada em outras duas classes, uma voltada exclusivamente para **administradores** e outra voltada exclusivamente para **coordenadores**.

### 7.2 Linhas de Código

A quantidade de linhas de código nessa sprint também teve um resultado satisfatório, com ressalva ainda para o método AppMasterViewModel(), que é o construtor da classe AppMasterViewModel.

### 7.3 Complexidade Ciclomática

A complexidade ciclomática das classes em comparação à sprint anterior não apresentaram grandes variações, em consequência a isso seu resultado é satisfatório.

## 8. EVM

<p align="justify"> Por meio do EVM da Sprint 3 podemos perceber que a equipe melhorou em relação a Sprint anterior. 
Como visto nos resultados acima, muito mais valor planejado do que o que foi realmente planejado. Isso se deu ao entendimento da equipe em relação à Planejamento de Sprint e a queima de pontos de dívidas técnicas de histórias planejadas. Com isso, o Valor Agregado (EV), CPI e SPI estão maiores do que a Sprint anterior, porém, como ainda restam pontos para serem queimados de dívida técnica, não foi possível atingir valores positivos na variação de custos.</p>

<p align="justify">Em resumo, a equipe agregou mais do que o que planejou, ou seja, entregou um valor maior ao ideal, pois agregou mais do que o planejado. Em relação à release, a equipe mesmo agregando mais em relação à Sprint anterior, ainda continua com uma variação dos custos negativos.</p>

![evm s3](imagens/evm-sprint-3.png)

![evm s3-1](imagens/evm-sprint-3.1.png)

![ev s3](imagens/evm-pv-sprint-3.png)

![cpi s3](imagens/evm-cpi-sprint-3.png)

![cv s3](imagens/evm-cv-sprint-3.png)
