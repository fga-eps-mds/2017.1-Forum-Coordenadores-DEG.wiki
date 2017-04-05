### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 16/03/2017 | 0.0    | Criação do Documento | Felipe Hargreaves |
| 21/03/2017 | 1.0    | Documento de Visão   |     Equipe MDS    |
| 26/03/2017 | 1.1    | Referências   |     Mariana Pícolo    |
| 01/04/2017 | 1.2    | Refatorando "Alternativas e Concorrência"   |    Arthur Assis|
| 01/04/2017 | 1.3    | Refatorando Descrição das Partes Interessadas | Felipe Hargreaves |
| 02/04/2017 | 1.4    | Refatorando Outros Requisitos  | Clarissa Borges  |
| 04/04/2017 | 1.5    | Refatorando Recursos do Produto  | Mariana Pícolo  |


------
## Índice

[1. Introdução](#1-introdução)   
[2. Posicionamento](#2-posicionamento)   
[3. Descrições das Partes Envolvidas e dos Usuários](#3-descrições-das-partes-envolvidas-e-usuários)   
[4. Visão Geral do Produto](#4-visão-geral-do-produto)   
[5. Recursos do Produto](#5-recursos-do-produto)   
[6. Restrições](#6-restrições)    
[7. Outros Requisitos](#7-outros-requisitos)   

-------

## 1. Introdução

### 1.1 Propósito  
Este documento tem por objetivo estabelecer um posicionamento geral sobre o aplicativo Fórum de Coordenadores DEG - UnB, definindo suas principais funcionalidades e requisitos.

### 1.2 Escopo 
<p align="justify"> 
O Decanato de Ensino de Graduação é a entidade responsável por supervisionar e coordenar o ensino de graduação na Universidade de Brasília. Suas atribuições envolvem o desenvolvimento de políticas estudantis e a criação de condições que garantam a excelência do ensino na Universidade.
<p align="justify">
Dentro desse contexto, estabelece-se a criação do Fórum Permanente de Planejamento e Estratégias na Graduação. Realizado mensalmente com a participação de todos os coordenadores de cursos de graduação, o Fórum tem por objetivo criar um meio de discussão constante sobre as necessidades e dificuldades enfrentadas pelos diversos cursos da UnB.
<p align="justify">
A aplicação proposta permite auxiliar a integração e comunicação entre os participantes do Fórum, servindo de meio centralizado para a coordenação técnica do Decanato transmitir e receber informações sobre a organização das reuniões mensais.
</p>

### 1.3 Definições, acrônimos e abreviações  
* DEG - Decanato de Ensino de Graduação
* UnB - Universidade de Brasília

### 1.4 Referências
<p align="justify">
IBM. <a href="https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_4.0.0/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html"> Documento de Visão. A Estrutura de Tópicos do Documento de Visão. </a> 
 Acesso em 18 de março de 2017.
</p>

### 1.5 Visão Geral
<p align="justify">
O documento será organizado de forma a detalhar as características do <i>software</i> proposto, descrevendo as motivações para sua construção e suas partes envolvidas. Além disso, especifica os recursos a serem utilizados e lista possíveis dificuldades para a implementação do projeto.  
</p>

[Início](#Índice)

## 2. Posicionamento

### 2.1 Oportunidade de Negócios  
<p align="justify">
O aplicativo foi idealizado pela docente Célia Matsunaga, quando percebeu o problema da representatividade dos coordenadores no Fórum da UnB. Neste momento, surgiu a oportunidade da criação um aplicativo, que tem como o objetivo facilitar a comunicação, aumentando a representatividade no Fórum, proporcionando tomadas de decisões mais rápidas e democráticas.
</p>
 
### 2.2 Descrição do Problema  

<table style="width: 100%">
  <tr>
    <td><b>O problema de</b></td>
    <td>comunicação entre coordenadores e DEG para assuntos relacionados ao Fórum Permanente de Planejamento e Estratégias na Graduação</td>
  </tr>
  <tr>
    <td><b>Afeta</b></td>
    <td>os coordenadores de curso da UnB e DEG</td>
  </tr>
  <tr>
    <td><b>O impacto do problema é</b></td>
    <td>o não comparecimento de coordenadores ao Fórum</td>
  </tr>
  <tr>
    <td><b>Uma solução bem sucedida incluiria</b></td>
    <td>envio de notificações em tempo real de novos compromissos/reuniões para os membros do Decanato e coordenadores, possibilitando-os confirmar ou não presença no próximo Fórum.</td>
  </tr>
</table>

### 2.3 Instrução de Posição do Produto

<table style="width: 100%">
  <tr>
    <td><b>Para o</b></td>
    <td>Decanato de Ensino de Graduação - DEG</td>
  </tr>
  <tr>
    <td><b>que</b></td>
    <td>necessita de um meio mais rápido e eficiente para a comunicação interna do DEG e coordenadores</td>
  </tr>
  <tr>
    <td><b>O</b></td>
    <td>Fórum de Coordenadores DEG - UnB</td>
  </tr>
  <tr>
    <td><b>é um</b></td>
    <td>aplicativo <i>mobile</i></td>
  </tr>
  <tr>
    <td><b>que</b></td>
    <td>possibilita a melhor organização interna do Decanato de Ensino e Graduação</td>
  </tr>
  <tr>
    <td><b>Diferente de</b></td>
    <td align='justify'>Google Agenda</td>
  </tr>
  <tr>
    <td><b>nosso produto</b></td>
    <td>agiliza a comunicação entre DEG e coordenadores de curso, facilita a criação de gerência de novas reuniões do Fórum</td>
  </tr>
</table>

[Início](#Índice)

## 3. Descrições das Partes Envolvidas e dos Usuários

### 3.1 Resumo dos Envolvidos

<table style="width: 100%">
  <tr>
    <td align='center'><b>Nome</b></td>
    <td align='center'><b>Representa</b></td>
    <td align='center'><b>Função</b></td>
  </tr>
  <tr>
    <td align='center'>Equipe de Gestão do Projeto</td>
    <td align='justify'>Estudantes da Universidade de Brasília da disciplina de Gestão de Portfólios e Projetos de <i>Software</i>.</td>
    <td align='justify'>Orienta a equipe de desenvolvimento da aplicação, adotando técnicas de gestão da tecnologia da informação identificando possíveis problemas e apontando caminhos e soluções.</td>
  </tr>
<tr>
    <td align='center'>Equipe de Desenvolvimento</td>
    <td align='justify'>Estudantes da Universidade de Brasília da disciplina de Métodos de Desenvolvimento de <i>Software</i>.</td>
    <td align='justify'>Desenvolver e implementar o software descrito neste documento, com o uso de metodologias de desenvolvimento de <i>software</i>.</td>
  </tr>
<tr>
    <td align='center'>Cliente</td>
    <td align='justify'>Membros do DEG responsáveis pelo fórum.</td>
    <td  align='justify'>Fornecer informações necessárias para a definição dos requisitos.</td>
  </tr>
<tr>
    <td align='center'>Orientação</td>
    <td align='justify'>Professora e <i>coaches</i> da matéria</td>
    <td align='justify'>Avaliar o desempenho dos times ao longo da disciplina, provendo auxílio necessário.</td>
  </tr>
</table>

### 3.2 Resumo do Usuário

<table style="width: 100%">
  <tr>
    <td align='center'><b>Nome</b></td>
    <td align='center'><b>Descrição</b></td>
    <td align='center'><b>Parte Interessada</b></td>
  </tr>
  <tr>
    <td align='center'>Administração do DEG.</td>
    <td align='justify'>Podem agendar reuniões e ver a agenda de compromissos do Decanato.</td>
    <td align='center'>Cliente</td>
  </tr>
  <tr>
    <td align='center'> Participantes fórum do DEG (Coordenadores de Curso da UnB)</td>
    <td align='justify'>Vêem a agenda, recebem notificações de novos eventos e confirmam ou não presença no fórum do DEG.</td>
    <td align='center'> Cliente</td>
  </tr>
</table>

### 3.3 Ambiente do Usuário
O _software_ será utilizado através de dispositivos móveis que possuam o sistema operacional _Android/IOS_.
* A versão do _Android_ deverá ser igual ou superior a 4.4 (Kit Kat).
* A versão do _iOS_ deverá ser igual ou superior a 9.

### 3.4 Perfis das Partes Interessadas
#### 3.4.1 Equipe de Gestão de Projeto
<table style="width: 100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>Danilo Barros Mendes<br/>
        Lucas Rufino Travassos<br/>
        Thiago Canabrava Moreira<br/>
        Vitor Bertulucci Borges
    </td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Gerência do Projeto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Estudantes da disciplina de Gestão de Portfólios e Projetos de <i>Software</i></td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Definir cronogramas, gerenciar a equipe de desenvolvimento e gerenciar escopo, tempo, riscos e custos</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td align='justify'>Entregar o projeto dentro do prazo e custo definido, de acordo com os critérios de qualidade estabelecidos, realizando o controle e monitoramento de todo o projeto, garantindo a qualidade e que a execução do projeto seja realizada de acordo com a planejada.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>Exceder os custos, zelar pela eficiência do time de desenvolvimento e pela qualidade do produto, todos envolvidos pelo tempo e escopo do projeto</td>
  </tr>
</table>

#### 3.4.2 Equipe de Desenvolvimento
<table style="width: 100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>
      Arthur Assis <br/>
      Breno Mariz <br/>
      Clarissa Lima  <br/>
      Felipe Hargreaves <br/>
      Mariana Pícolo <br/>
      Romeu Carvalho <br/>
      Vitor Falcão <br/>
    </td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Desenvolvimento do Projeto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Estudantes da Universidade de Brasília da disciplina de Métodos de Desenvolvimento de <i>software.</i></td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Desenvolver e implementar o software descrito neste documento.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Conseguir desenvolver a aplicação dentre os critérios estabelecidos pela equipe de gestão.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>Lidar com o aprendizado e a dificuldade de um desenvolvimento de um aplicativo mobile de grande porte.</td>
  </tr>
</table>

#### 3.4.3 Clientes - DEG
<table style="width: 100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>
      Célia Kinuko Matsunaga Higawa
    </td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>É responsável por coordenar o ensino de graduação, tendo como função criar melhores condições para os alunos através de políticas estudantis.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Membros do decanato responsáveis pelo fórum.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Transmitir informações utilizadas para definir funcionalidades e estrutura do produto.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Estabelecimento de um meio de comunicação direto e prático com os participantes do fórum.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>Requisição de funcionalidades inviáveis e a fuga da identidade visual da UnB.</td>
  </tr>
</table>

#### 3.4.4 Orientação
<table style="width: 100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>
      Professora Dra. Carla Rocha <br/>
      Coaches de GPP <br/>
      Coaches de MDS <br/>
    </td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Equipe de orientação e avaliação dos times de gestão e desenvolvimento.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Professor e <i>coaches</i>.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Fornecer apoio técnico e metodológico nos assuntos relacionados à ambas disciplinas, provendo os meios para o desenvolvimento correto do projeto proposto.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>A compreensão dos métodos ensinados durante a disciplina por parte dos alunos orientados, culminando no sucesso da aplicação desenvolvida.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Médio</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>-</td>
  </tr>
</table>

### 3.5 Perfis do Usuário 
#### 3.5.1 Coordenadores

<table style="width: 100%">
  <tr>
    <td><b>Representante</b></td>
    <td>Coordenadores de curso da UnB</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Frequentadores do Fórum Permanente de Planejamento e Estratégias na Graduação</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Usuário informal</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Acessar a aplicação e confirmar presença no próximo Fórum</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Maior número possível de coordenadores presentes no Fórum</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>O usuário não responder à notificação de solicitação de comparecimento</td>
  </tr>
</table>

#### 3.5.2 Membros do DEG
<table style="width: 100%">
  <tr>
    <td><b>Representante</b></td>
    <td>Organizadores do Fórum</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Organizadores do Fórum Permanente de Planejamento e Estratégias na Graduação</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Usuário informal</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Acessar a aplicação e definir data, horário e local do próximo Fórum</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Maior número possível de coordenadores presentes no Fórum</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>O usuário não definir data, hora e local do próximo Fórum</td>
  </tr>
</table>

### 3.6 Principais Necessidades da Parte Interessada ou Usuário

<table style="width: 100%">  
  <tr>
    <td align="center"><b>Necessidade</b></td>
    <td align="center"><b>Prioridade</b></td>
    <td align="center"><b>Interesses</b></td>
    <td align="center"><b>Solução atual</b></td>
    <td align="center"><b>Solução proposta</b></td>
  </tr>
  <tr>
    <td align="center">Controle da presença dos participantes do fórum</td>
    <td align="center">Alta</td>
    <td align="center">Não participação dos coordenadores de curso no fórum</td>
    <td align="center">Utilização de e-mail, para a confirmação de presença </td>
    <td align="center">Notificar os coordenadores de curso através do aplicativo, para a confirmação de presença</td>
  </tr>   
  <tr>
    <td align="center">Facilitar a coleta de dados sobre a opinião dos participantes dos Fóruns e extrair temas para os próximos</td>
    <td align="center">Alta</td>
    <td align="center">Alto volume de dados para serem analisados por uma equipe pequena de coordenadores do Fórum</td>
    <td align="center">A análise atual dos dados é exaustiva, feita manualmente pelos coordenadores do Fórum, nem sempre sendo precisa</td>
    <td align="center">Criação de formulários padronizados, e análise dos dados feita no aplicativo</td>
  </tr>
</table>

### 3.7 Alternativas e Concorrência
#### 3.7.1 Email
<p align="justify">
Atualmente, o DEG realiza a comunicação com coordenadores participantes dos Fóruns através de serviços de email. Esse método não atende completamente as necessidades do cliente, pois nem todos os coordenadores acessam o email regularmente, essa ferramenta se diferencia da solução proposta por ser mais acessível e mais automatizada.
</p>

#### 3.7.2 Doodle
<p align="justify">
O <i>Doodle</i> é uma aplicação mobile, com versão web, gratuita, sem a necessidade de cadastro, ou até mesmo do próprio <i>app</i>.
De acordo com a descrição fornecida no <i>Google Play</i>, o <i>Doodle</i> pode ser utilizado para sugerir as melhores datas para um evento, e convidar os participantes. Possui recursos como notificações <i>push</i>, <i>chat</i> e integração com calendário para a detecção de conflitos.     

A diferença entre o "Fórum de Coordenadores DEG - UnB" e o "Doodle" é que o "Fórum" é um aplicativo voltado ao problema do cliente, com formulários personalizados e análise de dados das reuniões.
</p>

[Início](#Índice)

## 4. Visão Geral do Produto

### 4.1 Perspectiva do Produto
<p align="justify">
O sistema fornecerá um mecanismo formal de comunicação entre o DEG e os coordenadores de curso, permitindo que os organizadores do Fórum Permanente consultem a opinião dos participantes quanto às temáticas a serem discutidos nas reuniões, recebendo essas informações de forma organizada e notificando todos os envolvidos sobre novas reuniões marcadas. 
</p>

### 4.2 Resumo das Capacidades

<table style="width: 100%">
  <tr>
    <td align="center"><b>Benefício para o Cliente</b></td>
    <td align="center"><b>Recursos de Suporte</b></td>
  </tr>
  <tr>
    <td align="center">Padronização do meio de comunicação para agendamento de encontros</td>
    <td align="center">Sistema exclusivo para agendamentos e comunicação.</td>
  </tr>
  <tr>
    <td align="center">Fácil visualização e notificações sobre a próxima reunião do fórum</td>
    <td align="center">Notificações e área exclusiva para calendário expondo as reuniões próximas.</td>
  </tr>
  <tr>
    <td align="center">Visualização de pessoas que comparecerão em cada fórum</td>
    <td align="center">Funcionalidade para confirmação de presença no próximo fórum.</td>
  </tr>
</table>

### 4.3 Custo e Precificação
O custo da aplicação será o lançamento nas stores _(Google Play e Apple Store)_.

[Início](#Índice)

## 5. Recursos do Projeto
* Usuários organizadores do fórum poderão cadastrar e gerenciar novos usuários na base de dados.
* O aplicativo permitirá que os usuários organizadores do fórum agendem uma nova reunião.
* Formulários poderão ser disponibilizados pelos organizadores do fórum.
* O aplicativo possibilitará ao usuário confirmar presença em reuniões, também disponibilizará o acesso a informações sobre as reuniões, como temas, data e presenças confirmadas.
* Os usuários com presença confirmada receberão notificações na véspera da reunião.
* Entre reuniões, formulários disponibilizados para usuários farão a coleta de sugestões e opiniões sobre um determinado tópico discutido durante a reunião.

[Início](#Índice)

## 6. Restrições

### 6.1 Restrições de Uso
* É necessário possuir um smartphone com sistema operacional _Android_ ou _iOS_.
* É necessário ter acesso à internet.

### 6.2 Restrições de Design
O sistema será desenvolvido na linguagem C#, através do Xamarin, ambiente de desenvolvimento integrado para aplicações em múltiplas plataformas.


[Início](#Índice)

## 7. Outros Requisitos

### 7.1 Requisitos do Sistema
<p align="justify">
O <i>software</i> deve ser executado por qualquer dispositivo móvel que possua os sistemas operacionais <i>Android</i> (4.4 ou superior) ou <i>iOS</i> (9 ou superior).

### 7.2 Requisitos de Design
<p align="justify">
A aplicação deverá possuir um <i>design</i> intuitivo e confortável que possa ser facilmente utilizado por qualquer tipo de usuário. 
A aplicação deverá apresentar um <i>layout</i> uniforme através de ambas plataformas, preservando a identidade visual da Universidade de Brasília.

### 7.3 Requisitos de Desempenho
<p align="justify">
As notificações devem ser enviadas ao usuário instantaneamente após a criação ou modificação de uma reunião, caso ele tenha acesso a internet. A resposta do sistema a ações do usuário (toques na tela, mudanças de janela, preenchimento de informações) deve ser rápida o bastante para não interromper a fluidez da aplicação e nem comprometer a experiência do usuário.

### 7.4 Requisitos de Confiabilidade
<p align="justify">
As informações transmitidas através do aplicativo terão garantia de confiabilidade, por serem definidas pela própria equipe responsável por administrar o aplicativo do Fórum do DEG.
</p>

[Início](#Índice)