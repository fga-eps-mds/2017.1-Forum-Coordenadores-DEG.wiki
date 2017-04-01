## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 01/04/2017 | 1.0 | Introdução | Lucas Rufino |

-----

## Sumário

[1. Introdução](#1-introdução)  
[2. Nomenclatura](#1-nomenclatura)  
[3. Formatação](#1-formatação)  
[4. Boas Práticas](#1-boas-praticas)  

-----

## 1. Introdução

<p align="justify">A folha de estilo define as convenções de linguagem e boas práticas que o projeto deverá possuir. A linguagem C#, que será a utilizada no projeto, não há um padrão de codificação especificado. No entanto, a Microsoft elaborou uma documentação voltada a estabelecer certos padrões, estes os quais serão utilizados neste projeto.

## 2. Nomenclatura

<p align="justify">Para declaração de atributos, será utilizado o padrão Camel Case:<\p>

``` C#
 // Certo
 var currentPerformanceCounterCategory;

 // Errado
 var CurrentperformancecounterCategory;
```

<p align="justify">Para declaração de métodos, será utilizado o padrão Pascal Case:<\p>

``` C#
 // Certo
 public void ExampleMethod();

 // Errado
 public void exampleMethod();
```

<p align="justify">Para declaração de classes, também será utilizado o padrão Pascal Case:<\p>

``` C#
 // Certo
 class ExampleClass
 {
    ...
 }

 // Errado
 class Exampleclass
 {
    ...
 }
```


<p align="justify"><\p>

## 3. Formatação

<p align="justify">

## 4. Boas Práticas

<p align="justify">