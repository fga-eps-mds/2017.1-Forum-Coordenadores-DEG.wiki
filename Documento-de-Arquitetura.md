### Histórico de Revisões

|    Data    |  Versão  |          Descrição          |       Autor       |
|:----------:|:--------:|:---------------------------:|:-----------------:|
| 27/03/2017 |   0.0    |      Início do documento    |  Vitor Falcão     |
| 27/03/2017 |   0.1    |     Visão de Casos de Uso   | Felipe Hargreaves |
| 27/03/2017 |   0.2    |     Tamanho e Desempenho   | Romeu Carvalho |
| 27/03/2017 |   0.3    |    Introdução  | Mariana Pícolo |
| 29/03/2017 |   0.4    |    Representação da Arquitetura e Restrições e Metas Arquiteturais  | Arthur Assis |
| 29/03/2017 |   0.5    | Complementação dos tópicos 2 e 3 | Felipe Hargreaves |

-----

## Índice
[1. Introdução](#1-introdução)  
[2. Representação da Arquitetura](#2-representação-da-arquitetura)  
[3. Restrições e Metas Arquiteturais](#3-restrições-e-metas-arquiteturais)  
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)  
[5. Visão Lógica](#5-visão-lógica)  
[6. Tamanho e Desempenho](#6-tamanho-e-desempenho)  

------------------------------------


## 1. Introdução
### 1.1 Finalidade
<p align ="justify">
Esse documento tem como propósito apresentar e descrever a arquitetura do sistema, para isso serão detalhadas as diversas subdivisões do projeto, fornecendo informações sobre as decisões arquiteturais tomadas em relação ao software. Objetivando facilitar a compreensão, o desenvolvimento, a manutenção e a evolução do mesmo.   
</p>

### 1.2 Escopo
<p align = "justify">
Este documento descreve a arquitetura do aplicativo “Fórum de Coordenadores DEG – UnB”, seus requisitos, restrições, representações arquiteturais e metas.
</p>

### 1.3 Definições, Acrônimos e Abreviações    
 - MVC - _Model_, _View_, _Controller_.
    
### 1.4 Referências      
<p align = "justify"> 

Funpar.<a href="http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm"> Documento de Arquitetura de Software. </a> 
 Acesso em 27 de março de 2017.  
Xamarin Developer Guides. <a href="https://developer.xamarin.com/guides/cross-platform/application_fundamentals/building_cross_platform_applications/part_2_-_architecture/"> Architecture. </a>
Acesso em 30 de março de 2017.  
</p> 

## 2. Representação da Arquitetura

<p align = "justify">
A arquitetura do projeto “Fórum de Coordenadores DEG – UnB” será feita utilizando o modelo arquitetural  MVC, onde se realiza a divisão do projeto em camadas (Model - View - Controller). 

* <p align="justify">Model ou Modelo: a camada model é responsável pelas regras e lógica das aplicações, realizando o gerenciamento e validação de dados bem como o estado da aplicação. </p>

* <p align="justify">View ou Visão: view é a camada que lida com a interação com o usuário, cabe a ela exibir as informações do sistema e coletar dados.</p>

* <p align="justify">Controller ou Controladora: Através de camada controller, ocorre a interação entre as outras camadas, ela faz a gestão da aplicação determinando o comportamento das duas camadas restantes.</p>

<p align="justify">
O modelo de arquitetura adotado por padrão na plataforma Xamarin é o Model - View - ViewModel(MVVM). Este é uma variação do MVC, com a ViewModel realizando funções similares a da Controller atráves de um processo chamado de <i>Data Binding</i>, que realiza a sua conexão com a View. Este modelo pode ser facilmente adaptado de volta para o MVC tradicional, sem ter impactos significativos na qualidade e desenvolvimento do <i>software</i>. As camadas <i>Model</i> e <i>View</i> se mantém inalteradas, e a lógica restante do código é realizada seguindo as convenções de uma Controller simples, respondendo à eventos na <i>View</i> e realizando as respectivas mudanças de estado na <i>Model</i>.</p>

A um nível de abstração mais alto, o Xamarin considera a divisão de seis camadas (_layers_) em suas aplicações:
* Data Layer - Persistência não-volátil de dados, normalmente um banco SQLite local.
* Data Access Layer - Permite acesso Create-Read-Update-Delete (CRUD) aos dados da camada anterior, sem expor seus detalhes internos de implementação.
* Business Layer - Contém as definições das entidades de negócios e sua lógica associada. De forma geral, contém as _Models_.
* Service Access Layer -  Usada para acesso de serviços e dados remotos - Tanto para requisições de _web services_ (REST, JSON) quanto para recuperação de dados simples em bancos de dados remotos. Encapsula as ações de _network_ em uma API básica para ser utilizada pelas outras camadas da aplicação.
* Application Layer - Possui código específico à plataforma ou à aplicação, não sendo facilmente reutilizável. Trata a conversão entre os objetos da _Business Layer_ e a interface de usuário.
* User Interface (UI) Layer - Contém todos os elementos visuais, como telas, _widgets_ e suas ferramentas de controle.

[![](imagens/concept_arch.png)](imagens/concept_arch.png)

Nota-se ainda que essas camadas não são obrigatórias para todo projeto - dependendo do contexto, algumas camadas podem ser unidas ou até mesmo inexistentes.

<br>

## 3. Restrições e Metas Arquiteturais
<p align = "justify">
A aplicação “Fórum de Coordenadores DEG – UnB” tem como objetivo  facilitar a realização do “Fórum Permanente de Planejamento e Estratégias na Graduação” bem como coletar e analisar informações sobre o mesmo.
</p>
<p align ="justify">
Esse aplicativo será desenvolvido para as plataformas Android versão 4.4(Kit Kat) e superiores, e plataformas iOS versão 9 ou versões superiores, usando o ambiente de desenvolvimento Visual Studio, na plataforma Xamarin e a linguagem de programação C#.
</p>
<p align ="justify">
A arquitetura MVC permite a organização do código de forma a preservar a separação de atividades em módulos distintos, reduzindo o acoplamento entre as diversas camadas da aplicação. 
</p>

Aspectos importantes do sistema:    
<ul>
<li>Conter interface intuitiva permitindo que usuários não familiarizados com o sistema não tenham dificuldade ao utilizá-lo;</li>
<li>Garantir a segurança e confidencialidade das informações;</li>    
<li>Conter código  organizado, fazendo com que a manutenção e evolução do sistema seja mais fácil.</li>    
</ul>
<br>

## 4. Visão de Casos de Uso
### 4.1 Atores
#### 4.1.1 Administrador  
<p align ="justify">
Este ator representa os funcionários técnicos do DEG, responsáveis pelo controle de dados do aplicativo. Suas atribuições incluem a manutenção de coordenadores cadastrados no sistema e a criação de fóruns e formulários.
</p>  

#### 4.1.2 Coordenador de Graduação   
<p align ="justify">
Este ator representa os coordenadores de cursos de graduação da UnB, que usarão a aplicação para se organizarem em relação às datas e tópicos dos fóruns. Além disso, responderão via aplicativo aos formulários apresentados durante a realização de cada fórum. Não possuem acesso às funções administrativas do sistema.
</p>

### 4.2 Diagrama de casos de uso

[![](imagens/casos-de-uso.png)](imagens/casos-de-uso.jpeg)

### 4.3 Descrição dos Casos de uso

#### **4.3.1 Cadastrar Usuário**
Este caso de uso permite o cadastro de novos usuários no sistema, salvando suas informações no respectivo banco de dados.
#### **4.3.2 Listar Usuários**
Usado apenas por administradores, este caso de uso permite a visualização de todos os usuários cadastrados no sistema.
#### **4.3.3 Editar Usuário**
Usado apenas por administradores, este caso de uso permite a edição de informações previamente registradas de um usuário.
#### **4.3.4 Remover Usuário**
Usado apenas por administradores, este caso de uso permite a remoção de um usuário do sistema, com todas as informações associadas a ele.
#### **4.3.5 Visualizar Usuário**
Este caso de uso permite a visualização detalhada de dados de um usuário específico.
#### **4.3.6 Efetuar login**
Este caso de uso permite que um usuário cadastrado acesse o sistema.
#### **4.3.7 Alterar senha**
Este caso de uso permite a um usuário alterar sua senha de acesso.
#### **4.3.8 Criar fórum**
De uso exclusivo dos administradores, permite a criação de um novo fórum, especificando seu tópico, data e pautas. 
#### **4.3.9 Visualizar fórum**
Permite a qualquer usuário do sistema visualizar os fóruns marcados e suas respectivas informações.
#### **4.3.10 Editar fórum**
Permite a um administrador editar informações referentes ao fórum agendado.
#### **4.3.11 Remover fórum**
Permite a um administrador remover do sistema um fórum, com todos os dados associados ao mesmo.
#### **4.3.12 Listar fóruns**
De uso apenas administrativo, exibe uma lista com o histórico de fóruns realizados.
#### **4.3.13 Confirmar presença**
De uso exclusivo dos coordenadores de curso, permite confirmar a presença no próximo fórum agendado.
#### **4.3.14 Criar formulário**
Utilizado apenas por administradores, permite a criação de um novo formulário a ser respondido pelos coordenadores durante a execução do fórum.
#### **4.3.15 Visualizar formulários**
Este caso de uso permite a visualização de formulários existentes.
#### **4.3.16 Editar formulário**
Permite a um administrador editar as informações referentes a um formulário existente.
#### **4.3.17 Remover formulário**
Permite a um administrador remover um formulário do sistema.
#### **4.3.18 Visualizar resultados**
Permite aos usuários visualizar os dados coletados na realização do último formulário.
#### **4.3.19 Responder formulário**
Permite aos coordenadores de curso responder durante o fórum um formulário criado previamente.

<br>

## 5. Visão Lógica

<p align = "justify">

### 5.1 Diagrama de Classes

[![](imagens/class_diagram.png)](imagens/class_diagram.png)

<p align = "justify">

#### _DAO_

#### _Model_

#### _Controller_

#### _View_

### 5.2 Banco de Dados

#### 5.2.1 DER

#### 5.2.2 Modelo Lógico

<br>

## 6. Tamanho e Desempenho

<p align ="justify">A aplicação não deve ocupar muito espaço no armazenamento do <i>smartphone</i> do usuário, pois não possui funcionalidades que exigem demasiado poder de processamento, que por consequência aumentaria o consumo de bateria. Por ser considerada “leve”, deve fluir sem travamentos, e consumir o mínimo de dados móveis possível, em qualquer <i>smartphone</i> <i>Android</i> (versão 4.4+) ou <i>iOS</i> (versão 9+).

</p>
