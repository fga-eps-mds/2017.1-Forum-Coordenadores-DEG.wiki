## 1. Objetivo da _Sprint_ 3

<p align="justify">Esta <i>Sprint</i> tem como objetivo:</p>

- Sanar dívidas técnicas;
- Aumentar a cobertura de testes;
- Diminuir os riscos do projeto.

## 2. Papéis

| <img src="http://i.imgur.com/eeP0CNg.png" width="200" height="200"/> | <img src="http://i.imgur.com/NGzSvHG.png" width="200" height="200"/> |
|:--:|:--:|
| **Scrum Master** | **Product Owner** |

| Time de Desenvolvimento |
|:--:|
| Danilo Barros |
| Thiago Moreira |
| Arthur Assis |
| Breno Mariz |
| Clarissa Borges |
| Felipe Hargreaves |
| Mariana Pícolo |
| Romeu Carvalho |
| Vitor Falcão |

## 3. Tamanho da _Sprint_

| Data de Início | 20/05/2017 |
|:--|:--:|
| **Data de Término** | **27/05/2017** |
| **Duração** | **7 dias** |

## 3. Pareamento

![pareamento sprint 3](https://cloud.githubusercontent.com/assets/17709034/26516766/2c6b176e-4262-11e7-9bd5-6d13444b5e05.png)

## 4. _Sprint_ Backlog

A Milestone desta Sprint encontra-se neste [link](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/milestone/4)

-------

**US08** - Remover fórum (dívida técnica)

Eu, como **administrador**, desejo remover fórum para cancelar possível fórum.

#### Critérios de aceitação
- Na página de detalhes do fórum, exibir o botão de 'deletar';
- Ao clicar no botão deletar forum, exibir mensagem de alerta pedindo a confirmação;
- Ao deletar um fórum, retornar à lista de fóruns existentes.

#### Dívida técnica ####
 - Fazer teste de aceitação;
 - Fazer testes unitários.


**Pontos:** 3

**Responsáveis:** Arthur, Mariana 

-------

**US05** - Visualizar informações de usuário (dívida técnica)

Eu, como **administrador**, desejo visualizar um usuário do sistema para ter acesso às informações detalhadas do mesmo.

#### Critérios de aceitação
- Ao clicar em um usuário específico cadastrado, uma nova página abrirá exibindo os dados à ele relacionados, de forma detalhada.
- Tipos de usuário devem ser diferenciados (Administrador, Coordenador)
- Botão "voltar", leva à lista de todos os usuários cadastrados.

#### Dívida técnica ####
 - Fazer teste de aceitação;
 - Fazer testes unitários.

**Pontos:** 3

**Responsáveis:** Breno, Vitor Falcão

-------

**US100** - Testes API (dívida técnica)

Eu, como **desenvolvedor**, desejo elaborar testes na API para garantir a persistência dos dados.

#### Critérios de aceitação

- Testar métodos de coordenador;
- Testar métodos de administrador;
- Testar métodos de fórums;
- Testar relação n:m;

**Pontos:** 5

**Responsáveis:** Danilo, Thiago

-------

**US34** - Refatorar View de Coordenador (dívida técnica)

Eu, como **desenvolvedor**, desejo **refatorar a view de coordenador**, para **melhorar sua usabilidade**.

#### Critérios de aceitação

- A funcionalidade deve exibir X campos
- A funcionalidade deve ter um boneco rosa na tela 
- A funcionalidade deve responder em menos de 0.0042 ms

**Pontos:** 1

**Responsáveis:** Clarissa, Felipe

-------

**US32** - Métodos da API para formulários (dívida técnica)

Eu, como **desenvolvedor**, desejo criar métodos requisição para formulário para acessar, salvar e atualizar dados em persistência global.

#### Critérios de aceitação

- Rota de formulários deve conter as requisições básicas;
- Rota de formulário deve poder criar relacionamento com Forum;
- Rota de formulário deve poder criar relacionamento com Coordenador.

**Pontos:** 3

**Responsáveis:** Danilo, Thiago

-------


**US35** - Testes de Aceitação (dívida técnica)

Eu, como **desenvolvedor**, desejo realizar testes de aceitação, para garantir que o aplicativo esteja com todas as funcionalidades corretas.

#### Critérios de aceitação

- A aplicação deverá possuir os arquivos necessários para a realização dos testes;
- A aplicação deverá conter um teste de aceitação realizado e funcionando;
- A aplicação deverá conter testes como exemplos para serem seguidos pelos outros usuários.

**Pontos:** 5

**Responsáveis:** Lucas, Romeu

-------


**US02** - Editar usuário

Eu, como **administrador**, desejo editar usuários para atualizar e corrigir dados dos coordenadores e administradores.

#### Critérios de aceitação

- Todos os dados devem estar preenchidos para que a atualização possa ser concluída.
- Deve haver a verificação de email válido.
- Deve haver a verificação de senha válida.
- Deve haver a verificação de matricula válida.
- Após o preenchimento de todos os dados a atualização poderá ser concluída apertando-se o botão editar.

**Pontos:** 5

**Responsáveis:** Arthur, Mariana

---
### Histórias Técnicas

**US38** - Refatorar Teste de Validar Campos

Eu como **desenvolvedor**, desejo refatorar os testes de validar os campos de cadastro de usuário para garantir a qualidade do código.

#### Critérios de aceitação

- A aplicação deverá conter testes unitários realizados e funcionando.

**Pontos:** 1

**Responsáveis:** Mariana, Arthur

-------

## 5. Pontuação da _Sprint_

| **Tipo de Ponto** | **Pontos** |
|:--:|:--:|
| Planejados | 5 |
| Dívida Técnica | 20 |
| História Técnica | 1 |
| Adicionados | 0 |
| **TOTAL** | **26** |
