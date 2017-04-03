## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 01/04/2017 | 1.0 | Introdução | Lucas Rufino |
| 02/04/2017 | 1.1 | Edição de Nomenclatura, Formatação e Boas Práticas | Lucas Rufino |
| 02/04/2017 | 1.1 | Edição de Formatação | Lucas Rufino |

-----

## Sumário

[1. Introdução](#1-introdução)  
[2. Nomenclatura](#1-nomenclatura)  
[3. Formatação](#1-formatação)  
[4. Boas Práticas](#1-boas-praticas)  

-----

## 1. Introdução

<p align="justify">A folha de estilo define as convenções de linguagem e boas práticas que o projeto deverá possuir. A linguagem C#, que será a utilizada no projeto, não há um padrão de codificação especificado. No entanto, a Microsoft elaborou uma documentação voltada a estabelecer certos padrões, estes os quais serão utilizados neste projeto, assim como padrões definidos pela equipe de desenvolvimento.

## 2. Nomenclatura

<p align="justify">Para declaração de atributos, será utilizado o padrão Camel Case:<\p>

``` C#
 // Certo
 var currentPerformanceCounterCategory;

 // Errado
 var CurrentperformancecounterCategory;
```

<p align="justify">Em atributos de classe, tanto públicas quanto privadas, deverá ser acrescentado o caractere underscore (_) para que esta possa ser diferenciada dos atributos declarados em métodos.<\p>

``` C#
 public var _atribute;
 public void Method() {
  var atribute = _atribute;
 }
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
 class ExampleClass {
    ...
 }

 // Errado
 class Exampleclass {
    ...
 }
```
<p align="justify">É importante salientar que métodos, atributos e classes precisam ter nomenclaturas significativas, por isso, é importante declara-las da com palavras completas.<\p>

<p align="justify"><\p>

## 3. Formatação

<p align="justify">Uma linha de código deverá possuir o espaçamento máximo de 80 caracteres, caso a declaração seja maior que a linha, esta poderá ser interrompida após um caractere especial.<\p>

``` C#
 // Certo
 var currentPerformanceCounterCategory = new System.Diagnostics.
                PerformanceCounterCategory();

 // Certo
 string displayName = nameList[n].LastName + 
                ", " + nameList[n].FirstName;
```

<p align="justify"> A Microsoft recomenda as seguintes regras de layout: <\p>

 * Gravar apenas uma instrução por linha.  
 * Gravar apenas uma declaração por linha.  
 * Se as linhas de continuação não devem recuar automaticamente, recue-as uma tabulação (quatro espaços).  
 * Adicione pelo menos uma linha em branco entre as definições de método e de propriedade.  
 * Use parênteses para criar cláusulas em uma expressão aparente.

``` C#
 if ((val1 > val2) && (val1 > val3)) {
     // Realize uma ação.
 }
```

<p align="justify"> Para o projeto, a abertura de chaves em declarações será iniciada na linha ao qual a declaração foi feita, como apresentado no exemplo abaixo:<\p>

``` C#
 if (var1 == var2) {
     // Realize uma ação.
 }
```
<p align="justify"> Para comentários: <\p>

* Coloque o comentário em uma linha separada, não no final de uma linha de código.
* Comece o texto do comentário com uma letra maiúscula.
* Termine o texto do comentário com um ponto final.
* Insira um espaço entre o delimitador de comentário (/ /) e o texto do comentário, conforme mostrado no exemplo a seguir.

``` C#
 // Essa eh uma declaracao longa. Tao longa que deverah ter mais
 // de uma linha para ser concluida.
```

## 4. Boas Práticas

<p align="justify">Use digitação implícita para variáveis locais quando o tipo da variável for óbvio do lado direito da atribuição ou quando o tipo exato não for importante.<\p>

``` C#
 var var1 = "This is clearly a string.";
 var var2 = 27;
 var var3 = Convert.ToInt32(Console.ReadLine());
```

<p align="justify">Não use var quando o tipo não estiver aparente no lado direito da atribuição.<\p>

``` C#
 int var4 = ExampleClass.ResultSoFar();
```

<p align="justify">Não se baseie no nome da variável para especificar o tipo dela. Ele pode não estar correto.<\p>

``` C#
 // Errado
 var inputInt = Console.ReadLine();
 // inputInt eh uma string
 Console.WriteLine(inputInt); 
```

<p align="justify">Use a digitação implícita para determinar o tipo da variável de loop em loops for e foreach.<\p>

``` C#
 var syllable = "ha";
 var laugh = "";

 for (var i = 0; i < 10; i++)
 {
     laugh += syllable;
     Console.WriteLine(laugh);
 }
```

<p align="justify">Para matrizes, use a sintaxe concisa ao inicializar matrizes na linha da declaração. Para instanciação explícita, pode ser utilizado var.<\p>

``` C#
 // Certo
 string[] vowels = { "a", "e", "i", "o", "u" };

 var vowelsExplicit = new string[] { "a", "e", "i", "o", "u" };

 // Errado
 var vowels = { "a", "e", "i", "o", "u" };
```

<p align="justify">Use uma instrução try-catch para a maioria da manipulação de exceção.<\p>

``` C#
 static string GetValueFromArray(string[] array, int index)
 {
     try
     {
         return array[index];
     }
     catch (System.IndexOutOfRangeException ex)
     {
         Console.WriteLine("Index is out of range: {0}", index);
         throw;
     }
 }
```

<p align="justify"><\p>

``` C#

```