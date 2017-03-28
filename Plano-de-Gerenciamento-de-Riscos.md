# Histórico de Revisão

|    Data    | Versão |                     Descrição                     |             Autor             |
|:----------:|:------:|:-------------------------------------------------:|:-----------------------------:|
| 28/03/2017 |   1.0  |                Estrutura de Tópicos               |         Vitor Borges          |

----

# Índice

[1. Introdução](#1-introdução)

[2. Identificação dos Riscos](#2-identificação-dos-riscos)

[2.1 Categoria dos Riscos](#21-categoria-dos-riscos)

[2.1.1 Detalhamento da EAR](#211-detalhamento-da-ear)

[2.1.1.1 Técnico](#2111-técnico)

[2.1.1.2 Organizacional](#2112-organizacional)

[2.1.1.3 Gerência](#2113-gerência)

[2.1.1.4 Externo](#2114-externo)

[2.1.2 SWOT (Forças, Fraquezas, Oportunidades e Ameaças)](#swot-for%C3%A7as-fraquezas-oportunidades-e-amea%C3%A7as)

[3. Análise dos Riscos](#3-análise-dos-riscos)

[4. Definições de Probabilidades e impactos de riscos](#4-definições-de-probabilidades-e-impactos-de-riscos)

[5. Matriz de Probabilidade e Impacto](#5-matriz-de-probabilidade-e-impacto)

[6. Registro dos Riscos](#6-registro-dos-riscos)

[6.1 Riscos Negativos](#61-riscos-negativos)

[6.2 Riscos Positivos](#62-riscos-positivos)

[7. Análise e Resposta aos Riscos](#7-análise-e-resposta-aos-riscos)

[7.1 Riscos Negativos](#71-riscos-negativos)

[7.2 Riscos Positivos](#72-riscos-positivos)

----

# 1. Introdução

<p align="justify">Este documento tem como objetivo identificar e descrever as atividades de gerenciamento dos riscos e como estas serão estruturadas e executadas no decorrer do projeto. Essa abordagem se dá por necessária pois, na maioria dos projetos de Desenvolvimento de Software, os riscos são eminentes e devem ser gerenciados e controlados, a fim de garantir o sucesso dos produtos desenvolvidos e minimizar, fortemente, os percentuais de falhas e possíveis fracassos por conta de gestão.</p>

# 2. Identificação dos Riscos

<p align="justify">A identificação dos riscos é o processo pelo qual são identificados quais eventos ou condições podem afetar o projeto e onde são registradas as suas características. Como o projeto é dividido em diversas etapas, o processo de identificação de riscos é contínuo e acompanha toda a construção do produto, onde novos eventos podem ocorrer e se tornar-sem candidatos a riscos positivos e/ou negativos para o projeto.</p>

## 2.1 Categoria dos Riscos

<p align="justify">A divisão dos riscos por meio de categorias facilita a ter uma visão mais ampla dos pontos “fracos” do projeto e que devem possuir uma maior atenção dos gestores. Essa categorização é possível de ser feita utilizando a Estrutura Analítica de Riscos (EAR), a qual ilustra as categorias dos riscos e sua hierarquia.</p>

![EAR](imagens/EAR.png)


### 2.1.1 Detalhamento da EAR

#### 2.1.1.1 Técnico

* **Conhecimento da tecnologia:** relacionado curva de aprendizado na tecnologia a ser utilizada;
* **Qualidade:** relacionado ao curto período de implementação e a necessidade de entregar o projetoabstraído e elaborado;
* **Requisitos:** relacionado aos requisitos do projeto e à suas mudanças.
* **Complexidade da solução:** relacionado à aspectos de complexidade de desenvolvimento do produto e suas modificações.

#### 2.1.1.2 Organizacional

* **Disponibilidade:** grupo grande e com horários diferentes e inconstantes;
* **Compromisso:** relacionado à motivação da equipe;
* **Comunicação:** a comunicação pode ser afetada pelo risco de disponibilidade.

#### 2.1.1.3 Gerência

* **Custos:** o custo elaborado para o projeto pode ser ultrapassado;
* **Estimativas mal elaboradas:** relacionado aos impactos de falhas de estimativa realizadas no planejamento do projeto;
* **Planejamento:** planejamento e sua respectiva execução;
* **Escopo mal definido:** escopo definido erroneamente pode prometer entregáveis e não cumpri-los;
* **Controle do tempo:** relacionado aos outros riscos, o que pode comprometer o tempo estimado para o projeto.

#### 2.1.1.4 Externo

* **Greve Universitária:** ambiente instável da universidade pública.

## SWOT (Forças, Fraquezas, Oportunidades e Ameaças)

<p align="justify>">Esta técnica visa explicitar aspectos contidos em seu título, facilitando a identificação de riscos positivos e/ou negativos. A seguir, é ilustrado em forma de tabela a metodologia de identificação desses riscos relacionados aos grupos.</p>

![SWOT](imagens/SWOT.png)


# 3. Análise dos Riscos

<p align="justify">Em um Projeto de Software, os riscos podem causar grande impacto caso não sejam bem mapeados e, visto isso, qualquer tipo de risco deve ser identificado e analisado cautelosamente. Devido essa necessidade, foi definido três atributos para analisar os riscos (Probabilidade, Impacto e Interesse).</p>

<p align="justify">Relacionado às possibilidades e chances do de acontecer o risco, a probabilidade pode ser classificada em três níveis distintos: Baixa, Média e Alta.</p>

<p align="justify">Quantificando o efeito potencial sobre o risco no projeto, comumente relacionados a escopo, custo e tempo, o impacto pode ser classificado em três: Baixo, Médio e Alto.</p>

<p align="justify">Baseando-se nos dois atributos citados acima e nas chances de ocorrer, há o produto entre a Probabilidade e o Impacto, que é o Interesse. Nele é estipulado o interesse da organização em determinado risco, definidos, também, em três níveis diferentes: Baixo. Médio e Alto. O Interesse pode ser observado pela Matriz Probabilidade/Impacto, que pode ser observada  seguir:</p>

# 4. Definições de Probabilidades e impactos de riscos

A tabela abaixo define os intervalos para o peso de cada risco listado.

| Probabilidade |  Intervalo | Peso |
|:-------------:|:----------:|:----:|
|  Muito Baixa  |  1% - 20%  |   1  |
|     Baixa     |  21% - 40% |   2  |
|     Média     |  41% - 60% |   3  |
|      Alta     |  61% - 80% |   4  |
|   Muito Alta  | 81% - 100% |   5  |

# 5. Matriz de Probabilidade e Impacto

Na matriz abaixo é definido a distribuição de pesos para as atribuições de impacto e probabilidade

| Probabilidade\Impacto | Muito Baixo | Baixo | Médio | Alto | Muito Alto |
|:---------------------:|:-----------:|:-----:|:-----:|:----:|:----------:|
|      Muito Baixa      |      1      |   2   |   3   |   4  |      5     |
|         Baixa         |      2      |   4   |   6   |   8  |     10     |
|         Média         |      3      |   6   |   9   |  12  |     15     |
|          Alta         |      4      |   8   |   12  |  16  |     20     |
|       Muito Alta      |      5      |   10  |   15  |  20  |     25     |

Com base na matriz elaborada é possível definir a faixa de peso para as prioridades.

|  Prioridade |  Peso |
|:-----------:|:-----:|
| Muito Baixa |  1-5  |
|    Baixa    |  6-10 |
|    Média    | 11-15 |
|     Alta    | 16-20 |
|  Muito Alta | 21-25 |

# 6. Registro dos Riscos

## 6.1 Riscos Negativos

| Causa | ID Risco | Descrição | Impacto |
|:-----:|:--------:|:---------:|:-------:|
| Perda de membros | RN01 | Membros sairem da equipe ou trancarem a disciplina | Médio |
| Conhecimento da tecnologia | RN02 | Tecnologia nova para os membros da equipe | Alto |
| Disponibilidade de horários | RN03 | Diversos membros da equipe com muitas tarefas que comprometem a disponibilidade | Médio |
| Requisitos instáveis | RN04 | Cliente conhecedora do problema, mas não da real solução | Alto |
| Greve da Universidade | RN05 | Universidade passa por conflitos e pode ocorrer greve em momentos inesperados | Alto |
| Mudanças no escopo | RN06 | Mudanças no escopo de acordo com a necessidade do cliente ou alterações na equipe | Muito Alto |
| Atraso nas entregas | RN07 | Dificuldade nas tecnologias impossibilitar as entregas nas datas | Médio |
| Erros de estimativas | RN08 | Superestimar a capacidade da equipe em relação à tecnologias e gerência errar nas estimativas de custo e tempo | Alto |
| Dificuldade na utilização das ferramentas | RN09 | Tecnologia nova e com uma ferramenta muito pesada, o que pode vir a ser prejudicial | Baixo |
| Cliente não sabe da solução | RN10 | Cliente não sabe ao certo qual deve ser a solução implementada | Muito Alto |

## 6.2 Riscos Positivos

| Causa | ID Risco | Descrição | Impacto |
|:-----:|:--------:|:---------:|:-------:|
| Cliente conhece bem o assunto | RP01 | Facilidade de transparecer o processo para a equipe de desenvolvimento | Alto |
| Motivação da equipe | RP02 | Equipe motivada em desenvolver o sistema | Alto |
| Integração da equipe | RP03 | Equipe bem integrada sobre o tema e artefatos | Alto |
| Comunicação com o cliente | RN04 | Cliente disponível para comunicações e dúvidas | Baixo |
| Equie nivelada | RN05 | Equipe no mesmo semestre e alinhada no conhecimento | Médio |


# 7. Análise e Resposta aos Riscos

## 7.1 Riscos Negativos

| Risco | Probabilidade |   Impacto  | Prioridade | Ação |
|:-----:|:-------------:|:----------:|:----------:|:----:|
| RN01 | Baixa | Médio | Baixa | Replanejamento do escopo e tempo |
| RN02 | Alto |Alto | Alta | Mitigar - estudo controlado |
| RN03 | Muito Alto |    Médio    |  Média | Realizar encontros nos finais de semana |
| RN04 | Médio | Alto | Média | Prevenir - elicitar bem os requisitos e abstrair informações do cliente |
| RN05 | Baixa | Alto | Média | Independe |
| RN06 | Muito Alta  | Muito Alto |  Muito Alta | Replanejar o escopo, custos e tempo |
| RN07 | Média | Médio | Baixo | Paralelizar as dívidas técnicas com o que deve ser implementado |
| RN08 | Alto | Alto | Alta | Refazer e analisar o cronograma ou renegociar escopo |
| RN09 | Médio | Baixo | Baixo | Mitigar - estudo controlado |
| RN10 | Muito Alto | Muito Alto | Muito Alta | Propor soluções ou criar oportunidades de solução nas fases de elicitação |

## 7.2 Riscos Posistivos

| Risco | Probabilidade | Impacto | Prioridade |               Ação               |
|:-----:|:-------------:|:-------:|:----------:|:--------------------------------:|
| RP01 | Alto | Alto | Alta | Explorar - extrair o máximo de informações |
| RP02 | Alto | Alto | Alta | Manter - continuar motivando |
| RP03 | Alto | Baixo | Médio | Explorar - retirar dúvidas assim que surgirem |
| RP04 | Alto | Médio | Média | Manter - transmitir conhecimento à todos |