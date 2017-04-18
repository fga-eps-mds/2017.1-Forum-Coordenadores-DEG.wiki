# Especificação dos Casos de Uso

### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 23/03/2017 | 0.0    | Criação do Documento | Breno Mariz       |
| 23/03/2017 | 0.1    | UC8, UC9 e UC12      | Romeu Carvalho    |
| 23/03/2017 | 0.2    | UC3 e UC5            | Clarissa Borges   |
| 24/03/2017 | 0.3    | UC2 e UC4            | Felipe Hargreaves |
| 24/03/2017 | 0.4    | UC14, UC15 e UC16    | Mariana Pícolo    |
| 25/03/2017 | 0.5    | UC10, UC11 e UC13    | Vitor Falcão      |
| 25/03/2017 | 0.6    | UC1, UC6 e UC7       | Breno Mariz       |
| 27/03/2017 | 0.7    | UC17, UC18 e UC19    | Arthur Assis      |
| 14/04/2017 | 0.8    | Refatoração do documento | Clarissa Borges |

------
# Introdução
<p align = "justify">
Este documento possui a finalidade de detalhar os casos de uso de forma a definir cada ação que o usuário pode tomar dentro do fluxo do programa. Dessa forma é possível entender de forma geral todos os caminhos que o usuário pode tomar.
</p>

