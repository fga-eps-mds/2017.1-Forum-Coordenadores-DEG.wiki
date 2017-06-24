# 1. Planejamento da _Release_

<p align="justify">Iniciada no dia 22/04/2017 e com estimativa de término no dia 22/06/2017, foram definidas 7 <i>Sprints</i> para dar continuidade ao projeto. A semana inicial foi destinada a ajustes em pontos apontados no <i>feedback</i> da Primeira <i>Release</i>, e designada também para o planejamento da Segunda <i>Release</i>. Com isso, as <i>Sprints</i> destinadas ao desenvolvimento iniciaram no dia 29/04/2017.</p>
<p align="justify">Foi definido em conjunto que o ponto base para pontuar as histórias é a funcionalidade Listar Usuários, que consiste em fazer uma requisição ao Banco e mostrar o Array em uma ListView. Essa funcionalidade equivale a 1 ponto.</p>

# 2. _Product Backlog_

<p align="justify">Através da técnica de <i>Planning Poker Scrum</i> realizada entre a equipe, foi planejado a pontuação de cada História, e com isso chegou-se nos Pontos Planejados para a Release (PRP), que foi de <b>127,5 pontos.</b></p>
<p align="justify">No quadro abaixo estão presentes todas as Histórias de Usuário planejadas para a Segunda Release, além de algumas Histórias Técnicas que serão necessárias para atingir determinadas <i>Features</i>.</p>

<table>
  <tr>
    <th>Épicos</th>
    <th>ID</th>
    <th>Histórias de Usuário</th>
    <th>Pontos</th>
  </tr>
  <tr>
    <td rowspan="5">(EP01)<br>Manter Usuário</td>
    <td>US01</td>
    <td>Eu, como administrador, desejo listar usuários para ter o controle de todos os coordenadores do sistema.</td>
    <td>1</td>
  </tr>
<tr>
    <td>US02</td>
    <td>Eu, como administrador, desejo editar usuários para atualizar e corrigir dados dos coordenadores e administradores.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US04</td>
    <td>Eu, como administrador, desejo remover um usuário do sistema para desvinculá-lo do contexto do aplicativo.</td>
    <td>2</td>
  </tr>
<tr>
    <td>US05</td>
    <td>Eu, como administrador, desejo visualizar um usuário do sistema para ter acesso às informações detalhadas do mesmo.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US06</td>
    <td>Eu, como coordenador, desejo alterar a minha senha para garantir a segurança de meus dados.</td>
    <td>3</td>
  </tr>
<tr>
    <td rowspan="3">(EP02)<br>Manter Fórum</td>
    <td>US07</td>
    <td>Eu, como administrador, desejo editar fórum para poder atualizar e corrigir dados do fórum.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US08</td>
    <td>Eu, como administrador, desejo remover fórum para cancelar possível fórum.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US09</td>
    <td>Eu, como coordenador, desejo informar presença para contribuir com levantamento de dados de comparecimento nos fóruns.</td>
    <td>3</td>
  </tr>
<tr>
    <td rowspan="10">(EP03)<br>Gerar Formulário</td>
    <td>US10</td>
    <td>Eu, como administrador, desejo criar formulário, para disponibiliza-lo aos coordenadores de curso.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US11</td>
    <td>Eu, como administrador, desejo visualizar formulário para ter acesso às informações detalhadas do formulário específico.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US12</td>
    <td>Eu, como administrador, desejo editar formulário para corrigir ou atualizar o mesmo.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US13</td>
    <td>Eu, como administrador, desejo remover formulário, para dispensar formulários considerados desnecessários.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US14</td>
    <td>Eu, como usuário, desejo visualizar resultados do formulário para ter acesso às informações do fórum em questão.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US15</td>
    <td>Eu, como coordenador, desejo responder formulário para contribuir com as informações a serem coletadas.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US16</td>
    <td>Eu, como administrador, desejo que o sistema gere os resultados dos formulários para melhor compreensão das informações coletadas.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US17</td>
    <td>Eu, como usuário, desejo que o sistema me notifique para receber informações de eventos relacionados ao fórum.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US24</td>
    <td>Eu, como administrador, desejo criar uma pergunta mulpila escolha, para montar um formulario.</td>
    <td>13</td>
  </tr>
<tr>
    <td>US26</td>
    <td>Eu, como administrador, desejo criar uma pergunta discursiva, para montar um formulário.</td>
    <td>5</td>
  </tr>
