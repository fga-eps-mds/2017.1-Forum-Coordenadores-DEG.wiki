**Histórico de Versão**

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 04/04/2017 | 1.0 | Definição do Template | Vitor Borges |
| 04/04/2017 | 1.1 | Preenchimento dos tópicos 1 e 2 | Vitor Borges |
| 04/04/2017 | 1.2 | Finalização dos tópicos do documento | Vitor Borges |

----
# **Sumário**

> [1. Introdução](#1-introdução) 

> [2. Políticas](#2-políticas) 

>> [2.1. Remotos](#21-remotos)  

>> [2.2. Branches](#22-branches)  

>>> [2.2.1. Atualização de branches](#221-atualização-de-branches)  

>> [2.3. Commits](#23-commits)  

>>> [2.3.1. Commits simples](#231-commits-simples)  

>>> [2.3.2. Commits com muitas alterações](#232-commits-com-muitas-alterações)  

>>> [2.3.3. Commits em pares](#233-commits-em-pares)  

>> [2.4. Pull](#24-pull)

>> [2.5. Push](#25-push)
----

# 1. Introdução
<p align="justify">A política de commits é uma técnica adotada por equipes de desenvolvimento de software que visa aumentar a maturidade e organização do projeto no que diz respeito ao produto gerado. Ela tem como objetivo alinhar e definir como deve ser feito o versionamento do código gerado.</p>

# 2. Políticas
<p align="justify">Com base na definição de Gerência e Configuração do projeto, foram definidas as políticas do projeto.</p>

## 2.1. Remotos
<p align="justify">A equipe trabalhará com remotos ou forks. Cada membro possuirá um fork, onde todos os outros membros terão acesso aos forks da equipe. Os commits devem ser feios sempre ser submetidos aos forks dos membros,e os códigos só serão submetidos para o repositório oficial por meio de merge request. O trabalho com remotos deve ser feito da seguinte maneira:</p>

* **1º)** Criar o fork a partir do repositório oficial.

![DEG-Wiki](imagens/DEG-Fork.png)
<!--Colocar a imagem aqui do fork-->

* **2º)** Clonar o fork e acessar a pasta.

``` bash
  $ git clone git@github.com:vitorbertulucci/2017.1-Forum-Coordenadores-DEG.git
  Cloning into '2017.1-Forum-Coordenadores-DEG'...
  remote: Counting objects: 6, done.
  remote: Total 6 (delta 0), reused 0 (delta 0), pack-reused 6
  Unpacking objects: 100% (6/6), done.

  $ cd 2017.1-Forum-Coordenadores-DEG/
```

* **3º)** Adicionar o remoto do repositório oficial, definindo o "apelido" para o mesmo (no exemplo, o apelido é a palavra 'main') e atualize as modificações com o fetch.

``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git remote add main https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG.git

  2017.1-Forum-Coordenadores-DEG ~ $ git fetch main
```

  * Para visualizar os remotos:
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git remote -v
  main	https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG.git (fetch)
  main	https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG.git (push)
  origin	https://github.com/vitorbertulucci/2017.1-Forum-Coordenadores-DEG.git (fetch)
  origin	https://github.com/vitorbertulucci/2017.1-Forum-Coordenadores-DEG.git (push)
```

<p align="justify">Caso haja a necessidade de adicionar o remoto de um outro membro da equipe, basta adiciona-lo da mesma maneira que foi adicionado o remoto do repositório oficial.</p>

## 2.2. Branches
<p align="justify">Independente da utilização de remotos, a equipe deve trabalhar com branches. O nome da branch deve referenciar o Caso de Uso ou História de Usuário de acordo com seu id (UC01 e UH01, respectivamente) seguido do nome referente ao que está sendo implementado, como "login" por exemplo.</p>

``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git checkout -b UC01-login
  Switched to a new branch 'UC01-login'
```

### 2.2.1 Atualização de branches
<p align="justify">Para atualizar a branch master do fork em relação à master do repositório oficial faça:</p>

* **1º)** Guarde as alterações - se existirem:
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git stash 
```

* **2º)** Vá para a branch master e atualize-a em relação à master do repositório oficial 
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git checkout master
  Switched to branch 'master'

  2017.1-Forum-Coordenadores-DEG ~ $ git pull --rebase master
```

* **3º)** Para atualizar a branch de trabalho criada em relação à master faça:
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git checkout UC01-login
  Switched to branch 'UC01-login'

  2017.1-Forum-Coordenadores-DEG ~ $ git rebase master
```

* **4º)** Retorne com as alterações guardadas:

``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git stash pop
```

* **5º)** Continue o trabalho normalmente.

## 2.3. Commits
<p align="justify">A política de commits permite que toda a equipe entenda sobre o que o commit faz referência de maneira clara e objetiva. Os commits devem ser atômicos e com um objetivo específico. Existirá três maneiras de caracterizar o commit, explicadas adiante.</p>

<p align="justify">O commit deve seguir a seguinte sequência.</p>

* **1º)** Visualizar as modificações:
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git status
  On branch master
  Your branch is ahead of 'origin/master' by 6 commits.
    (use "git push" to publish your local commits)
  Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git checkout -- <file>..." to discard changes in working directory)

    modified:   README.md

  no changes added to commit (use "git add" and/or "git commit -a")
```

* **2º)** Adicionar as modificações:
  * **OBS:** Não utilize "'git add .", adicione arquivo por arquivo.
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git add README.md
```

* **3º)** Verificar se as alterações foram adicionadas.
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git status
  On branch master
  Your branch is ahead of 'origin/master' by 6 commits.
    (use "git push" to publish your local commits)
  Changes to be committed:
    (use "git reset HEAD <file>..." to unstage)

	modified:   README.md

```

* **4º)** Commite as alterações.
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git commit -m"Initial commit. Adding README.md."
```
### 2.3.1. Commits simples
* **1º)** Execute o comando com a tag '-m' seguida da mensagem entre aspas.
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git commit -m"Simple message."
```

### 2.3.2. Commits com muitas alterações
* **1º)** Execute o comando abaixo:
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git commit
```
* **2º)** O editor padrão do git abrirá. Nele, coloque uma mensagem simples e objetiva.
``` vim
  [SOME SPECIFIC TAG] Changed many files.
    - This change on file README;
    - That change on file LICENCE;
    - Another changes for some User method.

  # Please enter the commit message for your changes. Lines starting
  # with '#' will be ignored, and an empty message aborts the commit.
  # On branch master
  # Your branch is ahead of 'origin/master' by 6 commits.
  #   (use "git push" to publish your local commits)
  #
  # Changes to be committed:
  #       modified:   README.md
  #       modified:   LICENCE
  #       modified:   src/controller/user.rb
```

* **3º)** Salve as alterações e finalize o commit.

### 2.3.3. Commits em pares
<p align="justify">Na parte de metodologias ágeis, os commits que forem feitos em pares devem ser especificados, deixando claro quais foram os membros participante dos incrementos.</p>

* **1º)** Execute o comando de commit em pares com a tag '-s'.
``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git commit -s
```

* **2º)** O editor padrão do git abrirá. Coloque a mensagem do commit e especifique os membros participantes.
``` vim
  Commit message here.

  Signed-off-by: Vitor <dan.b412@gmail.com>
  Signed-off-by: Vitor <vitorbertulucci@gmail.com>

  # Please enter the commit message for your changes. Lines starting
  # with '#' will be ignored, and an empty message aborts the commit.
  # On branch master
  # Your branch is ahead of 'origin/master' by 6 commits.
  #   (use "git push" to publish your local commits)
  #
  # Changes to be committed:
  #       modified:   README.md
  #       modified:   LICENCE
  #       modified:   src/controller/user.rb
```
## 2.4. Pull
<p align="justify">A política de pull deve ser estritamente seguida. Atualizar os repositórios constantemente evita o trabalho de rebase e mantém o repositório sempre o mais próximo possível do oficial.</p>
<p align="justify">Para dar pull, o membro deve referenciar o repositório que deseja pegar as alterações seguido da refência da branch, sempre lembrando de utilizar o comando '--rebase', mostrado a seguir.</p>

``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git pull --rebase main master  
```

## 2.5. Push
<p align="justify">Os integrantes devem ter a mentalidade de dar push diariamente, assim que terminarem de codificar o que deve ser feito no dia, desde que as mesmas não estejam quebrando o sistema. Essa política mantém o repositório com todas as alterações realizadas, a fim de que todos os membros possam acompanhar o códico implementado.</p>
<p align="justify">Para realizar o push, o desenvolvedor deve referenciar o remoto que deseja dar push e a respectiva branch.</p>

``` bash
  2017.1-Forum-Coordenadores-DEG ~ $ git push origin UC01-login  
```