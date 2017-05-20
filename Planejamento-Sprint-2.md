## 1. Objetivo da _Sprint_ 2

<p align="justify">Esta <i>Sprint</i> tem como objetivo:</p>

- Melhorar interface de usuário
- Criar testes de aceitação e unitários
- Iniciar implementação de criação de formulários

## 2. Papéis

| <img src="http://i.imgur.com/NGzSvHG.png" width="200" height="200"/> | <img src="http://i.imgur.com/eNq6Tk5.png" width="200" height="200"/> |
|:--:|:--:|
| **Scrum Master** | **Product Owner** |

| Time de Desenvolvimento |
|:--:|
| Danilo Barros |
| Lucas Rufino |
| Vitor Bertulucci |
| Thiago Moreira |
| Arthur Assis |
| Breno Mariz |
| Clarissa Borges |
| Felipe Hargreaves |
| Mariana Pícolo |
| Romeu Carvalho |
| Vitor Falcão |

## 3. Tamanho da _Sprint_

| Data de Início | 14/05/2017 |
|:--|:--:|
| **Data de Término** | **20/05/2017** |
| **Duração** | **7 dias** |

## 3. Pareamento

![Quadro pareamento Sprint 2](https://cloud.githubusercontent.com/assets/17709034/26277771/0bcc0dbc-3d65-11e7-8963-7b7ce1282cc4.png)

## 4. Sprint Backlog

A Milestone desta Sprint encontra-se neste [link](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/milestone/3)

-------

**US28** - Criar Tela Inicial do Coordenador

Eu como **coordenador**, desejo **visualizar uma tela inicial com as principais informações** para **usufruir de todos os recursos da aplicação**.

#### Critérios de aceitação
- A tela inicial deve exibir formulários e fóruns disponíveis para o coordenador;
- Em cada formulário/ fórum exibido ao coordenador, haverá um botão que poderá levar para uma nova tela;
- A seleção de quaisquer um dos botões leva a visualização detalhada do item correspondente.

**Pontos:** 2

**Responsáveis:** Clarissa, Danilo, Vitor Bertolucci

-------

**US37** - Validar Campos

Eu como **desenvolvedor**, desejo **acrescentar a validação de campos para os dados**, para **que os mesmos estejam de acordo com o desejado**.

#### Critérios de aceitação

- A funcionalidade deve exibir uma mensagem de erro;
- A funcionalidade deve indicar o campo a ser corrigido pelo usuário.
- Os campos de email Deve conter um '@', alguma string após seguido de um '.' e outra string
- Os campos de senha devem possuir no mínimo um caractere maiúsculo, um minúsculo e um número, e o tamanho da senha deve possuir um mínimo de 9 caracteres.
- Os campos de matrícula devem possuir um número exato de 9 caracteres.


**Pontos:** 3

**Responsáveis:** Lucas, Mariana 

-------

**US36** - Controle de Permissão

Eu, como **desenvolvedor**, desejo **controlar a permissão de usuário**, para **que o mesmo possa utilizar de suas funcionalidades exclusivamente**.

#### Critérios de aceitação

- O Sistema deverá ser capaz de identificar o tipo de usuário.
- O Sistema deverá restringir as funcionalidades de acordo com a permissão.

**Pontos:** 2

**Responsáveis:** Breno, Romeu 

-------

**US35** - Testes de Aceitação

Eu, como **desenvolvedor**, desejo **realizar testes de aceitação**, para **garantir que o aplicativo esteja com todas as funcionalidades corretas**.

#### Critérios de aceitação

- A aplicação deverá possuir os arquivos necessários para a realização dos testes
- A aplicação deverá conter um teste de aceitação realizado e funcionando
- A aplicação deverá conter testes como exemplos para serem seguidos pelos outros usuários

**Pontos:** 5

**Responsáveis:** Breno, Romeu 

-------

**US32** - Métodos da API para formulários

Eu, como **desenvolvedor**, desejo **criar métodos requisição para formulário** para **acessar, salvar e atualizar dados em persistência global**.

#### Critérios de aceitação

- Rota de formulários deve conter as requisições básicas
- Rota de formulário deve poder criar relacionamento com Forum
- Rota de formulário deve poder criar relacionamento com Coordenador

**Pontos:** 3

**Responsáveis:** Clarissa, Danilo, Vitor Bertulucci 

-------

**US34** - Refatorar View de Coordenador

Eu, como **desenvolvedor**, desejo **refatorar a view de coordenador**, para **melhorar sua usabilidade**.

#### Critérios de aceitação

- A funcionalidade deve exibir X campos
- A funcionalidade deve ter um boneco rosa na tela 
- A funcionalidade deve responder em menos de 0.0042 ms

**Pontos:** 1

**Responsáveis:** Clarissa, Danilo, Vitor Bertulucci  

-------


**US33** - Testes API

Eu, como **desenvolvedor**, desejo **elaborar testes na API** para **garantir a persistência dos dados**.

#### Critérios de aceitação

- Testar métodos de coordenador;
- Testar métodos de administrador;
- Testar métodos de fórums;
- Testar relação n:m;

**Pontos:** 5

**Responsáveis:** Clarissa, Danilo, Vitor Bertulucci 

-------

**US24** - Pergunta Múltipla Escolha

Eu, como **administrador**, desejo **criar uma pergunta múltipla escolha**, para **montar um formulário**.

#### Critérios de aceitação

- É possível criar múltiplas opções de resposta para a pergunta.
- Existe configuração para se permitir que mais de uma opção seja marcada.
- Existe configuração para se permitir que apenas uma opção seja marcada.
- A pergunta criada deve ser persistida em banco de dados.

**Pontos:** 13

**Responsáveis:** Arthur, Felipe 

-------


**US26** - Pergunta Discursiva

Eu, como **administrador**, desejo **criar uma pergunta discursiva**, para **montar um formulário**.

#### Critérios de aceitação

- A pergunta discursiva deve ter um título
- A pergunta não pode ser vazia ou em branco

**Pontos:** 5

**Responsáveis:** Thiago, Vitor Falcão   

---

## 4. Pontuação da _Sprint_

| **Tipo de Ponto** | **Pontos** |
|:--:|:--:|
| Planejados | 29 |
| Dívida Técnica | 10 |
| Adicionados | 0 |
| **TOTAL** | **39** |
