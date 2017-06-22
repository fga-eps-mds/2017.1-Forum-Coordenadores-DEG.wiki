## 1. Objetivo da _Sprint_ 1

<p align="justify">Esta <i>Sprint</i> tem como objetivo:</p>

- Integrar API com o aplicativo
- Melhorias relacionadas a interface
- Adicionar funcionalidades relacionadas a fórum e presença de coordenadores
- Adicionar funcionalidades relacionadas a usuários

## 2. Papéis

| <img src="http://i.imgur.com/eNq6Tk5.png" width="200" height="200"/> | <img src="http://i.imgur.com/DH0kYBE.png" width="200" height="200"/> | <img src="http://i.imgur.com/eeP0CNg.png" width="200" height="200"/> |
|:--:|:--:|:--:|
| **Scrum Master** | **Tracker** | **Product Owner** |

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

| Data de Início | 06/05/2017 |
|:--|:--:|
| **Data de Término** | **13/05/2017** |
| **Duração** | **7 dias** |

## 3. Pareamento

![Pareamento-Sprint-1](http://i.imgur.com/0RtO2WL.png)

## 4. Sprint Backlog

A Milestone desta Sprint encontra-se neste [link](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/milestone/2)

-------

**US04** - Eu, como **administrador**, desejo **remover um usuário do sistema** para **desvinculá-lo do contexto do aplicativo**.

#### Critérios de aceitação
- Ao exibir os detalhes de um usuário da lista, exibir o botão de "remover";
- Botão "remover" exclui todas as informações desse usuário da base de dados.
- Botão "voltar", leva à lista de todos os usuários cadastrados.

**Pontos:** 2

**Responsáveis:** Lucas Rufino, Mariana e Breno

-------

**US05** - Eu, como **administrador**, desejo **visualizar um usuário do sistema** para **ter acesso às informações detalhadas do mesmo**.

#### Critérios de aceitação
- Ao clicar em um usuário específico cadastrado, uma nova página abrirá exibindo os dados à ele relacionados, de forma detalhada.
- Tipos de usuário devem ser diferenciados (Administrador, Coordenador)
- Botão "voltar", leva à lista de todos os usuários cadastrados.

**Pontos:** 3

**Responsáveis:** Lucas Rufino, Mariana e Breno

-------

**US08** - Eu, como **administrador**, desejo **remover fórum** para **cancelar possível fórum**.

#### Critérios de aceitação
- Na página de detalhes do fórum, exibir o botão de 'deletar';
- Ao deletar um fórum, retornar à lista de fóruns existentes.

**Pontos:** 3

**Responsáveis:** Lucas Rufino, Mariana e Breno

-------

**US09** - Eu, como **coordenador**, desejo **informar presença** para **contribuir com levantamento de dados de comparecimento nos fóruns**.

#### Critérios de aceitação
- A informação de presença deve ser salva ao se clicar o respectivo botão na página de fórum.
- Deve haver apenas um botão para confirmação de presença
- O botão deve mudar seu comportamento para cancelar presença caso o usuário tenha a presença confirmada
- O número de usuários que confirmaram presença deve ser mantido.
- Ao se cancelar a presença, a informação deve ser removida dos mecanismos de persistência (banco local/API).

**Pontos:** 3

**Responsáveis:** Danilo e Felipe

-------

**US 20** - Eu como **desenvolvedor** desejo **integrar a API com o sistema** para **conseguir persistir o bancos de dados de maneira remota.**

#### Critérios de aceitação
- O sistema deve ler e gravar dados no servidor.
- O sistema deve apresentar erros quando não conseguir se conectar ao servidor.

**Pontos:** 1

**Responsáveis:** Danilo e Felipe

-------

**US21** - Eu, como **desenvolvedor**, desejo **refatorar a view da tela inicial**, para **melhorar sua usabilidade**.

#### Critérios de aceitação
- Tocar no botão "+" da tela inicial expande o menu e exibe botões de cadastrar usuário, criar fórum e criar formulário.
- Os botões levam às telas de suas respectivas funções.

**Pontos:** 5

**Responsáveis:** Clarissa e Romeu

-------

**US22** - Eu, como **desenvolvedor**, desejo refatorar a view do menu do **administrador**, para melhorar sua **usabilidade.**.

#### Critérios de aceitação
- A tela inicial deve conter os seletores de opções;
- As ações a serem realizadas devem estar linkadas com as respectivas atividades.

**Pontos:** 3

**Responsáveis:** Clarissa e Romeu

-------

**US31** - Eu, como **desenvolvedor**, desejo **criar métodos requisição de forúm** para **acessar, salvar e atualizar dados em persistência global**.

#### Critérios de aceitação
- A API deve conter a controller de Fórum com os métodos de requisição HTTP.
- A API deve responder a requisição no formato JSON.

**Pontos:** 5

**Responsáveis:** Thiago e Vitor Bertulucci

-------

**US33** - Eu, como **desenvolvedor**, desejo **refatorar o login**, para **melhorar sua estabilidade**.

#### Critérios de aceitação
- Mensagem de sucesso de login.
- Mensagem de erro com indicação de padrão de senha.

**Pontos:** 5

**Responsáveis:** Vitor Falcão e Arthur

---

## 5. Pontuação da _Sprint_

| **Tipo de Ponto** | **Pontos** |
|:--:|:--:|
| Planejados | 25 |
| Dívida Técnica | 0 |
| História Técnica | 5 |
| Adicionados | 0 |
| **TOTAL** |**30** |