<tr>
    <td rowspan="7">(EP04)<br>Otimizar Banco de Dados</td>
    <td>US19</td>
    <td>Eu, como desenvolvedor, desejo trocar a Base da API para melhorar seu desempenho.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US20</td>
    <td>Eu como desenvolvedor desejo integrar a API com o sistema para conseguir persistir o bancos de dados de maneira remota.</td>
    <td>1</td>
  </tr>
<tr>
    <td>US27</td>
    <td>Eu como desenvolvedor desejo sincronizar o banco local com os dados remotos para não gerar duplicidade de dados.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US29</td>
    <td>Eu como desenvolvedor desejo refatorar o banco de dados local para padronizar as funções do banco.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US30</td>
    <td>Eu, como desenvolvedor, desejo criar métodos requisição de coordenador e administrador para acessar, salvar e atualizar dados em persistência global.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US31</td>
    <td>Eu, como desenvolvedor, desejo criar métodos requisição de forúm para acessar, salvar e atualizar dados em persistência global.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US32</td>
    <td>Eu, como desenvolvedor, desejo criar métodos requisição para formulário para acessar, salvar e atualizar dados em persistência global.</td>
    <td>3</td>
  </tr>
<tr>
    <td rowspan="3">(EP05)<br>Melhorar UX</td>
    <td>US21</td>
    <td>Eu, como desenvolvedor, desejo refator a view da tela inicial, para melhorar sua usabilidade.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US22</td>
    <td>Eu, como desenvolvedor, desejo refator a view do menu do administrador, para melhorar sua usabilidade.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US28</td>
    <td>Eu como coordenador, desejo visualizar uma tela inicial com as principais informações, para usufruir de todas as funcionalidades.</td>
    <td>2</td>
  </tr>
<tr>
    <td rowspan="2">(EP06)<br>Conformidade dos Dados</td>
    <td>US18</td>
    <td>Eu, como desenvolvedor, desejo identificar os elementos das views para que os mesmos possam receber teste de aceitação.</td>
    <td>0.5</td>
  </tr>
<tr>
    <td>US23</td>
    <td>Eu, como desenvolvedor, desejo identificar os elementos das views para que os mesmos possam receber teste de aceitação.</td>
    <td>3</td>
  </tr>
<tr>
</table>

<h2> 2.1 Product Backlog Final</h2>

<p align="justify">Houveram algumas atualizações de histórias, que resultaram em criação de novos épicos, repontuação de história e criação de novas. Sendo assim o <i>backlog</i> do produto foi atualizado e sua versão final pode ser visualizada abaixo.</p>

<table>
  <tr>
    <th>Épicos</th>
    <th>ID</th>
    <th>Histórias de Usuário</th>
    <th>Pontos</th>
  </tr>
  <tr>
    <td rowspan="6">(EP01)<br>Manter Usuário</td>
    <td>US48</td>
    <td>Eu, como desenvolvedor, desejo registrar a resposta de um coordenador para um formulário.</td>
    <td>8</td>
    </tr>
<tr>
    <td>US01</td>
    <td>Eu, como administrador, desejo listar usuários para ter o controle de todos os coordenadores do sistema.</td>
    <td>1</td>
</tr>
<tr>
    <td>US02</td>
    <td>Eu, como administrador, desejo editar usuários para atualizar e corrigir dados dos coordenadores e administradores.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US04</td>
    <td>Eu, como administrador, desejo remover um usuário do sistema para desvinculá-lo do contexto do aplicativo.</td>
    <td>2</td>
  </tr>
<tr>
    <td>US05</td>
    <td>Eu, como administrador, desejo visualizar um usuário do sistema para ter acesso às informações detalhadas do mesmo.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US06</td>
    <td>Eu, como coordenador, desejo alterar a minha senha para garantir a segurança de meus dados.</td>
    <td>3</td>
  </tr>
<tr>
    <td rowspan="3">(EP02)<br>Manter Fórum</td>
    <td>US07</td>
    <td>Eu, como administrador, desejo editar fórum para poder atualizar e corrigir dados do fórum.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US08</td>
    <td>Eu, como administrador, desejo remover fórum para cancelar possível fórum.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US09</td>
    <td>Eu, como coordenador, desejo informar presença para contribuir com levantamento de dados de comparecimento nos fóruns.</td>
    <td>3</td>
  </tr>
