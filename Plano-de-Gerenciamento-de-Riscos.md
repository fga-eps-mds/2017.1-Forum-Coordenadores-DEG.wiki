# Histórico de Revisão

|    Data    | Versão |                     Descrição                     |             Autor             |
|:----------:|:------:|:-------------------------------------------------:|:-----------------------------:|
| 28/03/2017 | 1.0 | Estrutura de Tópicos |         Vitor Borges          |
| 01/04/2017 | 1.1 | Aplicar modificações propostas pelo monitor |         Vitor Borges          |
| 10/04/2017 | 1.2 | Modularizar e execução do plano | Vitor Borges |

----

# Índice

> [1. Introdução](#1-introdução)

> [2. Identificação dos Riscos](#2-identificação-dos-riscos)

>> [2.1. Categoria dos Riscos](#21-categoria-dos-riscos)

>>> [2.1.1. Estrutura Analítica de Riscos](#211-estrutura-analítica-de-riscos)

>> [2.2. SWOT (Forças, Fraquezas, Oportunidades e Ameaças)](#22-swot-for%C3%A7as-fraquezas-oportunidades-e-amea%C3%A7as)

> [3. Análise dos Riscos](#3-análise-dos-riscos)

> [4. Definições de Probabilidades e impactos de riscos](#4-definições-de-probabilidades-e-impactos-de-riscos)

> [5. Matriz de Probabilidade e Impacto](#5-matriz-de-probabilidade-e-impacto)

> [6. Bibliografia](#6-bibliografia)

----

# 1. Introdução

<p align="justify">Este documento tem como objetivo identificar e descrever as atividades de gerenciamento dos riscos e como estas serão estruturadas e executadas no decorrer do projeto. Essa abordagem se dá por necessária pois, na maioria dos projetos de Desenvolvimento de Software, os riscos são eminentes e devem ser gerenciados e controlados, a fim de garantir o sucesso dos produtos desenvolvidos e minimizar, fortemente, os percentuais de falhas e possíveis fracassos por conta de gestão.</p>

# 2. Identificação dos Riscos

<p align="justify">A identificação dos riscos é o processo pelo qual são identificados quais eventos ou condições podem afetar o projeto e onde são registradas as suas características. Segundo o PMI (2013), o risco é um evento ou condição incerta que se ocorrer poderá impactar o projeto de maneira positiva ou negativa nos objetos do projeto, tais como custo, tempo, prazo e qualidade.</p>
<p align="justify">Como o projeto é dividido em diversas etapas, o processo de identificação de riscos é contínuo e acompanha toda a construção do produto, onde novos eventos podem ocorrer e se tornar-sem candidatos a riscos positivos e/ou negativos para o projeto.</p>

## 2.1. Categoria dos Riscos

<p align="justify">A divisão dos riscos por meio de categorias facilita a ter uma visão mais ampla dos pontos “fracos” do projeto e que devem possuir uma maior atenção dos gestores. Essa categorização é possível de ser feita utilizando a Estrutura Analítica de Riscos (EAR), a qual ilustra as categorias dos riscos e sua hierarquia. É possível também abstrair uma categorização dos riscos aplicando a técnica FOFA (Forças, Oportunidades, Fraquezas e Ameaças) ou SWOT em inglês, explicadas a seguir.</p>

## 2.1.1. Estrutura Analítica de Riscos

<p align="justify">Segundo Hillsson (2002) e Gusmão (2007), a melhor maneira de auxiliar a compreensão, gerenciamento e comunicação de riscos dentro de projetos é representar as informações referentes aos riscos de maneira estruturada, sistemática e explícita. Com isso, tem-se o diagrama EAR, ou RBS (Risk Breakdown Structure), que visa auxiliar os gerentes de projetos a realizar a identificação e comunicação dos riscos de maneira mais clara e objetiva.</p>

## 2.1.2. SWOT (Forças, Fraquezas, Oportunidades e Ameaças)

<p align="justify>">A técnica SWOT ou FOFA é amplamente utilizada para fazer uma análise de ambiente, utilizada como base para a gestão e planejamento estratégico de uma empresa. Esta técnica visa explicitar aspectos contidos em seu título, facilitando a identificação de riscos positivos e/ou negativos.</p>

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


# 6. Bibliografia

* [Análise SWOT ou FOFA](https://pt.wikipedia.org/wiki/An%C3%A1lise_SWOT)

* [Análise SWOT - Conceito e Aplicação](http://www.portal-administracao.com/2014/01/analise-swot-conceito-e-aplicacao.html)

* [EAR - Estrutura Analítica de Riscos ](http://www.gp4us.com.br/ear-estrutura-analitica-de-riscos/)

* GUSMÃO, C. M. G.; MOURA, H. P. PRIME Multiple Project Risk Management Tool. 2007 2nd IEEE/IFIP International Workshop on Business-Driven IT Management. 2007

* HILLSON, D. The risk breakdown structure (RBS) as an aid to effective risk management. Fifth European Project Management Conference. Cannes. 2002