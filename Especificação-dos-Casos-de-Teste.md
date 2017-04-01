### Histórico de Revisões

| Data       | Versão | Descrição            | Autor             |
|:----------:|:------:|:--------------------:|:-----------------:|
| 31/03/2017 | 0.0    | Criação do Documento | Felipe Hargreaves |
| 01/04/2017 | 0.1    | Testes dos UC2 e UC4 | Felipe Hargreaves |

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

[**Sistema de Reuniões**](#sistema-de-reuniões)

- [UC8 - Criar Reunião](#uc8---criar-reunião)

- [UC9 - Visualizar Reunião](#uc9---visualizar-reunião)

- [UC10 - Editar Reunião](#uc10---editar-reunião)

- [UC11 - Remover Reunião](#uc11---remover-reunião)

- [UC12 - Listar Reuniões](#uc12---listar-reuniões)

- [UC13 - Confirmar Presença](#uc13---confirmar-presença)


<br />

[**Sistema de Formulários**](#sistema-de-formulários)

- [UC14 - Criar Formulário](#uc14---criar-formulário)

- [UC15 - Visualizar Formulários](#uc15---visualizar-formulários)

- [UC16 - Editar Formulário](#uc16---editar-formulário)

- [UC17 - Remover Formulário](#uc17---remover-formulário)

- [UC18 - Visualizar Resultados](#uc18---visualizar-resultados)

- [UC19 - Responder Formulário](#uc19---responder-formulário)

-----

# Sistema de Usuários
## UC1 - Cadastrar Usuário

## UC2 - Listar Usuários
### TC 2.1 - Todos os usuários são exibidos corretamente
Descrição: Este caso de teste tem como objetivo verificar se todos os usuários cadastrados no sistema são listados de forma correta.   
Pré-Condições: O usuário deve ter realizado login no sistema.  
Pós-Condições: O sistema exibe a relação de usuários cadastrados.   
Dados requeridos: Nenhum.  

<table>
    <tr>
        <td><b>Passo #</b></td>
        <td><b>Ações do Passo</b></td>
        <td><b>Resultados esperados</b></td>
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
Descrição: Este caso de teste tem como objetivo verificar se um usuário específico é selecionado a partir da listagem geral.  
Pré-Condições: O usuário deve ter realizado login no sistema.   
Pós-Condições: O sistema exibe as informações individuais do usuário selecionado.  
Dados requeridos: O nome do usuário a se selecionar.

<table>
    <tr>
        <td><b>Passo #</b></td>
        <td><b>Ações do Passo</b></td>
        <td><b>Resultados esperados</b></td>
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
Descrição: Este caso de teste tem como objetivo verificar se a janela de edição de um usuário específico é selecionada a partir da listagem geral.   
Pré-Condições: O usuário deve ter realizado login no sistema.     
Pós-Condições: O sistema exibe a tela de edição do usuário selecionado.    
Dados requeridos: O nome do usuário a se editar, as informações a serem editadas.

<table>
    <tr>
        <td><b>Passo #</b></td>
        <td><b>Ações do Passo</b></td>
        <td><b>Resultados esperados</b></td>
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
Descrição: Este caso de teste tem por objetivo verificar se o sistema exibe a confirmação de remoção de um usuário específico a partir da listagem geral.   
Pré-condições: O usuário deve ter realizado login no sistema.   
Pós-condições: O sistema exibe a pergunta de confirmação de exclusão.   
Dados requeridos: O nome do usuário a ser removido.   

<table>
    <tr>
        <td><b>Passo #</b></td>
        <td><b>Ações do Passo</b></td>
        <td><b>Resultados esperados</b></td>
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

## UC3 - Editar Usuário

## UC4 - Remover Usuário
### TC 4.1 - Confirmar a remoção de um usuário do sistema
Descrição: Este caso de teste tem por objetivo averiguar a remoção de um usuário e suas informações associadas do sistema.  
Pré-condições: O usuário deve ter realizado login no sistema. O usuário deve se encontrar na tela de listagem de usuários.  
Pós-condições: Todas as informações associadas ao usuário selecionado devem ter sido removidas do sistema.   
Dados requeridos: O nome do usuário a ser removido.  

<table>
    <tr>
        <td><b>Passo #</b></td>
        <td><b>Ações do Passo</b></td>
        <td><b>Resultados esperados</b></td>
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
Descrição: Este caso de teste tem por objetivo verificar se a exclusão de um usuário é cancelada ao selecionar a respectiva opção.   
Pré-condições: O usuário deve ter realizado login no sistema. O usuário deve se encontrar na tela de listagem de usuários.  
Pós-condições: Todas as informações associadas ao usuário selecionado permanecem no sistema.     
Dados requeridos: O nome do usuário a ser removido.   

<table>
    <tr>
        <td><b>Passo #</b></td>
        <td><b>Ações do Passo</b></td>
        <td><b>Resultados esperados</b></td>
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
Descrição: Este caso de teste tem por objetivo verificar o processo de auto-remoção de um usuário do sistema.  
Pré-condições: O usuário deve ter realizado login no sistema. O usuário deve se encontrar na tela de listagem de usuários.  
Pós-condições: O usuário é desconectado automaticamente da sessão e seus dados são removidos do sistema.

<table>
    <tr>
        <td><b>Passo #</b></td>
        <td><b>Ações do Passo</b></td>
        <td><b>Resultados esperados</b></td>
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
