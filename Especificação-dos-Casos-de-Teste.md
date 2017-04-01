### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 31/03/2017 | 0.0    | Criação do Documento | Felipe Hargreaves |
| 01/04/2017 | 0.1    | Testes dos UC2 e UC4 | Felipe Hargreaves |
| 01/04/2017 | 0.2    | Testes dos UC14, UC15, UC16 | Mariana Pícolo |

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

[**Sistema de Reuniões**](#sistema-de-reuniões)

- [TC8 - Criar Reunião](#tc8---criar-reunião)

- [TC9 - Visualizar Reunião](#tc9---visualizar-reunião)

- [TC10 - Editar Reunião](#tc10---editar-reunião)

- [TC11 - Remover Reunião](#tc11---remover-reunião)

- [TC12 - Listar Reuniões](#tc12---listar-reuniões)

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

### TC 15.2 -  Visualizar Resultados dos Formulários   
<b>Descrição:</b> Este caso de teste tem como objetivo verificar se os resultados de um formulário cadastrado no sistema estão sendo exibidos com sucesso.     
<b>Pré-condições:</b> O usuário deve estar autenticado no sistema.   
<b>Pós-condições:</b> O sistema deve mostrar os resultados de um formulário já respondido.      
<b>Dados requeridos:</b> Não se aplica.        
  
<table>
    <tr>
        <td align='center'><b>Passo</b></td>
        <td align='center'><b>Ações do Passo</b></td>
        <td align='center'><b>Resultados esperados</b></td>
    </tr>
    <tr>
        <td>1</td>
        <td>Selecionar a opção de visualizar resultados de um formulário.</td>
        <td>O sistema exibe com sucesso todos os resultados de um formulário já respondido.</td>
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
