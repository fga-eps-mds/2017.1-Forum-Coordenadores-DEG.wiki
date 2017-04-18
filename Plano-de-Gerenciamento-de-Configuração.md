## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 20/03/2017 | 1.0 | Criação da versão inicial do documento | Vitor |
| 10/04/2017 | 1.1 | Adição de métricas | Thiago |

## Sumário

# 1. Introdução
<p align="justify">
Este documento visa implantar o Plano de Gerência e Configuração de Software do projeto em questão. A Gerência e Configuração é responsável por definir as tecnologias utilizadas, a versão das ferramentas, o versionamento e metodologia de controle de código a ser realizado dentro do escopo do projeto, bem como definir um ambiente mais confiável para todos os integrantes da equipe de desenvolvimento, reduzindo possíveis erros.    
Este documento visa apresentar as ferramentas para a configuração do projeto, o modo de utiliazação das mesmas e as políticas adotadas pelas equipes.
</p>

<!--Colocar uma imagem mostrando o fluxo de atividades-->

# 2. Conceitos aplicados

## 2.1 Versionamento
<p align="justify">
O versionamento é uma prática de desenvolvimento que possibilita a criação de versões estáveis no decorrer da construção do software. Esse modelo é aplicado em praticamente todas as empresas e é essencial para a construção de um sistema de qualidade. Com ele é possível ter o controle de versões estáveis do código sem que afete o uso do mesmo por parte do usuário final, onde o mesmo só tem acesso às versões as quais foram aceitas pela equipe de desenvolvimento como sendo estáveis e confiáveis para serem entregues como produto final.  
</p>

## 2.2 Integração Contínua
<p align="justify">
A Integração Contínua (IC) é uma prática de desenvolvimento de software onde os membros do time integram seu trabalho frequentemente, usualmente cada pessoa integra pelo menos uma vez no dia - até diversas em um dia. Cada integração é verificada por uma buld automatizada (incluindo testes) para verificar erros de integração o mais cedo possível. Muitos times acham que essa abordagem reduz significativamente os riscos e problemas das integrações e permite aos times de desenvolvimento a desenvolver softwares coesos e corretos mais rapidamente.   
</p>

A prática da Integração Contínua visa dois principais objetivos:
* Minimizar a duração e o esforço da equipe necessária em cada episódio de integração;
* Permitir a entrega de uma versão estável e confiável de nos períodos de entregas.

No escopo do projeto a Integração Contínua será realizada através da ferramenta [AppVeyor](https://www.appveyor.com/), que possui uma integração nativa com ferramentas da _Microsoft_, como o _Visual Studio_, em seu sistema acessado remotamente. Essa ferramenta foi escolhida por não necessitar um _setup_ de ambiente, prover entrega contínua com _build_, teste e _deploy_, e possuir um plano de graça para projetos _Open Source_.

## 2.3 Controle de Qualidade do Código
<p align="justify">
Esse modelo possibilita a análise do código e consequentemente a extração de métricas sobre o mesmo. As métricas extraídas serão utilizadas para melhorar o desenvolvimento do código e permitir que o mesmo seja mais facilmente entendido e mantido nos próximos anos.<br />
No contexto do projeto, a ferramenta utilizada para coleta de métricas será o próprio Visual Studio Community 2017, onde as métricas serão explicadas detalhadamente no quadro abaixo:
</p>

| Métrica | Propósito |
|:--:|:--|
| Índice de Manutenibilidade | Calcula um valor de índice que representa a facilidade relativa de manter o código |
| Complexidade Ciclomática | Medir a complexidade estrutural do código e a facilidade de manutenção |
| Acoplamento de Classe | Identificar os elementos que possam impactar na qualidade e na manutenibilidade do código, relacionados ao acoplamento |
| Tamanho da Hierarquia | Indicar a profundidade da herança das classes do projeto |
| Linhas de Código | Indicar o número aproximado de linhas no código e, consequentemente, atomicidade dos métodos |

# 3. Ferramentas

## 3.1 Git e GitHub
Será utilizado o [Git](https://git-scm.com/) como ferramenta de versionamento e o [GitHub](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG) como plataforma Web Hosting para armazenamento do código do projeto.

## 3.2 AppVeyor
Será utilizado o [AppVeyor](https://www.appveyor.com/) como ferramenta de integração contínua.

## 4. Políticas adotadas e utilização

### 4.1 Política de Remotos
A equipe escolheu por tralhar com a criação de Forks derivados do repositório [oficial](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG), que funcionará da seguinte maneira:
* Cada integrante da equipe trabalhará em seu respectivo remoto/fork;
* As alterações feitas serão commitadas e submetidas aos remotos em questão;
* Para aplicar as alterações feitas que devem ser adicionadas à branch "Master" será por meio de solicitação de "Merge Requests";
* As solicitações de merge só serão aceitas se as mesmas estiverem atualizadas em relação à master do repositório oficial - política de rebase.

### 4.2 Política de branches   
<p align="justify">
A equipe trabalhará com 2 branches específicas: A "master" e a "development". A master será responsável por armazenar a versão estável e integrada de todos os casos de uso/histórias de usuário desenvolvidas da iteração/sprint. A branch development será responsável por armazenar as partes desenvolvidas já finalizadas, ou seja, se existe uma funcionalidade X que já foi desenvolvida e uma funcionalidade Y que ainda não foi finalizada. A X pode ser submetida à branch "development", enquanto a Y deve ser finalizada antes. Já a master, só poderá armazenar as funcionalidades finalizadas, ou seja X e Y juntas e sem conflitos ou erros no código.    
</p>

<b>OBS:</b> Todas as alterações submetidas à uma branch "pai" devem ser feitas mediante a solicitação de um "Merge Request".

<p align="justify">
Ao final de cada iteração/sprint, a equipe de gerênciamento ficará responsável por verificar a solicitação de merge e decidir se ela foi válida ou não de acordo com os critérios previamente definidos. A equipe de Desenvolvimento (MDS) <b>NÃO</b> têm permissão para realizar tais atividades.
</p>

### 4.3 Política de Commits
* Os commits devem ser feitos diariamente, com pequenas modificações, sendo essas relevantes. Comumente falado, essa política é denominada de "commits atômicos";
* As mensagens dos commits devem ser relevantes e explicitar, da maneira mais clara possível e em poucas palavras, as alterações feitas e/ou o de mais relevante dentro do que foi implementado;
* Se for viável, a equipe de gerência implantará a política de "squashed commits" para as solicitações de "Merge Requests".

# 5. Referências
[Continuous Integration - Martin Fowler](https://www.martinfowler.com/articles/continuousIntegration.html)  
[Git](https://git-scm.com/) <br />
[Valores de métricas do código](https://msdn.microsoft.com/pt-br/library/bb385914.aspx)
