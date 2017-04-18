### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 31/03/2017 | 0.0    | Criação do Documento | Felipe Hargreaves |
| 01/04/2017 | 0.1    | Testes dos UC2 e UC4 | Felipe Hargreaves |
| 01/04/2017 | 0.2    | Testes dos UC14, UC15, UC16 | Mariana Pícolo |
| 01/04/2017 | 0.3    | Testes dos UC17, UC18, UC19 | Arthur Assis |
| 01/04/2017 | 0.4    | Testes dos UC8, UC9, UC10 | Romeu Carvalho |
| 01/04/2017 | 0.5    | Testes dos UC11 | Romeu Carvalho |
| 01/04/2017 | 0.6    | Testes dos UC12 e UC13 | Vitor Falcão |
| 02/04/2017 | 0.7    | Testes dos UC3 e UC5  | Clarissa Borges |
# Índice

 [**Sistema de Usuários**](#sistema-de-usuários)

- [TC1 - Cadastrar Usuário](#tc1---cadastrar-usuário)

- [TC2 - Listar Usuários](#tc2---listar-usuários)

- [TC3 - Editar Usuário](#tc3---editar-usuário)

- [TC4 - Remover Usuário](#tc4---remover-usuário)

- [TC5 - Visualizar Usuário](#tc5---visualizar-usuário)

- [TC6 - Efetuar Login](#tc6---efetuar-login)

- [TC7 - Alterar Senha](#tc7---alterar-senha)

<br />

[**Sistema de Fóruns**](#sistema-de-fóruns)

- [TC8 - Criar Fórum](#tc8---criar-fórum)

- [TC9 - Visualizar Fórum](#tc9---visualizar-fórum)

- [TC10 - Editar Fórum](#tc10---editar-fórum)

- [TC11 - Remover Fórum](#tc11---remover-fórum)

- [TC12 - Listar Fóruns](#tc12---listar-fóruns)

- [TC13 - Confirmar Presença](#tc13---confirmar-presença)


<br />

[**Sistema de Formulários**](#sistema-de-formulários)

- [TC14 - Criar Formulário](#tc14---criar-formulário)

- [TC15 - Visualizar Formulários](#tc15---visualizar-formularios)

- [TC16 - Editar Formulário](#tc16---editar-formulário)

- [TC17 - Remover Formulário](#tc17---remover-formulário)

- [TC18 - Visualizar Resultados](#tc18---visualizar-resultados)

- [TC19 - Responder Formulário](#tc19---responder-formulário)

-----

# Sistema de Usuários
# TC1 - Cadastrar Usuário

[Início](#Índice)

### TC 1.1 - Um novo usuário é cadastrado corretamente
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o novo usuário foi cadastrado no sistema de forma correta.     
<b>Pré-Condições:</b> O usuário deve ter realizado login no sistema, e o novo usuário não ser cadastrado no sistema.    
<b>Pós-Condições:</b> O sistema cadastra o novo usuário.   
<b>Dados requeridos:</b> Nome, senha, e-mail, matrícula, tipo de usuário e curso quando o tipo é coordenador.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página inicial do app.</td>
        <td>Ser exibida a página inicial.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Acessar a página de cadastro de usuários.</td>
        <td>Ser exibida a página de cadastro de usuários.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher o campo  "Nome de usuário".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Preencher o campo  "Matrícula usuário".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>5</td>
        <td>Preencher o campo  "Senha".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>6</td>
        <td>Preencher o campo  "E-mail".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>7</td>
        <td>Marcar a opção  "Tipo de usuário".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>8</td>
        <td>Preencher o campo  "Curso".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>9</td>
        <td>Clicar no botão  "Cadastrar usuário".</td>
        <td> Um novo usuário é cadastrado corretamente.</td>
    </tr>

</table>

### TC 1.2 - Um novo usuário é cadastrado com campos não preenchidos.
<b>Descrição:</b> Este caso de teste tem como objetivo impedir a criação de um novo usuário com dados ausentes.     
<b>Pré-Condições:</b> O usuário deve ter realizado login no sistema, e o novo usuário não ser cadastrado no sistema.    
<b>Pós-Condições:</b> O sistema informará o usuário de um erro.   
<b>Dados requeridos:</b> Nome, senha, e-mail, matrícula, tipo de usuário e curso quando o tipo é coordenador.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página inicial do app.</td>
        <td>Ser exibida a página inicial.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Acessar a página de cadastro de usuários.</td>
        <td>Ser exibida a página de cadastro de usuários.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher os campos do formulário.</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>9</td>
        <td>Clicar no botão  "Cadastrar usuário" deixando um ou mais campos em branco.</td>
        <td> O sistema exibe uma mensagem informando que um ou mais campos não foram preenchidos .</td>
    </tr>

</table>


### TC 1.3 - Um novo usuário é cadastrado com campos preenchidos incorretamente.
<b>Descrição:</b> Este caso de teste tem como objetivo impedir a criação de um novo usuário com dados inválidos.     
<b>Pré-Condições:</b> O usuário deve ter realizado login no sistema, e o novo usuário não ser cadastrado no sistema.    
<b>Pós-Condições:</b> O sistema informará o usuário de um erro.   
<b>Dados requeridos:</b> Nome, senha, e-mail, matrícula, tipo de usuário e curso quando o tipo é coordenador.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página inicial do app.</td>
        <td>Ser exibida a página inicial.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Acessar a página de cadastro de usuários.</td>
        <td>Ser exibida a página de cadastro de usuários.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher o campo  "Nome de usuário".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Preencher o campo  "Matrícula usuário".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>5</td>
        <td>Preencher o campo  "Senha".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>6</td>
        <td>Preencher o campo  "E-mail".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>7</td>
        <td>Marcar a opção  "Tipo de usuário".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>8</td>
        <td>Preencher o campo  "Curso".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>9</td>
        <td>Clicar no botão  "Cadastrar usuário" deixando algum campo preenchido incorretamente.</td>
        <td> O sistema exibe uma mensagem informando que um ou mais campos foram preenchidos de forma incorreta.</td>
    </tr>

</table>

[Início](#Índice)

# TC2 - Listar Usuários
### TC 2.1 - Todos os usuários são exibidos corretamente
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se todos os usuários cadastrados no sistema são listados de forma correta.     
<b>Pré-Condições:</b> O usuário deve ter realizado login no sistema.    
<b>Pós-Condições:</b> O sistema exibe a relação de usuários cadastrados.   
<b>Dados requeridos:</b> Nenhum.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página de login do app.</td>
        <td>Ser exibida a página de login.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Inserir as informações corretas de login e senha.</td>
        <td>A sessão é iniciada e o usuário é redirecionado para a janela principal da aplicação.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Na janela principal, selecionar a opção "Usuários".</td>
        <td>O sistema redireciona para a listagem de usuários.</td>
    </tr>
</table>

### TC 2.2 - Clicar no nome de um usuário leva a sua visão detalhada
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se um usuário específico é selecionado a partir da listagem geral.  
<b>Pré-Condições:</b> O usuário deve ter realizado login no sistema.   
<b>Pós-Condições:</b> O sistema exibe as informações individuais do usuário selecionado.  
<b>Dados requeridos:</b> O nome do usuário a se selecionar.

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página de login do app.</td>
        <td>Ser exibida a página de login.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Inserir as informações corretas de login e senha.</td>
        <td>A sessão é iniciada e o usuário é redirecionado para a janela principal da aplicação.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Na janela principal, selecionar a opção "Usuários".</td>
        <td>O sistema redireciona para a listagem de usuários.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Na listagem de usuários, selecionar o usuário desejado.</td>
        <td>O sistema redireciona para a tela de exibição dos dados do usuário selecionado.</td>
    </tr>
</table>

### TC 2.3 - Clicar na opção "editar" de um usuário leva a sua janela de edição   
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se a janela de edição de um usuário específico é selecionada a partir da listagem geral.   
<b>Pré-Condições:</b> O usuário deve ter realizado login no sistema.     
<b>Pós-Condições:</b> O sistema exibe a tela de edição do usuário selecionado.    
<b>Dados requeridos:</b> O nome do usuário a se editar, as informações a serem editadas.   

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página de login do app.</td>
        <td>Ser exibida a página de login.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Inserir as informações corretas de login e senha.</td>
        <td>A sessão é iniciada e o usuário é redirecionado para a janela principal da aplicação.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Na janela principal, selecionar a opção "Usuários".</td>
        <td>O sistema redireciona para a listagem de usuários.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Na listagem de usuários, selecionar a opção "editar" para o usuário desejado.</td>
        <td>O sistema redireciona para a tela de edição dos dados do usuário selecionado.</td>
    </tr>
</table>

### TC 2.4 - Clicar na opção "remover" de um usuário leva à confirmação de exclusão  
<b>Descrição:</b> Este caso de teste tem por objetivo verificar se o sistema exibe a confirmação de remoção de um usuário específico a partir da listagem geral.   
<b>Pré-condições:</b> O usuário deve ter realizado login no sistema.   
<b>Pós-condições:</b> O sistema exibe a pergunta de confirmação de exclusão.   
<b>Dados requeridos:</b> O nome do usuário a ser removido.   

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página de login do app.</td>
        <td>Ser exibida a página de login.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Inserir as informações corretas de login e senha.</td>
        <td>A sessão é iniciada e o usuário é redirecionado para a janela principal da aplicação.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Na janela principal, selecionar a opção "Usuários".</td>
        <td>O sistema redireciona para a listagem de usuários.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Na listagem de usuários, selecionar a opção "remover" para o usuário desejado.</td>
        <td>O sistema exibe a pergunta de confirmação de exclusão do usuário selecionado.</td>
    </tr>
</table>

# TC3 - Editar Usuário
### TC 3.1 - Confirmar a edição de dados válidos de um usuário.
<b>Descrição:</b> Este caso de teste serve para testar se os dados inseridos durante a edição de um usuário são válidos.  
<b>Pré-condições:</b> O usuário deve estar logado no sistema e deve estar na tela de edição de usuário.  
<b>Pós-condições:</b> Os dados do usuário a serem alterados devem ser modificados no sistema.   
<b>Dados requeridos:</b> O nome do coordenador que terá os dados editados.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>A partir da tela de listagem de usuários, selecionar a opção "Editar" para o usuário desejado.</td>
        <td>O sistema exibe uma tela que permite edição de dados de um coordenador específico.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Editar os dados desejados e selecionar "Submeter".</td>
        <td>O sistema edita os dados que o administrador modificou e exibe a tela detalhada do coordenador com os dados atualizados.</td>
    </tr>
</table>

### TC 3.2 - Cancelar a edição do usuário.
<b>Descrição:</b> Este caso de teste serve para verificar se a edição de um usuário é cancelada ao selecionar a opção de "Cancelar".  
<b>Pré-condições:</b> O usuário deve estar logado no sistema e deve estar na tela de edição de usuário.  
<b>Pós-condições:</b> Os dados do usuário devem ser mantidos sem edição.  
<b>Dados requeridos:</b> O nome do coordenador que terá os dados editados.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>A partir da tela de listagem de usuários, selecionar a opção "Editar" para o usuário desejado.</td>
        <td>O sistema exibe uma tela que permite edição de dados de um coordenador específico.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Selecionar a opção de cancelar alterações de dados do usuário.</td>
        <td>O sistema exibe uma confirmação perguntando ao usuário se ele realmente deseja cancelar a edição.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Confirmar o cancelamento das edições.</td>
        <td>O sistema mostra os dados específicos do cooordenador sem edição.</td>
    </tr>
</table>

[Início](#Índice)

# TC4 - Remover Usuário
### TC 4.1 - Confirmar a remoção de um usuário do sistema
<b>Descrição:</b> Este caso de teste tem por objetivo averiguar a remoção de um usuário e suas informações associadas do sistema.  
<b>Pré-condições:</b> O usuário deve ter realizado login no sistema. O usuário deve se encontrar na tela de listagem de usuários.  
<b>Pós-condições:</b> Todas as informações associadas ao usuário selecionado devem ter sido removidas do sistema.   
<b>Dados requeridos:</b> O nome do usuário a ser removido.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>A partir da tela de listagem de usuários, selecionar a opção "remover" para o usuário desejado.</td>
        <td>O sistema exibe a pergunta de confirmação de exclusão.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Selecionar a opção de confirmação de exclusão do usuário selecionado.</td>
        <td>O sistema remove os dados do usuário selecionado, exibe uma mensagem confirmando a ação e retorna para a listagem de usuários. O usuário removido não aparece mais na listagem.</td>
    </tr>
</table>

### TC 4.2 - Cancelar a remoção de um usuário do sistema
<b>Descrição:</b> Este caso de teste tem por objetivo verificar se a exclusão de um usuário é cancelada ao selecionar a respectiva opção.   
<b>Pré-condições:</b> O usuário deve ter realizado login no sistema. O usuário deve se encontrar na tela de listagem de usuários.  
<b>Pós-condições:</b> Todas as informações associadas ao usuário selecionado permanecem no sistema.     
<b>Dados requeridos:</b> O nome do usuário a ser removido.   

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>A partir da tela de listagem de usuários, selecionar a opção "remover" para o usuário desejado.</td>
        <td>O sistema exibe a pergunta de confirmação de exclusão.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Selecionar a opção "Cancelar".</td>
        <td>O sistema mantém os dados do usuário selecionado e retorna para a listagem de usuários. O usuário continua a aparecer normalmente na listagem.</td>
    </tr>
</table>

### TC 4.3 - O usuário remove a si mesmo do sistema
<b>Descrição:</b> Este caso de teste tem por objetivo verificar o processo de auto-remoção de um usuário do sistema.  
<b>Pré-condições:</b> O usuário deve ter realizado login no sistema. O usuário deve se encontrar na tela de listagem de usuários.  
<b>Pós-condições:</b> O usuário é desconectado automaticamente da sessão e seus dados são removidos do sistema.

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>A partir da tela de listagem de usuários, selecionar a opção "remover" para o próprio registro.</td>
        <td>O sistema exibe a pergunta de confirmação de exclusão.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Selecionar a opção de confirmação.</td>
        <td>O sistema remove os dados do usuário, exibe uma mensagem confirmando a ação e retorna para a página de login do aplicativo. Caso o usuário tente realizar login novamente, a ação falhará. </td>
    </tr>
</table>

# TC5 - Visualizar Usuário
### TC 4.1 - As informações detalhadas do usuário são exibidas corretamente.  
<b>Descrição:</b> Este caso de teste serve para testar se os dados específicos de um usuário são mostrados corretamente.  
<b>Pré-condições:</b> O usuário deve estar logado no sistema, deve ser uma conta de administrador e deve estar na tela de ver detalhes de um coordenador.  
<b>Pós-condições:</b> Os dados específicos do usuário devem ser mostrados.   
<b>Dados requeridos:</b> O nome do usuário que será detalhado.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>A partir da tela de listagem de usuários, selecionar o nome do usuário que se deseja detalhar.</td>
        <td>O sistema exibe uma tela que mostra os dados específicos do usuário selecionado.</td>
    </tr>
</table>

# TC6 - Efetuar login
[Início](#Índice)
### TC 6.1 - Um usuário efetua login no sistema
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se um usuário efetuou login no sistema de forma correta.     
<b>Pré-Condições:</b> O usuário deve ser cadastrado no sistema.  
<b>Pós-Condições:</b> O usuário efetua login no sistema.   
<b>Dados requeridos:</b> Matrícula e senha.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página inicial do app sem estar logado.</td>
        <td>Ser exibida a página de login.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Preencher o campo  "Matrícula".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher o campo  "Senha".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Clicar no botão  "Login".</td>
        <td> O usuário efetua login corretamente.</td>
    </tr>

</table>

### TC 6.2 - Um usuário tenta efetuar login no sistema com dados preenchidos de forma inválida 
<b>Descrição:</b> Este caso de teste tem como objetivo impedir que um usuário efetue login no sistema com dados que não correspondem a um usuário cadastrado.     
<b>Pré-Condições:</b> O usuário deve ser cadastrado no sistema.
<b>Pós-Condições:</b> O sistema exibe uma mensagem de erro.   
<b>Dados requeridos:</b> Matrícula e senha.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página inicial do app sem estar logado.</td>
        <td>Ser exibida a página de login.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Preencher o campo  "Matrícula".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher o campo  "Senha".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Clicar no botão  "Login" com campos preenchidos de forma incorreta.</td>
        <td> O sistema exibe uma mensagem informando que o usuário preencheu um ou mais campos incorretamente.</td>
    </tr>
</table>

# TC7 - Alterar senha
[Início](#Índice)
### TC 7.1 - Um usuário altera a própria senha
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se um usuário alterou a senha no sistema de forma correta. 
<b>Pré-Condições:</b> O usuário deve estar logado no sistema.
<b>Pós-Condições:</b> O usuário altera a própria senha no sistema.   
<b>Dados requeridos:</b> Senha antiga e senha nova.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página inicial do app.</td>
        <td>Ser exibida a página inicial do app.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Selecionar a opção de alterar senha.</td>
        <td>Ser exibida a página de alteração de senha.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher o campo  "Senha atual".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Preencher o campo  "Senha nova".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>5</td>
        <td>Preencher o campo  "Confirmar senha nova".</td>
        <td align='center'> - </td>
    </tr>
    <tr>
        <td>6</td>
        <td>Clicar no botão  "Alterar senha".</td>
        <td> O sistema altera a senha do usuário.</td>
    </tr>

</table>


### TC 7.2 - Um usuário altera a própria senha com dados inválidos
<b>Descrição:</b> Este caso de teste tem como objetivo impedir que um usuário alteroe a senha no sistema com dados inválidos. 
<b>Pré-Condições:</b> O usuário deve estar logado no sistema.
<b>Pós-Condições:</b> O exibe uma mensagem de erro.   
<b>Dados requeridos:</b> Senha antiga e senha nova.  

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a página inicial do app.</td>
        <td>Ser exibida a página inicial do app.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Selecionar a opção de alterar senha.</td>
        <td>Ser exibida a página de alteração de senha.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher o campo  "Senha atual".</td>
        <td align='center'> - .</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Preencher o campo  "Senha nova".</td>
        <td align='center'> - .</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Preencher o campo  "Confirmar senha nova".</td>
        <td align='center'> - .</td>
    </tr>
    <tr>
        <td>6</td>
        <td>Clicar no botão  "Alterar senha" com dados inválidos.</td>
        <td> O informa o usuário que os campos foram preenchidos de forma incorreta.</td>
    </tr>

</table>

# Sistema de Fóruns
[Início](#Índice)
# TC8 - Criar Fórum
### TC 8.1 - Criar um fórum preenchendo todos os campos
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o fórum foi cadastrado com sucesso no sistema.    
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema cria o fórum e redireciona para a página do fórum.    
<b>Dados requeridos:</b> Dados do fórum.    

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha de administrador.</td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na página de criação de fórum.</td>
        <td>Ser exibida a página de criação de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher campos 1,2,3...</td>
        <td> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Clicar em “Criar Fórum”</td>
        <td>O Sistema redireciona para o calendário mostrando a mensagem: “Fórum Criado com Sucesso”.</td>
    </tr>
</table>

### TC 8.2 - Criar um fórum preenchendo somente campos obrigatórios
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o fórum foi cadastrado com sucesso no sistema.    
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema cria o fórum e redireciona para a página do fórum.    
<b>Dados requeridos:</b> Dados do fórum.    

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha de administrador.</td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na página de criação de fórum.</td>
        <td>Ser exibida a página de criação de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher campos obrigatórios 1,2,3...</td>
        <td> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Clicar em “Criar Fórum”</td>
        <td>O Sistema redireciona para o calendário mostrando a mensagem: “Fórum Criado com Sucesso”.</td>
    </tr>
</table>

### TC 8.3 - Criar um fórum deixando de preencher os campos obrigatórios
<b>Descrição:</b> Este caso tem como objetivo impedir a criação de um fórum sem o preenchimento dos campos obrigatórios.    
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema não deve criar o fórum e redireciona para a página do fórum.    
<b>Dados requeridos:</b> Dados do fórum

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha de administrador.</td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na página de criação de fórum.</td>
        <td>Ser exibida a página de criação de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher campos obrigatórios em branco 1,2,3...</td>
        <td> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Clicar em “Criar Fórum”</td>
        <td>O Sistema exibe a mensagem: “Campos Obrigatórios em Branco”.</td>
    </tr>
</table>

### TC 8.4 - Criar um fórum com choque de horário com outra previamente cadastrada.
<b>Descrição:</b> Este caso tem como objetivo impedir a criação de um fórum na mesma data e horário de outro fórum.    
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema não deve criar o fórum e redireciona para a página de listar fóruns.    
<b>Dados requeridos:</b> Dados do fórum

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha de administrador.</td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na página de criação de fórum.</td>
        <td>Ser exibida a página de criação de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Preencher campo data e hora. </td>
        <td> - </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Preencher campos obrigatórios em branco 1,2,3...</td>
        <td> - </td>
    </tr>
    <tr>
        <td>5</td>
        <td>Clicar em “Criar Fórum”</td>
        <td>O Sistema exibe a mensagem: “Choque de Horário com outro fórum”.</td>
    </tr>
</table>

# TC9 - Visualizar Fórum
### TC 9.1 -Visualizar fórum ativo.
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o usuário é capaz de visualizar um fórum que está marcada.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema mostrar a página do fórum.    
<b>Dados requeridos:</b> Nenhum.    

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns.. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em um fórum marcado.</td>
        <td>Redirecionar o usuário para a página do fórum.</td>
    </tr>
</table>
  
### TC 9.2 -Visualizar Fórum inativo.
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o usuário é capaz de visualizar um fórum que já ocorreu.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema mostrar a página do fórum.    
<b>Dados requeridos:</b> Nenhum.   

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns.. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em um fórum marcado.</td>
        <td>Redirecionar o usuário para a página do fórum.</td>
    </tr>
</table>

# TC10 - Editar Fórum
### TC 10.1 -Editar Fórum ativo.
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o usuário é capaz de editar um fórum que está marcado.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema como administrador.    
<b>Pós-condições:</b> O sistema deve editar o fórum.    
<b>Dados requeridos:</b> Nenhum.    

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns.. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em um fórum marcado.</td>
        <td>Redirecionar o usuário para a página do fórum.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Editar o Fórum, preenchendo os campos que forem ser editados.</td>
        <td>Redirecionar o usuário para a página do fórum, confirmando alteração.</td>
    </tr>    
</table>

### TC 10.2 -Editar Fórum inativo.
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o usuário é capaz de editar um fórum que já ocorreu.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema como administrador.    
<b>Pós-condições:</b> O sistema não deve editar o fórum.    
<b>Dados requeridos:</b> Nenhum.    

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns.. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em um fórum marcado.</td>
        <td>Redirecionar o usuário para a página do fórum.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Editar o Fórum, preenchendo os campos a serem editados.</td>
        <td>Retornar a mensagem:"Fórum já realizado, impossível alterar."</td>
    </tr>    
</table>

# TC11 - Remover Fóruns
### TC 11.1 - Remover Fórum com Antecedência
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o fórum foi excluído com sucesso.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema como administrador.   
<b>Pós-condições:</b> O sistema deve excluir o fórum.     
<b>Dados requeridos:</b> Nenhum.    

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em um fórum marcado.</td>
        <td>Redirecionar o usuário para a página do fórum.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Excluir o fórum após entrar na página de edição.</td>
        <td>Redirecionar o usuário para a página do fórum, confirmando exclusão.</td>
    </tr>    
</table>

### TC 11.2 - Remover Fórum após Acontecimento
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o fórum não foi excluído.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema como administrador.   
<b>Pós-condições:</b> O sistema deve não excluir o fórum.       
<b>Dados requeridos:</b> Nenhum.    

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em um fórum que já aconteceu.</td>
        <td>Redirecionar o usuário para a página do fórum.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Excluir o fórum após entrar na página de edição.</td>
        <td>Redirecionar o usuário para a página do fórum, confirmando exclusão.</td>
    </tr>    
</table>

# TC12 - Listar Fóruns
### TC 12.1 -Mostrar Histórico de fóruns.
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o usuário é capaz de visualizar o histórico de fóruns.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema como administrador.    
<b>Pós-condições:</b> O sistema deve mostrar o histórico de fóruns.    
<b>Dados requeridos:</b> Nenhum.     

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha de administrador. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em Listar Fóruns. </td>
        <td>Histórico completo de Fóruns. </td>
    </tr>
</table>

### TC 12.1 -Mostrar Histórico de fóruns.
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o usuário é capaz de visualizar o histórico de fóruns.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema como administrador.    
<b>Pós-condições:</b> O sistema deve mostrar o histórico de fóruns.    
<b>Dados requeridos:</b> Nenhum.     

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha de administrador. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns.. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Clicar em Listar Fóruns. </td>
        <td>Histórico completo de Fóruns. </td>
    </tr>
</table>

# TC13 - Confirmar Presença 
<b>Descrição:</b> Este caso verifica se o sistema atualizou a confirmação do usuário no Fórum.  
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema como administrador e ainda não confirmado no Fórum.    
<b>Pós-condições:</b> O sistema deve mostrar o usuário como confirmado no fórum.    
<b>Dados requeridos:</b> Nenhum.     

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Acessar a aplicação com o login e senha de coordenador. </td>
        <td>Ser Autenticado.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Entrar na agenda.</td>
        <td>Ser exibida a página de agenda de fóruns. </td>
    </tr>
    <tr>
        <td>3</td>
        <td>Selecionar o fórum. </td>
        <td>Ser direcionado à página do fórum. </td>
    </tr>
    <tr>
        <td>4</td>
        <td>Pressionar botão de confirmação. </td>
        <td>Sistema atualizar relação do usuário com o fórum específico para confirmado. </td>
    </tr>
</table>
   

# Sistema de Formulários
[Início](#Índice)
# TC14 - Criar Formulário
### TC 14.1 - Criar um novo formulário
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se o formulário foi criado com sucesso no sistema.    
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema cadastra o novo formulário, e retorna uma mensagem de sucesso ao administrador.    
<b>Dados requeridos:</b> Título do formulário, descrição do formulário, e perguntas direcionadas aos coordenadores.    
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Preencher o campo “Título do Formulário”.</td>
        <td align='center'>-</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Preencher o campo “Descrição do Formulário".</td>
        <td align='center'>-</td>
    </tr>
   <tr>
        <td>3</td>
        <td>Preencher as opções passíveis de apenas uma resposta na pergunta 01.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>4</td>
        <td>Preencher as opções passíveis de mais de uma resposta na pergunta 02.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>5</td>
        <td>Preencher o campo de pergunta que permite resposta dissertativa, na pergunta 03.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>6</td>
        <td>Clicar no botão “Submeter”</td>
        <td>O sistema valida as opções, exibe uma mensagem de sucesso na criação do formulário e passa para a tela de visualização de formulários.</td>
    </tr>
</table>

### TC 14.2 - Campos obrigatórios em branco
<b>Descrição:</b> Este caso de teste tem como objetivo impedir a criação de um formulário sem os campos obrigatórios preenchidos.    
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema impede o cadastro do formulário, exibindo uma mensagem de erro ao administrador.    
<b>Dados requeridos:</b> Não se aplica.     

<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Preencher o campo “Título do Formulário”.</td>
        <td align='center'>-</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Preencher o campo “Descrição do Formulário".</td>
        <td align='center'>-</td>
    </tr>
   <tr>
        <td>3</td>
        <td>Preencher as opções passíveis de apenas uma resposta na pergunta 01.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>4</td>
        <td>Preencher as opções passíveis de mais de uma resposta na pergunta 02.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>5</td>
        <td>Preencher o campo de pergunta que permite resposta dissertativa, na pergunta 03.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>6</td>
        <td>Clicar no botão “Submeter”</td>
        <td>O sistema valida as opções, e exibe uma mensagem de erro de que não é possível criar um formulário sem Título ou Descrição, ou campos de perguntas vazios.</td>
    </tr>
</table>

[Início](#Índice)

# TC15 - Visualizar Formulário    
### TC 15.1 - Visualizar Formulário   
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se todos os formulários cadastrados no sistema estão sendo exibidos com sucesso.   
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema.   
<b>Pós-condições:</b> O sistema deve mostrar todos os formulários existentes.   
<b>Dados requeridos:</b> Não se aplica.        
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Selecionar a opção de visualizar formulários.</td>
        <td>O sistema exibe com sucesso todos os formulários existentes.</td>
    </tr>
</table>     

[Início](#Índice)

# TC16 -  Editar Formulário
### TC 16.1 -  Editar Formulário
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se a edição de um formulário existente foi bem sucedida.         
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema deve verificar e validar os novos dados em um formulário existente, mostrando uma mensagem de sucesso ao administrador.        
<b>Dados requeridos:</b> Título do formulário, e/ou descrição do formulário, e/ou perguntas direcionadas aos coordenadores.     
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Editar o campo “Título do Formulário”.</td>
        <td align='center'>-</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Editar o campo “Descrição do Formulário".</td>
        <td align='center'>-</td>
    </tr>
   <tr>
        <td>3</td>
        <td>Editar as opções passíveis de apenas uma resposta na pergunta 01.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>4</td>
        <td>Editar as opções passíveis de mais de uma resposta na pergunta 02.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>5</td>
        <td>Editar o campo de pergunta que permite resposta dissertativa, na pergunta 03.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>6</td>
        <td>Clicar no botão “Submeter”</td>
        <td>O sistema valida as opções, exibe uma mensagem de sucesso na edição do formulário e passa para a tela de visualização de formulários.</td>
    </tr>
</table>

### TC 16.2 -  Campos obrigatórios em branco ou inválidos
<b>Descrição:</b> Este caso de teste tem como objetivo impedir a edição de um formulário existente com um ou mais campos em branco ou inválidos.    
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O sistema deve verificar os novos dados em um formulário existente, e exibir uma mensagem de erro ao administrador.            
<b>Dados requeridos:</b> Título do formulário, e/ou descrição do formulário, e/ou perguntas direcionadas aos coordenadores.     
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Editar o campo “Título do Formulário”.</td>
        <td align='center'>-</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Editar o campo “Descrição do Formulário".</td>
        <td align='center'>-</td>
    </tr>
   <tr>
        <td>3</td>
        <td>Editar as opções passíveis de apenas uma resposta na pergunta 01.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>4</td>
        <td>Editar as opções passíveis de mais de uma resposta na pergunta 02.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>5</td>
        <td>Editar o campo de pergunta que permite resposta dissertativa, na pergunta 03.</td>
        <td align='center'>-</td>
    </tr>
<tr>
        <td>6</td>
        <td>Clicar no botão “Submeter”</td>
        <td>O sistema valida as opções, exibe uma mensagem de erro de que não é possível editar um formulário sem Título ou Descrição, ou campos de perguntas vazios.</td>
    </tr>
</table>

[Início](#Índice)
# TC17 - Remover Formulário
### TC 17.1 -  remover um formulário do sistema
<b>Descrição:</b>  Esse caso de teste tem como objetivo conferir se o administrador consegue remover um formulário de sistema com sucesso.         
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b> O formulário e suas informações devem ser removidos do banco de dados.        
<b>Dados requeridos:</b> O formulário a ser removido.     
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>O usuário realiza log in.</td>
        <td align='center'>Usuário inicia a sessão e é redirecionado para página inicial</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Usuário escolhe um formulário e clica em remover.</td>
        <td align='center'>O sistema retorna uma mensagem requerendo confirmação da ação.</td>
    </tr>
   <tr>
        <td>3</td>
        <td>O usuário confirma a remoção. </td>
        <td align='center'>O sistema retorna uma mensagem informando que o formulário foi removido com sucesso.</td>
    </tr>
</table>

### TC 17.2 -   iniciar a remoção de formulário do sistema e cancelar a mesma
<b>Descrição:</b> Esse caso de teste tem como objetivo conferir se o usuário consegue cancelar a remoção de um formulário do sistema.         
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b>  O formulário e suas informações devem ser mantidas do banco de dados.        
<b>Dados requeridos:</b> O formulário escolhido.     
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>O usuário realiza log in.</td>
        <td align='center'>Usuário inicia a sessão e é redirecionado para página inicial</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Usuário escolhe um formulário e clica em remover.</td>
        <td align='center'>O sistema retorna uma mensagem requerendo confirmação da ação.</td>
    </tr>
   <tr>
        <td>3</td>
        <td>O usuário cancela remoção. </td>
        <td align='center'>O sistema retorna uma mensagem informando a remoção foi cancelada.</td>
    </tr>
</table>

[Início](#Índice)
# TC18 - Visualizar Resultados
### TC 18.1 -   Exibir resultado de um formulário
<b>Descrição:</b>  Este caso de teste tem como objetivo verificar se o resultado de um formulário foi exibido de forma correta.  
<b>Pré-condições:</b> O administrador deve estar autenticado no sistema.    
<b>Pós-condições:</b>  O sistema exibe o resultado do formulário.       
<b>Dados requeridos:</b> O formulário escolhido.     
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>O usuário realiza log in.</td>
        <td align='center'>Usuário inicia a sessão e é redirecionado para página inicial</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Usuário Na janela principal, o usuário seleciona a opção "Formulários".</td>
        <td align='center'>O sistema redireciona o usuário para a listagem de formulários.</td>
    </tr>
   <tr>
        <td>3</td>
        <td>Na listagem de formulários, o usuário seleciona a opção “Resultados” no formulário escolhido. </td>
        <td align='center'>
O sistema exibe gráficos e tabelas com os resultados das perguntas deste formulário escolhido. 
</td>
    </tr>
</table>

[Início](#Índice)
# TC19 - Responder Formulário
### TC 19.1 - Responder formulário de forma correta
<b>Descrição:</b>  Este caso de teste tem como objetivo verificar se as informações de formulário respondido corretamente são salvas no sistema.  
<b>Pré-condições:</b> O usuário precisa estar logado.    
<b>Pós-condições:</b>  O O sistema grava as respostas daquele usuário no banco de dados.       
<b>Dados requeridos:</b> O formulário a ser respondido.     
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>O usuário realiza log in.</td>
        <td align='center'>Usuário inicia a sessão e é redirecionado para página inicial</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Usuário Na janela principal, o usuário seleciona a opção "Formulários".</td>
        <td align='center'>O sistema redireciona o usuário para a listagem de formulários.</td>
    </tr>
   <tr>
        <td>3</td>
        <td>Na listagem de formulários, o usuário seleciona a opção “Responder” no formulário escolhido. </td>
        <td align='center'>
O sistema redireciona o usuário para a tela de resposta de formulário. 
</td>
    </tr>
 <tr>
        <td>4</td>
        <td>O usuário responde todas as questões do formulário e clica em enviar. </td>
        <td align='center'>
O sistema exibe uma mensagem para o usuário confirmando o envio das respostas.  
</td>
    </tr>
</table>

### TC 19.2 -  Responder formulário de forma incorreta.
<b>Descrição:</b>  Este caso de teste tem como objetivo verificar se as informações de formulário é respondido incorretamente são descartadas pelo sistema.  
<b>Pré-condições:</b> O usuário precisa estar logado.    
<b>Pós-condições:</b>  O sistema informará o usuário sobre o erro.       
<b>Dados requeridos:</b> O formulário a ser respondido.     
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>O usuário realiza log in.</td>
        <td align='center'>Usuário inicia a sessão e é redirecionado para página inicial</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Usuário Na janela principal, o usuário seleciona a opção "Formulários".</td>
        <td align='center'>O sistema redireciona o usuário para a listagem de formulários.</td>
    </tr>
   <tr>
        <td>3</td>
        <td>Na listagem de formulários, o usuário seleciona a opção “Responder” no formulário escolhido. </td>
        <td align='center'>
O sistema redireciona o usuário para a tela de resposta de formulário. 
</td>
    </tr>
 <tr>
        <td>4</td>
        <td>O usuário responde questões do formulário deixando algumas em branco e clica em enviar. </td>
        <td align='center'>
O sistema exibe uma mensagem informando algumas questões não foram respondidas.  
</td>
    </tr>
</table>

[Início](#Índice)