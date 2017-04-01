### Histórico de Revisões

|    Data    |  Versão  |          Descrição          |     Autor     |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 27/03/2017 |   0.0    |      Início do documento    |  Vitor Falcão |
| 27/03/2017 |   0.1    |      Suportabilidade, Restrições de Design e Interfaces    |  Vitor Falcão |
| 27/03/2017 |   0.2    |      Introdução e Usabilidade    |  Romeu Antunes |
| 01/04/2017 |   0.3    |  Requisitos de licenciamento | Felipe Hargreaves |     

----
## Índice
[1. Introdução](#1-introdução)  
[2. Usabilidade](#2-usabilidade)  
[3. Suportabilidade](#3-suportabilidade)  
[4. Restrições de Design](#4-restrições-de-design)  
[5. Interfaces](#5-interfaces)  
[6. Requisitos de Licenciamento](#6-funcionalidade)  

--------

## 1. Introdução
### 1.1. Finalidade
<p align ="justify">A finalidade deste documento é listar os requisitos do Fórum de coordenadores DEG que não 
estão explicitamente expostos no Documento de Arquitetura ou no Documento de Especificação de Casos de Uso.    

### 1.2. Escopo

<p align ="justify">Os requisitos não funcionais aqui descritos são referentes ao Fórum de Coordenadores DEG , 
 o Fórum tem por objetivo criar um meio de discussão constante sobre as necessidades e dificuldades enfrentadas
 pelos diversos cursos da UnB.   

### 1.3. Definições, Acrônimos e Abreviações
 * <p align ="justify">UnB - Universidade de Brasília 
 * <p align ="justify">DEG - Decanato de Ensino de Graduação


### 1.4. Referências
 <p align ="justify">    
<ul> 
<li><a href="https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/Documento-de-Vis%C3%A3o">Documento de Visão.</a></li>    
<li><a href="https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/Documento-de-Vis%C3%A3o">Especificação de Casos de Uso.</a></li>
</ul>
</p>

### 1.5 Visão Geral
<p align ="justify">O documento de Especificação Suplementar está dividido da seguinte 
maneira: em cada secção são apresentados os aspectos de usabilidade, confiabilidade e suportabilidade, 
assim como os requisitos relacionados à cada um e sua descrição.    

<br/>

## 2. Usabilidade

### 2.1 Mensagens de Erro

<p align = "justify"> Se o usuário tentar realizar uma ação inválida ou falha, o sistema deverá exibir mensagens de erro, com conteúdo suficiente para ajudá-lo a contornar o problema.

### 2.2 Facilidade de Uso

<p align = "justify"> O aplicativo será intuitivo o suficiente para que possa ser utilizado sem nenhum tipo de treinamento especial.  A interatividade da aplicação permite facilitar com que o DEG consiga marcar reuniões entre os coordenadores da UnB, aumentando assim a representatividade dos cursos no fórum melhorando as tomadas de decisões do DEG.

<br />

## 3. Suportabilidade
### 3.1 Suportabilidade para _Android_

<p align = "justify"> Para que o aplicativo aproveite de um bom funcionamento em sistemas Android deve ser executado em Android 4.4 ou superior.

### 3.2. Suportabilidade para _iOS_

<p align = "justify"> Para que o aplicativo aproveite de um bom funcionamento em sistemas iOS deve ser executado em iOS 9 ou superior.

<br>

## 4. Restrições de Design
### 4.1 Compatibilidade

<p align = "justify"> O aplicativo terá de ter um sistema compátivel com os dois sistemas operacionais mobile definidos na arquitetura.

### 4.2. Aparência Geral

<p align = "justify"> O aplicativo deve possuir uma navegação intuitiva e que seja o mais trivial possível para abranger os usuários que não tem afinidade com este tipo de tecnologia.

### 4.3. Economia de Recursos

<p align = "justify"> O software deve ser leve, economizando processamento, tempo e bateria do celular. Isso é de extrema importância tendo em vista ser um aplicativo de tempo de uso rápido e que pode vir a ser utilizado várias vezes ao dia.

<br>

## 5. Interfaces

### 5.1 Interfaces do usuário
<p align= "justify">  
Os protótipos de alta fidelidade podem ser encontrados <a href="https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/wiki/Prot%C3%B3tipos-de-Alta-Fidelidade">aqui.</a>  
</p>  

### 5.2 Interfaces de *hardware*
* Celulares Smartphones

### 5.3 Interfaces de *software*
* Sistema Android 4.4 (KitKat) ou superior.
* Sistema Mobile iOS 9 ou superior.
* Xamarin
* Visual Studio Community   

## 6. Requisitos de Licenciamento
<p align = "justify">
Será utilizada a licença <i>GNU General Public License v3.0</i> - GPLv3.
</p>