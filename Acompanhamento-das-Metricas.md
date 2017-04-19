**Histórico de Versão**

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 18/04/2017 | 1.0 | Introdução | Lucas Rufino |
----

----

# 1. Introdução
Para a realização e análise das métricas, relacionadas à qualidade do código, foi utilizada a ferramenta de análise estática nativa do Visual Studio. A ferramenta, dentre outras métricas, analisa:

* Índice de Manutenibilidade: Calcula um valor de índice entre 0 e 100 que representa a facilidade relativa de manutenção de código. Quanto maior o valor, maior é a manutenibilidade. A ferramenta, além de apresentar os números, apresenta tambem uma legenda de cores que representam o nível médio de sustentabilidade do código, onde a cor verde aparece entre os números 20 e 100 que representa um código fácil de ser mantido, a cor amarela aparece entre os números 10 e 19 que representa um código sustentável moderadamente; e a cor vermelha aparece entre o número 0 e 9 que indica pouca manutenibilidade.

* Complexidade Ciclomática: Calcula o número de diferentes caminhos de código no fluxo do programa, quanto maior esse número pior é para se obter uma boa cobertura de código e consequentemente uma boa manutenibilidade. Para o nosso caso utilizaremos o número total calculado para que este possa ser comparado aos números de cada classe do projeto.

* Acoplamento da Classe: Calcula a quantidade de dependência que uma classe tem com a outra, quanto maior a dependência, mais difícil eh o desacoplamento e, consequentemente, a manutençao.

* Linhas de Código: Indica o número de linhas no código em cada método que está sendo utilizado, com essa métrica pode-se analisar os métodos que estão fazendo muito trabalho para que os mesmo possam ser divididos.

# 2. Acompanhamento das Métricas

## 1ª Iteração

Nessa iteração não houve desenvolvimento de código, por isso não houve necessidade de acompanhamento de métricas

## 2ª Iteração

Nessa iteração ocorreu a primeira etapa de desenvolvimento, porém devido à problemas encontrados pela equipe de GPP não se pode realizar o acompanhamento das métricas.

## 3ª Iteração

As metricas estão divididas entre os casos de usuário realizados no projeto durante essa iteração.

### UC - Cadastrar Usuário

[![](imagens/metrica-cadastrar-usuario.jpg)](imagens/metrica-cadastrar-usuario.jpg)

### UC - Criar Forum

[![](imagens/metrica-criar-forum.jpg)](imagens/metrica-criar-forum.jpg)

### UC - Login

[![](imagens/metrica-login.png)](imagens/metrica-login.png)

### UCs - Editar e Visualizar Forum

[![](imagens/metrica-editar-visualizar-forum.jpg)](imagens/metrica-editar-visualizar-forum.jpg)
