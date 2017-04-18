### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 29/03/2017 | 1.0 | Elaboração Inicial | Thiago |
| 30/03/2017 | 1.1 | GQM Objetivo 1 | Thiago |
| 31/03/2017 | 1.2 | GQM Objetivo 2 | Thiago |
| 10/04/2017 | 1.3 | Preenchimento dos quadros de métrica do Objetivo 1 | Thiago |
| 18/04/2017 | 1.4 | Melhoria do Objetivo 1 e explicação dos dois objetivos | Vitor |

# 1. Introdução

<p align="justify">Para identificar os padrões de qualidade de um projeto, deve-se gerenciar a qualidade em geral, seja ela em entregas ao longo das atividades previstas ou nos artefatos confeccionados. Deve-se ter orientações sobre o gerenciamento da qualidade no projeto, seja ela relacionado ao produto ou ao processo. Para isso, várias técnicas e ferramentas são utilizadas em projetos com objetivos distintos, mas sempre visando manter a qualidade do mesmo, sempre de acordo com o cronograma e mitigando os riscos iminentes.</p>

# 2. Controle de Qualidade

<p align="justify">As estratégias a seguir foram escolhidas pela equipe de gerência a fim de garantir uma a qualidade do projeto em geral, tanto no nível mais baixo, no código, quanto nos níveis de abstração mais altos.</p>

## 2.1 Inspeção/Validação dos Artefatos

<p align="justify">Para garantir o propósito real dos artefatos e sua qualidade, a equipe de gerência junto aos <i>coachs</i>, deve supervisionar, verificar e validar os artefatos produzidos, utilizando feedbacks a curto prazo e, se possível, a técnica de <i>Peer Review</i>, onde os documentos a serem produzidos sejam encarregados por duas ou mais pessoas, além de ser revisado.</p>

## 2.2 Métricas de código

<p align="justify">A fim de quantificar dados referentes ao projeto e ajudar nas tomadas de decisão no que se refere ao mesmo, as métricas auxiliam a equipe em vários aspectos, inclusive relacionada ao aperfeiçoamento do processo e melhorar a gerência, além de melhorias relacionadas a manutenibilidade e boas práticas de programação.</p>

# 3. Ferramentas

<p align="justify">A ferramenta utilizada para a coleta de cada métrica que será mencionada posteriormente está embutida no próprio Visual Studio Community, a fim de garantir a qualidade do <i>software</i> desde as implementações iniciais até a entrega final do produto de <i>software</i>.</p>

# 4. GQM

<p align="justify">Goal Question Metric (GQM) é um paradigma desenvolvido por Basili e Weiss como uma técnica que visa identificar métricas significativas para qualquer parte do processo de software. O GQM levanta como necessidades o estabelecimento de um objetivo de medição explícita, definição de questões que devem ser respondidas para atingir o objetivo e identificação de métricas bem formuladas.
</p>

<p align="justify">O GQM consiste em uma abordagem sistemática orientada a metas, atribuída em contextos de desenvolvimento de software para gerar um processo adequado e  aplicável de medições e análises. É uma abordagem top-down (de cima para baixo), onde inicialmente é definido metas organizacionais de medições (Nível Conceitual), seguido de questões relevantes para a busca da solução das metas (Nível Operacional), e por fim pela definição das métricas que irão satisfazer as questões levantadas (Nível Quantitativo)</p>

<p align="justify">O uso dessa abordagem sistemática implica em benefícios como o compreendimento e acompanhamento geral dos processos de software, inserção de novas tecnologias de software no uso cotidiano dos integrantes dos projetos e a avaliação do andamento das atividades realizadas.</p>

## 4.1 Objetivos Estratégicos

### O.1 - Qualidade do Código
<p align="justify">Analizar a qualidade do código nesse projeto - não mais importante do que em outros projeto - é uma métrica essencial por se tratar de um projeto a ser desenvolvido no semestre e continuado por pessoas, talvez, diferentes das que iniciaram o mesmo. Com isso, a garantia de um código de qualidade e auto explicativo permite que os desenvolvedores que irão fazer melhorias no projeto possam entender o que foi implementado a fim de garantir que a manutenibilidade seja facilitada.</p>

