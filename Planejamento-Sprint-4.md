## 1. Objetivo da _Sprint_ 4   

<p align="justify">Esta <i>Sprint</i> tem como objetivo:</p>  

-  Adequar a API à nova necessidade do cliente;
-  Enviar notificações aos usuários da aplicação;
-  Iniciar a implementação de exibição de formulários.


## 2. Papéis  
| <img src="https://cloud.githubusercontent.com/assets/17709034/26565403/4b9412f6-44c1-11e7-8df8-1d5b4f045a99.png" width="200" height="200"/> | <img src="https://cloud.githubusercontent.com/assets/17709034/26565349/d1abe9dc-44c0-11e7-95f0-b190f7ece8f3.png" width="200" height="200"/> |
|:--:|:--:|
| **Scrum Master** | **Product Owner** |

| Time de Desenvolvimento |
|:--:|
| Arthur Assis |
| Breno Mariz |
| Clarissa Borges |
| Danilo Barros |
| Felipe Hargreaves |
| Lucas Rufino |
| Mariana Pícolo |
| Romeu Carvalho |
| Thiago Moreira |
| Vitor Bertulucci |
| Vitor Falcão |


## 3. Tamanho da _Sprint_  

| Data de Início | 27/05/2017 |
|:--|:--:|
| **Data de Término** | **03/06/2017** |
| **Duração** | **7 dias** |

## 3. Pareamento    

![quadro pareamento sprint 4](https://cloud.githubusercontent.com/assets/17709034/26565236/c896dc40-44bf-11e7-8a26-19f5e7c4588e.png)

## 4. _Sprint_ Backlog   

A Milestone desta Sprint encontra-se neste [link](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/milestone/5)

-------

**US04** - Remover Usuário _(dívida técnica)_

Eu, como **administrador**, desejo **remover um usuário do sistema** para **desvinculá-lo do contexto do aplicativo**.

#### Critérios de aceitação

- Ao exibir os detalhes de um usuário da lista, exibir o botão de "remover";
- Botão "remover" exclui todas as informações desse usuário da base de dados,
- Botão "voltar", leva à lista de todos os usuários cadastrados.
 

**Pontos:** 2

**Responsáveis:** Vitor Bertulucci, Arthur

-------

**US05** - Visualizar informações de usuário _(dívida técnica)_

Eu, como **administrador**, desejo **visualizar um usuário do sistema** para **ter acesso às informações detalhadas** do mesmo.  

#### Critérios de aceitação

- Ao clicar em um usuário específico cadastrado, uma nova página abrirá exibindo os dados à ele relacionados, de forma detalhada.
- Tipos de usuário devem ser diferenciados (Administrador, Coordenador)
- Botão "voltar", leva à lista de todos os usuários cadastrados.     

**Pontos:** 3

**Responsáveis:** Vitor Bertulucci, Arthur

-------

**US08** - Remover Fórum _(dívida técnica)_    

Eu, como **administrador**, desejo **remover fórum** para **cancelar possível fórum**.    

#### Critérios de aceitação

- Na página de detalhes do fórum, exibir o botão de 'deletar';   
- Ao clicar no botão deletar forum, exibir mensagem de alerta pedindo a confirmação;   
- Ao deletar um fórum, retornar à lista de fóruns existentes.     

**Pontos:** 3

**Responsáveis:** Lucas, Thiago

-------

**US11** - Visualizar Formulário

Eu, como **administrador**, desejo **visualizar formulário** para **ter acesso às informações detalhadas do formulário** específico.    

#### Critérios de aceitação
- Deve exibir as informações corretas do formulário selecionado;
- Controlar acesso às opções de editar e remover para administrador;
- Botão de submeter formulário no final de todas as questões.

**Pontos:** 8

**Responsáveis:** Vitor Bertulucci, Felipe, Arthur

-------
**US39** - Remover Relacionamento Forum-Formulário

Eu, como **desenvolvedor**, desejo **alterar a API** para que os **formulários possam ser criados sem a necessidade do fórum**.

#### Critérios de aceitação

- A aplicação deve permitir a criação de formulários sem a necessidade de fórum;
- A aplicação deve tratar formulário e fórum como entidades separadas e independentes.

**Pontos:** 3

**Responsáveis:** Danilo, Arthur, Mariana

-------

**US40** - Notificar Usuário

<p align="justify">Eu, como <b>usuário</b>, desejo <b>receber notificação</b> a respeito do próximo fórum, para <b>me manter informado a respeito das datas de ocorrência</b> dos mesmos e tratando-se a respeito dos formulários desejo ser notificado quando forem alterados/criados.</p>

#### Critérios de aceitação

- A funcionalidade deve notificar o usuário quando um novo fórum for criado;
- A funcionalidade deve notificar o usuário quando um novo formulário for criado/alterado;
- A funcionalidade deve ser clicável levando o usuário para a respectiva tela. 

**Pontos:** 13

**Responsáveis:** Romeu, Vitor Falcao

-------

**US42** - Listar Formulários   

Eu, como **administrador**, desejo **listar formulários existentes** para ter o **controle de todos os formulários do sistema**.    

#### Critérios de aceitação
- Todos os formulários existentes no sistema devem aparecer nesta tela;
- Em cada item da lista, deve existir o título do formulário e uma opção para ver os detalhes do formulário correspondente;
- O opção para ver os detalhes leva a uma tela com mais informações para o formulário correspondente.

**Pontos:** 1

**Responsáveis:** Clarissa, Breno    

-------

**US43** - Data de Vencimento de um Formulário _(adicionado)_

Eu, como **desenvolvedor**, desejo **alterar a API** para que **formulários criados tenham data de vencimento**.

### Critérios de aceitação
- A aplicação deve permitir a criação de formulários com data de vencimento.   

**Pontos:** 3

**Responsáveis:** Arthur, Mariana, Danilo   

---

## 5. Pontuação da _Sprint_  

| **Tipo de Ponto** | **Pontos** |
|:--:|:--:|
| Planejados | 25 |
| Dívida Técnica | 8 |
| Adicionados | 3 |
| **TOTAL** | **39** |  