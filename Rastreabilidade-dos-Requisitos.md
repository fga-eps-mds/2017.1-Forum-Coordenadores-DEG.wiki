**Histórico de Versão**

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 28/03/2017 | 1.0 | Definição do Template | Vitor Borges |
| 18/04/2017 | 1.1 | Rastreabilidade Vertical | Lucas Rufino |

----

----

# 1. Introdução
<p align="justify">Dentro da Engenharia de Software e elaboração de um projeto, um elemento primordial para o sucesso é a Engenharia de Requisitos. Nessa área, é preciso ter maturidade o suficiente para gerenciar e manter a rastreabilidade e dependências do mesmo, onde, se feita da maneira correta, acarreta positivamente o projeto no que diz respeito à qualidade e confiabilidade.</p>
<p align="justify">O requisito é rastreável se em qualquer ponto do projeto ou produto seja capaz de saber, facilmente, qual foi o requisito que derivou aquela necessidade e quais são os itens de rastreabilidade que garantem essa conexão.</p>

# 2. Objetivo
<p align="justify">No mundo do desenvolvimento de software, a rastreabilidade dos requisitos é considerada um fator de qualidade dos produtos. Com isso, a rastreabilidade objetiva manter a qualidade do sistema, a fim de manter claro, independente das modificações nos diferentes níveis, de onde surgiu o problema e em que parte do produto será impactado pelas mudanças a serem realizadas.</p>

# 3. Rastreabilidade
<p align="justify">Com as mudanças no projeto é necessário ter uma visão de origem e derivados,para assim ter o conhecimento de quais outros requisitos serão afetados por essa mudança.Para o correto gerenciamento dos requisitos deve-se atribuir uma via de mão dupla paraas dependências dos requisitos, assim obtendo a visão de produtos gerados e requisitosprecursores. De acordo com Di Thommazo e MalimpensaZisman existem dois tipos de rastreabilidade: </p>

 * Horizontal: quando o relacionamento entre os requisitos acontece entre diferentes artefatos. Nesse caso, acompanhase como o requisito foi definido no DR, como ele passou para a modelagem, depois para o código fonte e chegou até a atividade de testes.

* Vertical: quando os requisitos são analisados em um mesmo artefato, como por exemplo o DR. Analisando-se os
RFs desse artefato, é possível identificar o relacionamento entre eles e, a partir desta informação, gerar a RTM.

<p align="justify">Para nosso projeto, realizamos a rastreabilidade vertical, que pode ser visto abaixo. O ponto de origem é a necessidade, representada pela célula maior, onde suas ramificações primárias são os nossos recursos, que dão origem aos requisitos, representados pelas linhas sem borda.</p>

## 3.1. Rastreabilidade Vertical
[![](imagens/necessidade-1.png)](imagens/necessidade-1.png)
[![](imagens/necessidade-2.png)](imagens/necessidade-2.png)

# 4. Referências Bibliográficas
* Geração Automática da Matriz de Rastreabilidade de
Requisitos com suporte de Visualização, André Di Thommazo, Gabriel Malimpensa Thiago Ribeiro de Oliveira Guilherme Olivatto, Instituto Federal de São Paulo IFSP
São Paulo, Brazil, 2013.