| **Analisar** | **Com o propósito de** | **Com respeito** | **Sobre o ponto de vista** | **Contexto** |
|:------:|:----------------:|:----------:|:--------------------:|:------:|
| O produto de software | Melhorar | Qualidade do código | Membros do projeto | Fórum de Coordenadores - DEG |

|Foco da Qualidade|Fatores de Variação|
|---------------|-----------------|
| **Q1.** O código pode ser entendido por toda a equipe de desenvolvimento?<br/> **Q2.** O produto a ser desenvolvido é confiável? | **Padrão de Projeto:** Mantém o entendimento do código nivelado entre a equipe e evita refatoração do mesmo<br/> **Configuração:** Mantém a integridade do código<br/> |
| **Hipóteses de Baseline** | **Impacto na Hipótese de Baselines** |
| **Q1.** Manter as boas práticas de programação entre equipe de desenvolvimento, além de aplicar a folha de estilo </br> **Q1.** Casos de Uso e respectivos casos de teste estando de acordo com o proposto no documento de especificação. |  **Padrão de Projeto:** Um Padrão de Projeto ruim ocasiona retrabalho, desperdício e aumento de custos</br> **Configuração:** Propagação de códigos possivelmente errados e não corrigidos no momento correto. |

#### (G) Objetivo

<p align="justify">Analisar o produto de software com o propósito de melhorar com respeito a qualidade do código sobre o ponto de vista dos membros do projeto no contexto do Fórum de Coordenadores DEG.<p/>

#### (Q) Questões

|  **ID**  | **Questão**                       |
|------|-------------------------------|
| O1Q1 | O código apresenta um bom índice de manutenibilidade/confiabilidade? |
| O1Q2 | O código apresenta boas práticas de programação? |


#### (M) Métricas
<b> O1Q1M1 - Índice de Manutenibilidade</b>

| **Objetivo da Medição** | Calcula um valor de índice que representa a facilidade relativa de manter o código |
|---|---|
| **Fórmula** | Não se Aplica |
| **Escala da Medição** | Ordinal (0 a 100)|
| **Coleta** | **Responsável​:** Lucas Rufino<br/> **Periodicidade ou Evento​:** Ao fim de cada iteração<br/> **Procedimentos​:** Rodar a ferramenta de análise do Visual Studio e analisar o dado<br/> **Armazenamento:** ​Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. |
| **Análise** | Utilizar o valor obtido e aferir seu indíce de manutenibilidade<br />Onde:<br/>  - 0 a 9: Pouca manutenibilidade <br/> - 10 a 19: Sustentável moderadamente  <br/> - 20 a 100: Boa manutenibilidade |
| **Meta** |  **Limites de Especificação:** <br/>**- Inferior:​** <br/> **- Superior:** ​<br/>**Limites de Controle:**<br/>**- Inferior:** ​<br/>**-  Superior:** ​ |

<b> O1Q1M2 - Complexidade Ciclomática</b>

| **Objetivo da Medição** | Medir a complexidade estrutural do código e a facilidade de mante-lo |
|---|---|
| **Fórmula** | M = E - N + (2 x P)<br/> Onde:<br/>M – complexidade ciclomática<br/>E – quantidade de setas<br/>N – quantidade de nós<br/>P – quantidade de componentes conectados|
| **Escala da Medição** | Ordinal |
| **Coleta** | **Responsável​:** Lucas Rufino<br/> **Periodicidade ou Evento​:** Ao fim de cada iteração<br/> **Procedimentos​:** Rodar a ferramenta de análise do Visual Studio, onde o mesmo faz o cálculo de acordo com a fórmula<br/> **Armazenamento:** ​Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. |
| **Análise** | Obter o resultado dado pelo VS, onde um software que tem esse valor alto, exige mais testes para obter uma boa cobertura de código e será menor sustentável |
| **Meta** |  **Limites de Especificação:** <br/>**- Inferior:​** <br/> **- Superior:** ​<br/>**Limites de Controle:**<br/>**- Inferior:** ​<br/>**-  Superior:** ​ |

