### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 16/03/2017 | 1.0    | Criação do Documento | Felipe Hargreaves |
| 21/03/2017 | 2.0    | Documento de Visão   |      Todos        |

------

[1. Introdução](#1-introdução)  
[2. Posicionamento](#2-posicionamento)  
[3. Descrições das Partes Envolvidas e dos Usuários](#3-descrição-envolvidos-e-usuários)  
[4. Visão Geral do Produto](#4-visão-geral-do-produto)  
[5. Recursos do Produto](#5-recursos-do-produto)  
[6. Restrições](#6-restrições)  
[7. Faixas de Qualidade](#7-faixas-de-qualidade)  
[8. Precedência e Prioridade](#8-precedência-prioridade)  
[9. Outros Requisitos](#9-outros-requisitos)  
[10. Requisitos de Documentação](#10-requisitos-de-documentação)  

-------

### 1. Introdução

#### 1.1 Propósito  
Este documento tem por objetivo estabelecer um posicionamento geral sobre o aplicativo Fórum de Coordenadores DEG - UnB, definindo suas principais funcionalidades e requisitos.

#### 1.2 Escopo 
<p align="justify"> 
O Decanato de Ensino de Graduação é a entidade responsável por supervisionar e coordenar o ensino de graduação na Universidade de Brasília. Suas atribuições envolvem o desenvolvimento de políticas estudantis e a criação de condições que garantam a excelência do ensino na Universidade.
<p align="justify">
Dentro desse contexto, estabelece-se a criação do Fórum Permanente de Planejamento e Estratégias na Graduação. Realizado mensalmente com a participação de todos os coordenadores de cursos de graduação, o Fórum tem por objetivo criar um meio de discussão constante sobre as necessidades e dificuldades enfrentadas pelos diversos cursos da UnB.
<p align="justify">
A aplicação proposta permite auxiliar a integração e comunicação entre os participantes do Fórum, servindo de meio centralizado para a coordenação técnica do Decanato transmitir e receber informações sobre a organização das reuniões mensais.
</p>

#### 1.3 Definições, acrônimos e abreviações  
* DEG - Decanato de Ensino de Graduação
* UnB - Universidade de Brasília

#### 1.4 Visão Geral
<p align="justify">
O documento será organizado de forma a detalhar as características do _software_ proposto, descrevendo as motivações para sua construção e suas partes envolvidas. Além disso, especifica os recursos a serem utilizados e lista possíveis dificuldades para a implementação do projeto.  
</p>

### 2. Posicionamento

#### 2.1 Oportunidade de Negócios  
<p align="justify">
O aplicativo foi idealizado pela docente Célia Matsunaga, quando percebeu o problema da representatividade dos coordenadores no Fórum da UnB. Neste momento, surgiu a oportunidade da criação um aplicativo, que tem como o objetivo facilitar a comunicação, aumentando a representatividade no Fórum, proporcionando tomadas de decisões mais rápidas e democráticas.
</p>
 
#### 2.2 Descrição do Problema  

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

#### 2.3 Instrução de Posição do Produto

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
    <td><b>De outro modo</b></td>
    <td align='justify'>Google Agenda</td>
  </tr>
  <tr>
    <td><b>nosso produto</b></td>
    <td>agiliza a comunicação entre DEG e coordenadores de curso, facilita a criação de gerência de novas reuniões do Fórum</td>
  </tr>
</table>

### 3. Descrições das Partes Envolvidas e dos Usuários

#### 3.1 Resumo dos Envolvidos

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
</table>

#### 3.2 Resumo do Usuário

<table style="width: 100%">
  <tr>
    <td align='center'><b>Nome</b></td>
    <td align='center'><b>Descrição</b></td>
    <td align='center'><b>Parte Interessada</b></td>
  </tr>
  <tr>
    <td align='center'>Administração do DEG.</td>
    <td>Podem agendar reuniões e ver a agenda de compromissos do Decanato.</td>
    <td align='center'>Cliente</td>
  </tr>
  <tr>
    <td align='center'> Participantes fórum do DEG (Coordenadores de Curso da UnB)</td>
    <td>Vêem a agenda, recebem notificações de novos eventos e confirmam ou não presença no fórum do DEG.</td>
    <td align='center'> Cliente</td>
  </tr>
</table>

#### 3.3 Ambiente do Usuário
O _software_ será utilizado através de dispositivos móveis que possuam o sistema operacional _Android/IOS_.
* A versão do _Android_ deverá ser igual ou superior a 4.4 (Kit Kat).
* A versão do _iOS_ deverá ser igual ou superior a 9.

#### 3.4 Perfis das Partes Interessadas
3.4.1 Equipe de Gestão de Projeto
<table style="width: 100%">
  <tr>
    <td align='center'><b>Representantes</b></td>
    <td>Danilo Barros Mendes<br/>
Lucas Rufino Travassos<br/>
Thiago Canabrava Moreira<br/>
Vitor Bertulucci Borges</td>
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
    <td>Lista as principais responsabilidades da parte interessada no sistema em desenvolvimento; lista seus interesses como uma parte interessada.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Determina como a parte interessada define o sucesso. Como a parte interessada é recompensada?</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Descreve como a parte interessada está envolvida no projeto. Onde possível, relate o envolvimento nas funções do processo; por exemplo, uma parte interessada pode ser um revisor de requisitos.</td>
  </tr>
  <tr>
    <td><b>Entregas</b></td>
    <td>Identifica as entregas adicionais que a parte interessada requer. Esses itens podem ser entregas do projeto ou saída a partir do sistema em desenvolvimento</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>Determina os problemas que interferem com o sucesso e quaisquer outras informações relevantes.</td>
  </tr>
</table>

#### 3.6 Perfis do Usuário 
[Descreve cada usuário do sistema aqui, preenchendo a seguinte tabela para cada tipo de usuário:]
<table style="width: 100%">
  <tr>
    <td><b>Representante</b></td>
    <td>Indica quem representa o usuário para o projeto. (Essa informação será opcional se estiver documentada em algum outro lugar.) Esse representante, geralmente refere-se à parte interessada que representa o conjunto de usuários.</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Descreve brevemente o tipo de usuário.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Qualifica o conhecimento do usuário, como "usuário avançado" ou "usuário informal." Essa designação pode sugerir a experiência técnica e o grau de sofisticação.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Lista as principais responsabilidades do usuário com respeito ao sistema; por exemplo, determina quem captura os detalhes do cliente, produz relatórios e coordena trabalho, etc.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Determina como o usuário define o sucesso. Como o usuário é recompensado?</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Descreve como o usuário está envolvido no projeto. Onde possível, relate o envolvimento nas funções do processo; por exemplo, uma parte interessada pode ser um revisor de requisitos.</td>
  </tr>
  <tr>
    <td><b>Entregas</b></td>
    <td>Identifica as entregas que o usuário produz e para quem.</td>
  </tr>
  <tr>
    <td><b>Comentários ou Problemas</b></td>
    <td>Determina os problemas que interferem com o sucesso e quaisquer outras informações relevantes. Descreve as tendências que tornam a tarefa do usuário mais fácil ou mais difícil.</td>
  </tr>
</table>

#### 3.7 Principais Necessidades da Parte Interessada ou Usuário

<table style="width: 100%">  
  <tr>
    <td><b>Necessidade</b></td>
    <td><b>Prioridade</b></td>
    <td><b>Interesses</b></td>
    <td><b>Solução atual</b></td>
    <td><b>Solução proposta</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

#### 3.8 Alternativas e Concorrência

### 4. Visão Geral do Produto

#### 4.1 Perspectiva do Produto
#### 4.2 Resumo das Capacidades

<table style="width: 100%">
  <tr>
    <td><b>Benefício para o Cliente</b></td>
    <td><b>Recursos de Suporte</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
</table>

#### 4.3 Suposições e Dependências
#### 4.4 Custo e Precificação
#### 4.5 Licenciamento e Instalação

### 5. Recursos do Projeto

### 6. Restrições

### 7. Faixas de Qualidade

### 8. Precedência e Prioridade

### 9. Outros Requisitos

#### 9.1 Padrões Aplicáveis
#### 9.2 Requisitos do Sistema
#### 9.3 Requisitos de Desempenho
#### 9.4 Requisitos Ambientais

### 10. Requisitos de Documentação

#### 10.1 Notas sobre a liberação, arquivo Leia-me
#### 10.2 Ajuda On-line
#### 10.3 Guias de Instalação