<tr>
    <td rowspan="13">(EP03)<br>Gerar Formulário</td>
    <td>US10</td>
    <td>Eu, como administrador, desejo criar formulário, para disponibiliza-lo aos coordenadores de curso.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US11</td>
    <td>Eu, como administrador, desejo visualizar formulário para ter acesso às informações detalhadas do formulário específico.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US12</td>
    <td>Eu, como administrador, desejo editar formulário para corrigir ou atualizar o mesmo.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US13</td>
    <td>Eu, como administrador, desejo remover formulário, para dispensar formulários considerados desnecessários.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US14</td>
    <td>Eu, como usuário, desejo visualizar resultados do formulário para ter acesso às informações do fórum em questão.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US15</td>
    <td>Eu, como coordenador, desejo responder formulário para contribuir com as informações a serem coletadas.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US16</td>
    <td>Eu, como administrador, desejo que o sistema gere os resultados dos formulários para melhor compreensão das informações coletadas.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US17</td>
    <td>Eu, como usuário, desejo que o sistema me notifique para receber informações de eventos relacionados ao fórum.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US24</td>
    <td>Eu, como administrador, desejo criar uma pergunta mulpila escolha, para montar um formulario.</td>
    <td>13</td>
  </tr>
<tr>
    <td>US26</td>
    <td>Eu, como administrador, desejo criar uma pergunta discursiva, para montar um formulário.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US42</td>
    <td>Eu, como administrador, desejo listar formulários existentes para ter o controle de todos os formulários do sistema.</td>
    <td>1</td>
  </tr>
<tr>
    <td>US43</td>
    <td>Eu, como desenvolvedor, desejo alterar a API para que formulários criados tenham data de vencimento.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US48</td>
    <td>Eu, como desenvolvedor, desejo registrar a resposta de um coordenador para um formulário.</td>
    <td>8</td>
  </tr>
<tr>
    <td rowspan="8">(EP04)<br>Otimizar Banco de Dados</td>
    <td>US19</td>
    <td>Eu, como desenvolvedor, desejo trocar a Base da API para melhorar seu desempenho.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US20</td>
    <td>Eu como desenvolvedor desejo integrar a API com o sistema para conseguir persistir o bancos de dados de maneira remota.</td>
    <td>1</td>
  </tr>
<tr>
    <td>US27</td>
    <td>Eu como desenvolvedor desejo sincronizar o banco local com os dados remotos para não gerar duplicidade de dados.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US29</td>
    <td>Eu como desenvolvedor desejo refatorar o banco de dados local para padronizar as funções do banco.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US30</td>
    <td>Eu, como desenvolvedor, desejo criar métodos requisição de coordenador e administrador para acessar, salvar e atualizar dados em persistência global.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US31</td>
    <td>Eu, como desenvolvedor, desejo criar métodos requisição de forúm para acessar, salvar e atualizar dados em persistência global.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US32</td>
    <td>Eu, como desenvolvedor, desejo criar métodos requisição para formulário para acessar, salvar e atualizar dados em persistência global.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US33</td>
    <td>Eu, como desenvolvedor, desejo elaborar testes na API para garantir a persistência dos dados.</td>
    <td>5</td>
  </tr>
<tr>
    <td rowspan="6">(EP05)<br>Melhorar UX</td>
    <td>US21</td>
    <td>Eu, como desenvolvedor, desejo refator a view da tela inicial, para melhorar sua usabilidade.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US22</td>
    <td>Eu, como desenvolvedor, desejo refator a view do menu do administrador, para melhorar sua usabilidade.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US28</td>
    <td>Eu como coordenador, desejo visualizar uma tela inicial com as principais informações, para usufruir de todas as funcionalidades.</td>
    <td>2</td>
  </tr>
<tr>
    <td>US34</td>
    <td>Eu, como desenvolvedor, desejo refatorar a view de coordenador, para melhorar sua usabilidade.</td>
    <td>1</td>
  </tr>
<tr>
    <td>US36</td>
    <td>Eu, como desenvolvedor, desejo controlar a permissão de usuário, para que o mesmo possa utilizar de suas funcionalidades exclusivamente.</td>
    <td>2</td>
  </tr>
<tr>
    <td>US37</td>
    <td>Eu como desenvolvedor, desejo acrescentar a validação de campos para os dados, para que os mesmos estejam de acordo com o desejado.</td>
    <td>3</td>
  </tr>
<tr>
    <td rowspan="4">(EP06)<br>Conformidade dos Dados</td>
    <td>US18</td>
    <td>Eu, como desenvolvedor, desejo identificar os elementos das views para que os mesmos possam receber teste de aceitação.</td>
    <td>0.5</td>
  </tr>