<b> O1Q1M3 - Acoplamento de Classe</b>

| **Objetivo da Medição** | Identificar os elementos que possam impactar na qualidade e na manutenibilidade do código |
|---|---|
| **Fórmula** | Não se Aplica |
| **Escala da Medição** | Ordinal |
| **Coleta** | **Responsável​:** Lucas Rufino<br/> **Periodicidade ou Evento​:** Ao fim de cada iteração<br/> **Procedimentos​:** Rodar a ferramenta de análise do Visual Studio e analisar o dado<br/> **Armazenamento:** ​Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. |
| **Análise** | Obter o resultado dado pelo VS e, através dele, aferir o design do software, onde uma quantidade muito grande pode indicar que um tipo ou um método estão tentando fazer muito trabalho e deve ser dividida |
| **Meta** |  **Limites de Especificação:** <br/>**- Inferior:​** <br/> **- Superior:** ​<br/>**Limites de Controle:**<br/>**- Inferior:** ​<br/>**-  Superior:** ​ |

<b> O1Q2M2 - Linhas de Código</b>

| **Objetivo da Medição** | Indicar o número aproximado de linhas no código e, consequentemente, atomicidade dos métodos |
|---|---|
| **Fórmula** | Não se aplica |
| **Escala da Medição** | Ordinal |
| **Coleta** | **Responsável​:** Lucas Rufino<br/> **Periodicidade ou Evento​:** Ao fim de cada iteração<br/> **Procedimentos​:** Rodar a ferramenta de análise do Visual Studio e analisar o dado<br/> **Armazenamento:** ​Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. |
| **Análise** | O número gerado pelo VS onde uma quantidade muito grande pode indicar que um tipo ou um método estão tentando fazer mais trabalho que o adequado, não sendo atômico |
| **Meta** |  **Limites de Especificação:** <br/>**- Inferior:​** <br/> **- Superior:** ​<br/>**Limites de Controle:**<br/>**- Inferior:** ​<br/>**-  Superior:** ​ |

<b> O1Q2M2 - Cobertura de teste</b>

| **Objetivo da Medição** | Indicar a porcentagem de linhas de código que estão cobertas pela por testes. |
|---|---|
| **Fórmula** | CT = (M/N) * 100 </br> Onde: </br> N - Número de Linhas Totais </br> M - Número de Linhas Testadas </br> |
| **Escala da Medição** | Ordinal |
| **Coleta** | **Responsável​:** Lucas Rufino <br/> **Periodicidade ou Evento​:** Ao fim de cada iteração<br/> **Procedimentos​:** Rodar a ferramenta de análise do Visual Studio e analisar o dado<br/> **Armazenamento:** ​Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. |
| **Análise** | O número gerado pelo VS onde uma porcentagem baixa indica que o código não está sendo testado da maneira correta. |
| **Meta** |  **Limites de Especificação:** <br/>**- Inferior:​** <br/> **- Superior:** ​<br/>**Limites de Controle:**<br/>**- Inferior:** ​<br/>**-  Superior:** ​ |

### O.2 - Satisfação do Cliente
<p align="justify">Por se tratar de um contexto real e em um abiente como a Universidade de Brasília, que possui diversos sistemas legados e que não estão nos padrões de qualidade aceitaveis, a equipe deve se atentar em entregar um software com a melhor qualidade possível, para que o cliente fique satisfeito com o que foi solicitado.</p>

|Analisar|Com o propósito de|Com respeito|Sobre o ponto de vista|Contexto|
|:---:|:---:|:---:|:---:|:---:|
| O produto de software | Entender | A satisfação | Do cliente | Fórum de Coordenadores - DEG |