# Índice

 [**Sistema de Usuários**](#sistema-de-usuários)

- [UC1 - Cadastrar Usuário](#uc1---cadastrar-usuário)

- [UC2 - Listar Usuários](#uc2---listar-usuários)

- [UC3 - Editar Usuário](#uc3---editar-usuário)

- [UC4 - Remover Usuário](#uc4---remover-usuário)

- [UC5 - Visualizar Usuário](#uc5---visualizar-usuário)

- [UC6 - Efetuar Login](#uc6---efetuar-login)

- [UC7 - Alterar Senha](#uc7---alterar-senha)

<br />

[**Sistema de Fóruns**](#sistema-de-fóruns)

- [UC8 - Criar Fórum](#uc8---criar-fórum)

- [UC9 - Visualizar Fórum](#uc9---visualizar-fórum)

- [UC10 - Editar Fórum](#uc10---editar-fórum)

- [UC11 - Remover Fórum](#uc11---remover-fórum)

- [UC12 - Listar Fóruns](#uc12---listar-fóruns)

- [UC13 - Confirmar Presença](#uc13---confirmar-presença)


<br />

[**Sistema de Formulários**](#sistema-de-formulários)

- [UC14 - Criar Formulário](#uc14---criar-formulário)

- [UC15 - Visualizar Formulários](#uc15---visualizar-formulários)

- [UC16 - Editar Formulário](#uc16---editar-formulário)

- [UC17 - Remover Formulário](#uc17---remover-formulário)

- [UC18 - Visualizar Resultados](#uc18---visualizar-resultados)

- [UC19 - Responder Formulário](#uc19---responder-formulário)

<br />

***
<br />

# Sistema de Usuários

## UC1 - Cadastrar Usuário

[Clique aqui para voltar ao índice](#Índice)

<br />

**Descrição:** Permite que novos usuários sejam cadastrados

**Ator Primário:** Administrador

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* O cadastro com sucesso de um novo coordenador no sistema.

**Fluxo principal:**

O fluxo principal começa quando o ator seleciona a opção de cadastrar um novo coordenador de curso no sistema.

    1. O ator acessa a página principal do aplicativo.
    2. O ator acessa a página de cadastro de novos usuários.
    3. O ator fornece as informações requisitadas pelo sistema.
    4. O sistema realiza a validação dos dados.[Ver FE01, Ver FE02]
    5. O sistema cadastra um novo usuário.
    6. O sistema confirma o cadastro com sucesso.
    7. O fluxo principal termina.

<br />

**Fluxo exceção FE01: Usuário já existente**

O fluxo de exceção FE01 começa quando os dados fornecidos pelo ator correspondem aos dados de um usuário já cadastrado.

    1. O sistema retorna uma mensagem de erro ao usuário informando que esse usuário já possui um cadastro válido.
    2. O sistema passa para o 3° passo do fluxo principal.

<br />

**Fluxo exceção FE02: Dados inválidos**

O fluxo de exceção FE02 começa quando o tipo dos dados fornecidos pelo ator não são válidos.

    1. O sistema retorna uma mensagem de erro ao usuário informando que os dados inseridos não são válidos.
    2. O sistema passa para o 3° passo do fluxo principal.

<br />
<br />

## UC2 - Listar Usuários

**Descrição:** Esse caso de uso exibe a relação de todos os usuários cadastrados no sistema.

**Ator Primário:** Administrador.

**Pré-Condições:**
* O usuário deve ter acesso à internet*;
* O usuário deve estar logado no sistema.

**Pós-condições:**
* O sistema deve exibir a relação de todos os usuários cadastrados.

**Fluxo Principal:**

    1. O caso de uso começa quando o usuário seleciona a opção "Usuários" no menu principal.  
    2. O sistema exibe uma lista com todos os usuários cadastrados no sistema.  
    3. O caso de uso se encerra.

## UC3 - Editar Usuário

**Descrição:** Permite que os dados de um usuário sejam editados.

**Ator Primário:** Administrador.

**Pré-condição:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* A atualização dos dados de um usuário.

**Fluxo principal:**

O fluxo principal começa quando o ator seleciona a opção de editar um usuário.

    1. O ator acessa a página principal do aplicativo.
    2. O ator acessa a página de listar novos usuários.
    3. O sistema lista os usuários presentes no banco de dados.
    4. O ator busca um usuário ou seleciona um usuário da lista. [Ver FE01]
    5. O sistema mostra os detalhes do usuário.
    6. O ator seleciona a opção de editar os dados.
    7. O sistema exibe os campos que podem ser editados.
    8. O ator faz as modificações desejadas e envia o formulário para o sistema.
    9. O sistema valida os dados. [Ver FE02]
    10. O sistema exibe uma mensagem confirmando que a edição foi realizada.
    11. O sistema volta para o 5° passo.
    12. O fluxo principal termina.

<br />

**Fluxo exceção FE01: Usuário a ser buscado não existe**

O fluxo de exceção FE01 começa quando o ator busca por um usuário e os dados inseridos na busca não correspondem a nenhum dado do sistema.

    1. O sistema exibe uma mensagem ao ator dizendo que não há nenhum usuário correspondente à busca.
    2. O sistema passa para o 8° passo do fluxo principal.

<br />

**Fluxo exceção FE02: Dados inválidos**

O fluxo de exceção FE02 começa quando o tipo dos dados fornecidos pelo ator não são válidos.

    1. O sistema retorna uma mensagem de erro ao usuário informando que os dados inseridos não são válidos.
    2. O sistema passa para o 3° passo do fluxo principal.
<br />
<br />

## UC4 - Remover Usuário

**Descrição:** Este caso de uso remove do sistema o usuário selecionado e toda informação relacionada a ele.

**Ator Primário:** Administrador.

**Pré-Condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema;  
* O usuário deve estar na exibição de listagem de usuários (Ver PE01).  

**Pós-Condições**
* O sistema retornará à exibição de listagem de usuários.
* As informações do usuário selecionado não existem mais no banco de dados.

**Fluxo Principal:**

    1. O caso de uso é iniciado quando o usuário seleciona a opção "Remover" referente a um usuário do sistema.  
    2. O sistema exibe uma janela de confirmação. (Ver FA01)
    3. O usuário selecionado é removido do sistema.
    4. O sistema retorna para a listagem de usuários, já não exibindo o usuário removido.
    5. O caso de uso termina.

**Fluxos Alternativos:**

FA01 - O usuário cancela o procedimento

    1. Na janela de confirmação o usuário seleciona a opção "Cancelar".  
    2. O sistema retorna para a listagem de usuários.  
    3. As informações do usuário selecionado permanecem no sistema.  
    4. O caso de uso é encerrado.  

**Pontos de Extensão:**

* PE01 - Listar Usuários

    Para selecionar a opção de remoção e o caso de uso ser realizado, deverá ser extendido o caso de uso UC2 - Listar Usuários.

## UC5 - Visualizar Usuário

**Descrição:** Permite que dados detalhados de um usuário sejam vistos.

**Ator Primário:** Administrador.

**Pré-condição:**
* O usuário deve ter acesso à internet*;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* Os dados detalhados de um usuário são exibidos ao ator pelo sistema.

**Fluxo principal:**

O fluxo principal começa quando o ator lista os usuários e escolhe um usuário para exibir detalhes.

    1. O ator acessa a página principal do aplicativo.
    2. O ator acessa a página de listar novos usuários.
    3. O sistema lista os usuários presentes no banco de dados.
    4. O ator busca um usuário ou seleciona um usuário da lista. [Ver FE01]
    5. O sistema mostra os detalhes do usuário.
    6. O fluxo principal termina.

<br />

**Fluxo exceção FE01: Usuário a ser buscado não existe**

O fluxo de exceção FE01 começa quando o ator busca por um usuário e os dados inseridos na busca não correspondem a nenhum dado do sistema.

    1. O sistema exibe uma mensagem ao ator dizendo que não há nenhum usuário correspondente à busca.
    2. O sistema passa para o 4° passo do fluxo principal.

<br />
<br />
<br />


## UC6 - Efetuar Login

[Clique aqui para voltar ao índice](#Índice)

<br />

**Descrição:** Permite que um usuário cadastrado efetue login no sistema.

**Ator Primário:** Coordenador de curso.

**Ator Secundário:** Administrador.

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O ator deve estar cadastrado no sistema.

**Pós-condição:**
* O usuário estará logado no sistema que exibirá a página inicial.

**Fluxo principal:**

O fluxo principal começa quando o ator acessa a página inicial do aplicativo sem estar logado no sistema.

    1. O ator acessa a página inicial do aplicativo sem estar logado.
    2. O sistema solicita os dados do usuário.
    3. O ator fornece as informações requisitadas pelo sistema.
    4. O sistema realiza a validação dos dados.[Ver FE01]
    5. O sistema efetua o login do usuário.
    6. O sistema confirma o login com sucesso.
    7. O fluxo principal termina.

<br />

**Fluxo exceção FE01: Usuário não encontrado**

O fluxo de exceção FE01 começa quando os dados fornecidos pelo ator não correspondem aos dados de um usuário já cadastrado.

    1. O sistema retorna uma mensagem de erro ao usuário informando que os dados fornecidos não correspondem a um usuário válido.
    2. O sistema passa para o 2° passo do fluxo principal.

<br />

## UC7 - Alterar Senha

[Clique aqui para voltar ao índice](#Índice)

<br />

**Descrição:** Permite que um usuário logado no sistema altere a sua senha.

**Ator Primário:** Coordenador de curso.

**Ator Secundário:** Administrador.

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* A senha do usuário será alterada no sistema.

**Fluxo principal:**

O fluxo principal começa quando o ator seleciona a opção de alterar senha no sistema.

    1. O ator acessa a página de alteração de senha.
    2. O sistema solicita os dados do ator.
    3. O ator fornece as informações requisitadas pelo sistema.
    4. O sistema realiza a validação dos dados.[Ver FE01]
    5. O sistema solicita a nova senha do usuário.
    6. O ator fornece a nova senha.
    7. O sistema realiza a validação da nova senha.[Ver FE02]
    8. O sistema solicita a repetição da nova senha do usuário.
    9. O ator fornece a nova senha novamente.
    10. O sistema confere a senha.[Ver FE03]
    11. O sistema altera a senha do ator.
    12. O sistema informa que a senha foi alterada.
    13. O fluxo principal termina.

<br />

**Fluxo exceção FE01: Dados incorretos**

O fluxo de exceção FE01 começa quando os dados fornecidos pelo ator não correspondem aos dados associados a sua conta.

    1. O sistema retorna uma mensagem de erro ao usuário informando que os dados fornecidos não correspondem aos dados associados a sua conta.
    2. O sistema passa para o 2° passo do fluxo principal.

<br />

**Fluxo exceção FE02: Senha inválida**

O fluxo de exceção FE02 começa quando a nova senha fornecidos pelo ator é inválida.

    1. O sistema retorna uma mensagem de erro ao usuário informando a nova senha fornecidos pelo ator é inválida.
    2. O sistema passa para o 5° passo do fluxo principal.

<br />

**Fluxo exceção FE03: Repetição da nova senha incorreta**

O fluxo de exceção FE02 começa quando a nova senha fornecidos pelo ator não é repetida corretamente.

    1. O sistema retorna uma mensagem de erro ao usuário informando a nova senha fornecidos pelo ator não foi repetida corretamente.
    2. O sistema passa para o 5° passo do fluxo principal.

<br />
<br />


# Sistema de Fóruns

## UC8 - Criar Fórum
[Clique aqui para voltar ao índice](#Índice)


<br />

**Descrição:** Permite que novos fóruns sejam marcados.

**Ator Primário:** Administradores.

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* A marcação de um novo fórum com sucesso.

**Fluxo principal:**

O fluxo principal começa quando o ator seleciona a opção de criar fórum.

    1. O ator acessa a página principal do aplicativo.
    2. O ator acessa a página de criação de fórum.
    3. O ator fornece as informações requisitadas pelo sistema.
    4. O sistema realiza a validação dos dados. [Ver FE01, Ver FE02, Ver FE03].
    5. O sistema cria um novo fórum.
    6. O sistema confirma a criação com sucesso.
    7. O fluxo principal termina.


<br />

**Fluxo exceção FE01: Usuário não Permitido.**

O fluxo de exceção FE01 começa o usuário tenta acessar a página de criação, mas não possui a permissão necessária.

    1. O sistema retorna uma mensagem de erro ao usuário informando que este não possui a permissão necessária.
    2. O sistema passa para o 1° passo do fluxo principal.

<br />

**Fluxo exceção FE02: Fórum já existente.**

O fluxo de exceção FE02 começa quando os dados fornecidos pelo ator correspondem aos dados de um fórum já cadastrado.

    1. O sistema retorna uma mensagem de erro ao usuário informando que esse fórum já está agendado.
    2. O sistema passa para o 3° passo do fluxo principal.
<br />

**Fluxo exceção FE03: Dados Inválidos.**

O fluxo de exceção FE03 começa quando os tipos dos dados fornecidos pelo ator não são válidos.

    1. O sistema retorna uma mensagem de erro ao usuário informando que os dados inseridos não são válidos.
    2. O sistema passa para o 3° passo do fluxo principal.

<br />
<br />

## UC9 - Visualizar Fórum

[Clique aqui para voltar ao índice](#Índice)


<br />

**Descrição:** Permite a visualização de fóruns que estão marcados.  

**Ator Primário:** Administrador e coordenadores.

**Pré-condições:**
* O usuário deve ter acesso à internet*;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* O aplicativo deve mostrar todos os fóruns que ainda estão para acontecer.

**Fluxo principal:**

O fluxo principal começa quando o ator seleciona a opção de visualizar fórum.

    1. O ator acessa a página principal do aplicativo.
    2. O ator acessa a página de visualizar fórum.
    3. O sistema mostra os todos os fóruns que estão marcados.
    4. O fluxo principal termina.

<br />
<br />

## UC10 - Editar Fórum
[Clique aqui para voltar ao índice](#Índice)

<br />

**Descrição:** Permite que o administrador edite as informações do fórum.

**Ator Primário:** Administrador.

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* Edição nas informações do fórum.

**Fluxo principal:**
O fluxo começa quando o coordenador está visualizando um fórum.

    1. O botão de edição é pressionado.
    2. Acesso à página de edição do fórum.
    3. As edições são confirmadas. [Ver FE01]
    4. Usuário redirecionado para página do fórum editado.
    5. Mensagem de confirmação de sucesso de alteração.
    6. Fim do fluxo principal.

<br />

**Fluxo exceção FE01: Edição Cancelada.**

O fluxo de exceção FE01 caso as edições feitas pelo ator sejam canceladas ao invés de confirmadas.

    1. Não há atualização no sistema.
    2. Mensagem falando que houve cancelamento das alterações.
    3. Retorno à página do fórum.
    4. Fim do fluxo principal.

<br />
<br />

## UC11 - Remover Fórum

[Clique aqui para voltar ao índice](#Índice)

<br />

**Descrição:** Permite que o administrador remova o fórum do sistema.

**Ator Primário:** Administrador.

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* Exclusão do fórum.

**Fluxo principal:**
O fluxo começa quando o administrador está visualizando um fórum.

    1. O administrador aperta o botão de edição.
    2. A página para edição do fórum é acessada.
    3. Botão de exclusão pressionado. [Ver FE01]
    4. Sistemas atualizados com novas informações.
    5. Usuário redirecionado para página de visualização de fóruns.
    6. Mensagem de confirmação de sucesso na exclusão de fórum.
    7. Fim do fluxo principal.

<br />

**Fluxo exceção FE01: Exclusão Cancelada.**

O fluxo de exceção FE01 caso a exclusão seja cancelada ao invés de confirmada.

    1. Retorno à página da fórum.
    2. Mensagem de confirmação do cancelamento.
    3. Fim do fluxo principal.

<br />
<br />

## UC12 - Listar Fóruns

[Clique aqui para voltar ao índice](#Índice)


<br />

**Descrição:** Permite a visualização do histórico de fóruns.   

**Ator Primário:** Administradores e coordenadores.

**Pré-condições:**
* O usuário deve ter acesso à internet*;
* O usuário deve estar logado no sistema.

**Pós-condição:**
* A visualização do histórico com sucesso.

**Fluxo principal:**

O fluxo principal começa quando o ator seleciona a opção de abrir histórico de fóruns.

    1. O ator acessa a página principal do aplicativo.
    2. O ator acessa a página de visualização de histórico de fóruns. [Ver FE01]
    3. O sistema mostra o histórico de fóruns.
    4. O fluxo principal termina.

<br />

**Fluxo exceção FE01: Usuário não Permitido.**

O fluxo de exceção FE01 começa o usuário tenta acessar a página de histórico, mas não possui a permissão necessária.

    1. O sistema retorna uma mensagem de erro ao usuário informando que este não possui a permissão necessária.
    2. O sistema passa para o 1° passo do fluxo principal.

<br />
<br />

## UC13 - Confirmar Presença

[Clique aqui para voltar ao índice](#Índice)

<br />

**Descrição:** Permite que o usuário confirme presença em um fórum.

**Ator Primário:** Coordenador de Graduação.

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema;

**Pós-condição:**
* Coordenador confirmado no fórum.

**Fluxo principal:**
O fluxo começa quando o coordenador está visualizando um fórum.

    1. O sistema verifica a situação do usuário em relação ao fórum. [Ver FE01]
    2. O coordenador confirma a presença.
    3. O sistema atualiza as informações.
    4. Botão de confirmação altera estado para selecionado.
    5. Mensagem de confirmação de que presença foi confirmada.
    6. Fim do fluxo principal.

<br />

**Fluxo exceção FE01: Coordenador Já Confirmado.**

O fluxo de exceção FE01 acontece caso o coordenador já tenha se confirmado anteriormente ao fórum selecionado.

    1. A página do fórum se mantém com o botão de confirmação já selecionado.
    2. Mantém na página de fórum.
    3. Fim do fluxo principal.

<br />
<br />

# Sistema de Formulários

[Clique aqui para voltar ao índice](#Índice)

## UC14 - Criar Formulário
[Clique aqui para voltar ao índice](#Índice)

<br />

**Descrição:** Este caso de uso permite a criação de um novo formulário.   

**Ator Primário:** Administrador    

**Pré-condições:**    
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.    

**Pós-condição:**    
* Um novo formulário adicionado e o sistema retorna ao menu principal.    

**Fluxo principal:**    

    1. O administrador seleciona a opção de criar um novo formulário no menu principal.   
    2. O sistema exibe a página de criação de formulário.   
    3. O administrador fornece as informações requisitadas pelo sistema.   
    4. O sistema realiza a validação dos dados. [Ver FE01].   
    5. O sistema cadastra um novo formulário.   
    6. O caso de uso se encerra.   
<br />

**Fluxo exceção FE01: Dados inválidos**   

O fluxo de exceção FE01 começa quando o tipo dos dados fornecidos pelo administrador não são válidos.   

    1. O sistema retorna uma mensagem de erro ao administrador, informando que os dados inseridos não são válidos.     
    2. O sistema volta para o 3° passo do fluxo principal.


## UC15 - Visualizar Formulários
[Clique aqui para voltar ao índice](#Índice)
 <br />

**Descrição:** Este caso de uso permite a visualização de formulários existentes.  
  
**Ator Primário:** Administrador e Coordenador     

**Pré-condições:**
* O usuário deve ter acesso à internet*;
* O usuário deve estar logado no sistema.

**Pós-condição:**    
* O sistema deve mostrar todos os formulários existentes.    

**Fluxo principal:**    

     1. O caso de uso começa quando o usuário seleciona a opção de visualizar formulários.     
     2. O sistema exibe todos os formulários existentes. [Ver FE01][Ver PE01]    
     3. O caso de uso se encerra.    
 <br />

**Ponto de Extensão PE01: Editar Formulário**    

    Extensão do caso de uso “Visualizar formulário”, que permite a edição de um formulário existente.   

      1. O usuário preenche os campos que deseja atualizar.   
      2. O sistema atualiza os campos preenchidos.     
      3. O caso de uso se encerra.    

**Fluxo exceção FE01: Caso não exista nenhum formulário**    

      1. O sistema retorna uma mensagem ao usuário, informando que não existem formulários cadastrados.    
      2. O sistema passa para o 3° passo do fluxo principal.    


## UC16 - Editar Formulário
[Clique aqui para voltar ao índice](#Índice)
<br />

**Descrição:** Este caso de uso permite a edição de um formulário existente.    

**Ator Primário:** Administrador     

**Pré-condições:**   
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema.

**Pós-condição:**    
* O sistema deve verificar e validar os novos dados.    

  **Fluxo principal:**    

      1. O caso de uso começa quando o administrador seleciona a opção de editar formulário.     
      2. O sistema exibe a página de edição de formulário.    
      3. O administrador realiza as alterações desejadas. [Ver FE01]   
      4. O sistema atualiza as alterações feitas pelo administrador.   
      5. O caso de uso se encerra.    
<br />

  **Fluxo exceção FE01: Dados inválidos**    

O fluxo de exceção FE01 começa quando o tipo dos dados fornecidos pelo administrador não são válidos.   

      1. O sistema retorna uma mensagem de erro, informando ao administrador que os dados inseridos não são válidos.    
      2. O sistema passa para o 3° passo do fluxo principal.    


## UC17 - Remover Formulários
[Clique aqui para voltar ao índice](#Índice)
 <br />

**Descrição:** Permite a remoção de formulários do sistema.

**Ator Primário:** Administrador.

**Pré-Condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema;  
* O usuário deve estar na tela de exibição de listagem de formulários (Ver PE01).  

**Pós-Condições**
* O sistema retornará à exibição de listagem de formulários;
* As informações do formulário selecionado não existem mais no banco de dados.

**Fluxo Principal:**

    1. O caso de uso é iniciado quando o usuário seleciona a opção "Remover" referente a um formulário do sistema.  
    2. O sistema exibe uma janela de confirmação. (Ver FE01)
    3. O formulário selecionado é removido do sistema.
    4. O sistema retorna para a listagem de formulários, já não exibindo o formulário removido.
    5. O caso de uso termina.  

**Ponto de Extensão PE01:  Listar Usuários**

    Para selecionar a opção de remoção e o caso de uso ser realizado, deverá ser extendido o caso de uso UC16 - Visualizar formulários.

**Fluxo exceção FE01: O usuário cancela o procedimento**

    1. Na janela de confirmação o ator seleciona a opção "Cancelar".  
    2. O sistema retorna para a listagem de formulários.  
    3. As informações do formulário selecionado permanecem no sistema.  
    4. O caso de uso é encerrado.


## UC18 - Visualizar Resultados
[Clique aqui para voltar ao índice](#Índice)

**Descrição:** Este caso de uso permite a visualização de estatísticas à respeito dos formulários respondidos.  
  
**Ator Primário:** Administrador e Coordenador     

**Pré-condições:**   
* O usuário deve ter acesso à internet*;
* O usuário deve estar logado no sistema.  

**Pós-condição:**    
* O sistema deve mostrar todos os formulários existentes.

**Fluxo principal:**    

     1. O caso de uso começa quando o usuário seleciona a opção de visualizar "Resultados" referente à um formulário do sistema.     
     2. O sistema exibe todos os gráficos com estatísticas referente aos dados do formulário. [Ver FE01]
     3. O caso de uso se encerra.    
 <br />

**Fluxo exceção FE01: Caso ninguém tenha respondido o formulário**    

      1. O sistema retorna uma mensagem ao usuário, informando que o formulário ainda não foi respondido.    
      2. O sistema passa para o 3° passo do fluxo principal.  
**Pontos de Extensão:**

* PE01 - Listar Formulários

    Para selecionar a opção de visualizar resultados e o caso de uso ser realizado, deverá ser extendido o caso de uso UC16 - Visualizar formulários.


## UC19 - Responder Formulário
[Clique aqui para voltar ao índice](#Índice)
<br />

**Descrição:** Permite que o usuário responda questões de um formulário.

**Ator Primário:** Coordenador.

**Pré-condições:**
* O usuário deve ter acesso à internet;
* O usuário deve estar logado no sistema;
* O usuário deve ter escolhido um formulário para responder.

**Pós-condição:**
* As respostas do usuário serão salvas no sistema.

**Fluxo principal:**

O fluxo principal começa quando o ator seleciona a opção de criar fórum.

    1. O caso de uso começa quando o usuário seleciona a opção de "Responder" referente à um formulário do sistema.
    2. O usuário acessa a página de resposta de formulário. [Ver FE01].
    3. O usuário fornece as informações requisitadas pelo sistema.
    4. O sistema realiza a validação dos dados. [Ver FE02].
    5. O sistema envia o formulário respondido.
    6. O sistema confirma o envio do formulário.
    7. O fluxo principal termina.


<br />

**Fluxo exceção FE01: Formulário já respondido.**

O fluxo de exceção FE01 começa quando o formulário já foi respondido pelo usuário.

    1. O sistema retorna uma mensagem de erro ao usuário informando que esse formulário já foi respondido.
    2. O sistema passa para o 7° passo do fluxo principal.
<br />

**Fluxo exceção FE02: Dados Inválidos.**

O fluxo de exceção FE02 começa quando os tipos dos dados fornecidos pelo usuário não são válidos.

    1. O sistema retorna uma mensagem de erro ao usuário informando que os dados inseridos não são válidos.
    2. O sistema passa para o 3° passo do fluxo principal.

<br />
<br />

##Observações
[Clique aqui para voltar ao índice](#Índice)
As pré-condições sinalizadas com "*" indicam que, se os dados do caso de uso correspondente já estiverem sido baixados quando o aparelho tivesse acesso a internet, o usuário poderá ter acesso ao que foi carregado.

