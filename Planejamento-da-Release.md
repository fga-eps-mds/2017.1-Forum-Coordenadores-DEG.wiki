# 1. Planejamento da _Release_

<p align="justify">Iniciada no dia 22/04/2017 e com estimativa de término no dia 22/05/2017, foram definidas 6 <i>Sprints</i> para dar continuidade ao projeto. A semana inicial foi destinada a ajustes em pontos apontados no <i>feedback</i> da Primeira <i>Release</i>, e designada também para o planejamento da Segunda <i>Release</i>. Com isso, as <i>Sprints</i> destinadas ao desenvolvimento iniciaram no dia 29/04/2017.</p>
<p align="justify">Foi definido em conjunto que o ponto base para pontuar as histórias é a funcionalidade Listar Usuários, que consiste em fazer uma requisição ao Banco e mostrar o Array em uma ListView. Essa funcionalidade equivale a 1 ponto.</p>

# 2. _Product Backlog_

<p align="justify">Através da técnica de <i>Planning Poker Scrum</i> realizada entre a equipe, foi planejado a pontuação de cada História, e com isso chegou-se nos Pontos Planejados para a Release (PRP), que foi de <b>127,5 pontos.</b></p>
<p align="justify">No quadro abaixo estão presentes todas as Histórias de Usuário planejadas para a Segunda Release, além de algumas Histórias Técnicas que serão necessárias para atingir determinadas <i>Features</i>.</P>

<table>
  <tr>
    <th>Features</th>
    <th>ID</th>
    <th>Histórias de Usuário</th>
    <th>Pontos</th>
  </tr>
  <tr>
    <td rowspan="5">(FT01)<br>Manter Usuário</td>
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
    <td rowspan="3">(FT02)<br>Manter Fórum</td>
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
    <td rowspan="10">(FT03)<br>Gerar Formulário</td>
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
    <td rowspan="7">(FT04)<br>Otimizar Banco de Dados</td>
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
    <td rowspan="3">(FT05)<br>Melhorar UX</td>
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
    <td rowspan="2">(FT04)<br>Conformidade dos Dados</td>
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

# 3. _Roadmap_

<p align="justify">Com o escopo definido no <i>Product Backlog</i>, foi possível realizar a divisão das Histórias ao longo das <i>Sprints</i> planejadas.</p>
<p align="justify">A divisão foi feita levando em consideração a prioridade de cada história (Baixa, Média e Alta), além de balancear os pontos tentando distribuí-los de forma homogênea em cada <i>Sprint</i>. A exceção encontra-se na <i>Sprint</i> 5, que foi alocado mais pontos devido ter um tempo maior (14 dias). Outro fator considerado foi agregar histórias de baixa complexidade entre as prioritárias, para desenvolver o conhecimento e a maturidade da equipe.</P>

![Roadmap Fórum DEG](http://i.imgur.com/EsPORKE.png)

# 4. Quadro de Conhecimento Inicial

<p align="justify">Em referência ao conhecimento técnico de cada integrante do time, o Quadro de Conhecimento Inicial encontra-se abaixo do esperado, pela dificuldade no aprendizado da tecnologia utilizada.</p>
<p align="justify">Ao longo das <i>Sprints</i> será possível acompanhar a evolução de cada integrante do time em relação a cada tecnologia.</p>

![Quadro de Conhecimento](http://i.imgur.com/giQv9Ij.png)