|**Foco da Qualidade**|**Fatores de Variação**|
|---------------|-----------------|
| <p> **Q1.** A funcionalidade está sendo entregue na data prevista?</p>   <p> **Q2.** Qual o valor real do software entregue?</p> <p>**Q3.** Qual o nível de agrado da cliente em relação ao software?</p>| <p> **Prazo:​** É um fator determinante que implica diretamente com as datas em que o software vai agregar valor ao clente.</p> <p> **Motivação:** ​A motivação da equipe implica diretamente na qualidade do código. Além disso, a motivação da cliente em cooperar com a equipe de gerencia/desenvolvimento facilita todo o processo</p> <p>**Planejamento:** ​Priorização das partes do software que vão agregar mais valor ao cliente, dentro do tempo previsto e com seu devido custo |
| **Hipóteses de Baseline** | **Impacto na Hipótese de Baselines** |
| <p> **Q1.** ​É esperado que ao menos 75% das funcionalidades sejam entregues dentro do prazo que foi estimado.</p>   <p> **Q2.** É esperado que o Valor Real esteja dentro do valor previsto no planejamento.</p> <p> **Q3.** Espera-se que o indice de satisfação do cliente seja no mínimo "Satisfeito"</p>| <p> **Prazo:** ​Atrasos na entrega das funcionalidades ocasiona em um menor valor agregado ao cliente e aumento de custos.</p> <p> **Motivação:​** Baixa motivação por parte da equipe de desenvolvimento ocasiona em um código mal elaborado e com atrasos, e por parte do cliente, insatisfação em relação ao trabalho feito e pouca colaboração.</p> <p> **Planejamento:​** Um mau planejamento do projeto traz à tona todos os riscos previstos, aumentando a probabilidade de falha do mesmo.</p>

#### (G) Objetivo

<p align="justify">Analisar o produto de software com o propósito de entender a satisfação sobre o ponto de vista do cliente no contexto do Fórum de Coordenadores DEG<p/>

#### (Q) Questões

|  ID  | Questão                       |
|------|-------------------------------|
| O2Q1 | Qual a percepção do cliente em relação ao software entregue, levando em conta os prazos? |

#### (M) Métricas

<b> O2Q1M1 - Taxa de Cumprimento do Caso de Uso</b>

| **Objetivo da Medição** | Obter conhecimento sobre a taxa de entrega dos Casos de Uso |
|---|---|
| **Fórmula** | (VA do Caso de Uso na Iteração / VE do Caso de Uso na Iteração) * 100 |
| **Escala da Medição** | Absoluta |
| **Coleta** | **Responsável​:** Lucas Rufino<br/> **Periodicidade ou Evento​:** Ao fim de cada iteração<br/> **Procedimentos​:** Calcular o Valor Agregado e o Valor Estimado<br/> **Armazenamento:** ​Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. |
| **Análise** | **Responsável​:** Thiago Moreira <br/> **Procedimentos​:** Calcular a taxa de cumprimento de acordo com a fórmula |
| **Meta** | **Limites de Especificação:** <br/>**- Inferior:​** 90%<br/> **- Superior:** ​100%<br/>**Limites de Controle:**<br/>**- Inferior:** ​60%<br/>**-  Superior:** ​NA |

<b> O2Q1M2 - Satisfação do Cliente</b>

| **Objetivo da Medição** | Saber como o cliente avalia o produto de software entregue |
|---|---|
| **Fórmula** | Não se Aplica |
| **Escala da Medição** | Ordinal (Insatisfeito / Pouco Satisfeito / Satisfeito / Bem Satisfeito / Extremamente Satisfeito) |
| **Coleta** | **Responsável​:** Cliente<br/> **Periodicidade ou Evento​:** Na reunião de avaliação da sprint<br/> **Procedimentos​:** Solicitando a resposta por meio de um questionário, com questões definidas<br/> **Armazenamento:** ​Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. |
| **Análise** | **Responsável​:** Lucas Rufino <br/> **Procedimentos​:** Analisar dados preenchidos no questionário, e avaliar quais questões tiveram menor e maior satisfação, a fim de saber quais quesitos do software estão mais fracos e quais estão mais fortes em relação à percepção do cliente. |
| **Meta** | **Limites de Especificação:** <br/>**- Inferior:​** Satisfeito<br/> **- Superior:** ​NA<br/>**Limites de Controle:**<br/>**- Inferior:** ​NA<br/>**-  Superior:** ​Pouco Satisfeito |