<tr>
    <td>US23</td>
    <td>Eu, como desenvolvedor, desejo identificar os elementos das views para que os mesmos possam receber teste de aceitação.</td>
    <td>3</td>
  </tr>
<tr>
    <td>US38</td>
    <td>Eu, como desenvolvedor, desejo identificar os elementos das views para que os mesmos possam receber teste de aceitação.</td>
    <td>1</td>
  </tr>
<tr>
    <td>US39</td>
    <td>Eu, como desenvolvedor, desejo alterar a API para que os formulários possam ser criados sem a necessidade do fórum.</td>
    <td>3</td>
  </tr>
<tr>
<tr>
    <td rowspan="2">(EP07)<br>Notificar Usuário</td>
    <td>US44</td>
    <td>Eu, como usuário, desejo receber notificação, para plataforma Android, a respeito de novos fóruns, para me manter informado a respeito das datas de ocorrência dos mesmos.</td>
    <td>8</td>
  </tr>
<tr>
    <td>US45</td>
    <td>Eu, como usuário, desejo receber notificação, para plataforma iOS, a respeito de novos fóruns, para me manter informado a respeito das datas de ocorrência dos mesmos.</td>
    <td>8</td>
  </tr>
<tr>
    <td rowspan="3">(EP08)<br>Conformidade da aplicação</td>
    <td>US35</td>
    <td>Eu, como desenvolvedor, desejo realizar testes de aceitação, para garantir que o aplicativo esteja com todas as funcionalidades corretas.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US41</td>
    <td>Eu, como desenvolvedor, desejo refatorar o login para melhorar sua estabilidade.</td>
    <td>5</td>
  </tr>
<tr>
    <td>US46</td>
    <td>Eu, como desenvolvedor, desejo aumentar a cobertura de teste, para garantir a integridade do software.</td>
    <td>3</td>
  </tr>
</table>

# 3. _Roadmap_

<p align="justify">Com o escopo definido no <i>Product Backlog</i>, foi possível realizar a divisão das Histórias ao longo das <i>Sprints</i> planejadas.</p>
<p align="justify">A divisão foi feita levando em consideração a prioridade de cada história (Baixa, Média e Alta), além de balancear os pontos tentando distribuí-los de forma homogênea em cada <i>Sprint</i>. A exceção encontra-se na <i>Sprint</i> 5, que foi alocado mais pontos devido ter um tempo maior (14 dias). Outro fator considerado foi agregar histórias de baixa complexidade entre as prioritárias, para desenvolver o conhecimento e a maturidade da equipe.</p>

![Roadmap Fórum DEG](http://i.imgur.com/EsPORKE.png)

# 3.1 _RoadMap_ Final

<p align="justify">Durante a execução do projeto houveram mudanças no <i>product backlog</i> e essas mudanças refletiram no <i>Roadmap</i>. Além disso a falha na execução de algumas sprints e conforme o conhecimento das tecnologias usadas foi melhorado, decisões previamente feitas foram revisadas, o que também gerou mudanças no <i>Roadmap</i>. O <i>Roadmap</i> final pode ser visualizado abaixo.</p>

![Roadmap Forum DEG Final](imagens/Forum-DEG-Roadmap.png)


# 4. Quadro de Conhecimento Inicial

<p align="justify">Em referência ao conhecimento técnico de cada integrante do time, o Quadro de Conhecimento Inicial encontra-se abaixo do esperado, pela dificuldade no aprendizado da tecnologia utilizada.</p>
<p align="justify">Ao longo das <i>Sprints</i> será possível acompanhar a evolução de cada integrante do time em relação a cada tecnologia.</p>

![Quadro de Conhecimento](http://i.imgur.com/giQv9Ij.png)

# 4. Quadro de Conhecimento Final
<p align="justify">Ao final do projeto o conhecimento do time foi enriquecido e houve melhora em diferentes tecnologias. O conhecimento do time se encontra no esperado e em alguns casos acima do esperado, sendo assim podemos dizer, que com relação a agregação de conhecimento, o projeto teve um resultado satisfatório. Vale ressaltar que tecnologias como <i>NodeJS</i> e <i>RethinkDB</i> não foram analisadas para conhecimento final esperado, dado que tais tecnologias não contemplavam a gama inicial de tecnologias propostas.</p>
<p align="justify">O resultado final do quadro de conhecimento pode ser visualizado a baixo</p>

![Quadro de Conhecimento Final](imagens/conhecimento-sprint-7.png)
