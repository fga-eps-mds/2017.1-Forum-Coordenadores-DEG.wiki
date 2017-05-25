## Histórico de Revisão
| Data | Versão | Descrição | Revisor |
|:----:|:------:|:---------:|:-------:|
| 09/05/2017 | 1.0 | Estrutura inicial | Thiago |
| 23/05/2017 | 1.1 | Introdução e escrita dos tópicos | Vitor |
| 25/05/2017 | 1.2 | Edição do tópico 4 | Vitor |

# 1. Introdução
Em certo ponto do semestre, as disciplinas GPP e MDS passam por uma mudança brusca na maneira em que as equipes devem conduzir com o planejamento e desenvolvimento do produto a ser entregue. Essa transição se dá da mudança na metodologia vinda do [Rational Unified Process](https://www.ibm.com/developerworks/rational/library/content/03July/1000/1251/1251_bestpractices_TP026B.pdf) para um conjunto de metodologias que surgiram após o [Manifesto Ágil](https://www.agilealliance.org/agile101/the-agile-manifesto/), e separamos algumas para serem utilizadas na nova etapa da disciplina, explicadas nos tópicos a seguir.
# 2. Scrum
O Scrum é uma metodologia Ágil que tem como principal foco a gestão e planejamento de projetos em geral, não se aplicando somente a projetos de desenvolvimento de Software.

![Scrum](https://s3.amazonaws.com/scrumorg-website-prod/drupal/inline-images/ScrumFramework_2000x1000.png)
## 2.1. Organização
A metodologia funciona da seguinte maneira: 
* Os projetos são divididos em ciclos, as denominados Sprints, que em geral possuem duração entre 7 à 14 dias (idealmente), onde as Sprints são iterativas e ocorrem de tempos em tempos, sempre com a mesma duração;
* As funcionalidades que devem ser desenvolvidas pela equipe devem ser separadas e colocadas no Product Backlog, que é o conjuto dessas funcionalidades, que compõem a entrega da Release;
* Deve-se então realizar o Sprint Planning, que é a atividade de planejamento da Sprint, onde é priorizada, a partir do Product Backlog, as histórias que serão implementadas naquela Sprint, levando em consideração os indicadores levantados para a Sprint (Quadro de conhecimento, qualidade, Velocity, etc);
* Reuniões diárias de no máximo 15 minutos, que ocorram sempre no mesmo lugar, devem acontecer em todos os dias de desenvolvimento da Sprint, com o objetivo de que cada pessoa diga o que foi feito até a hora da reunião ou Daily Meeting, o que será feito e os possíveis impasses para a continuação da implementação ou algo que esteja problematizando o mesmo;
* Ao final da Sprint, a equipe deve realizar uma reunião para validar o que foi implementado, dizer anonimamente o que foi Bom, Ruim e o que deve ser Melhorado na Sprint seguinte;
* Ainda na reunião, que deve acontecer em um tempo estimado de 2 horas, a equipe deve priorizar as histórias a serem desenvolvidas na Sprint seguinte;
* Com isso, todo o ciclo de repete até a entrega final do produto.

## 2.2. Papéis
O Scrum surgiu já com alguns papéis definidos que objetivam designar tarefas esepecíficas para o mesmo a fim de gerir melhor a equipe e dar o foco totalmente para a qualidade do produto e não do prcesso. O Scrum apresenta diversos papéis, mas na disciplina será utilizado apenas três. São eles:
* **Scrum Master**: assegurar que a equipe siga fielmente as práticas e valores pregados pelo Scrum;
* **Product Owner**: responsável por definir os ítens que irão compor o Product Backlog e prioriza o que deve ser implementado nas próximas Sprints, considerando o que mais agrega valor pro cliente;
* **Desenvolvedor**: papel responsável por integrar uma parte do Time de Desenvolvimento e responsável pela implementação do produto.

# 3. _Extreme Programing_ (XP)
Nascida nos Estados Unidos no final da década de 90, o XP é uma metodologia que visa melhorar a qualidade do produto desenvolvido, reduzindo tempo e os gastos. Para isso, o modelo prega uma série de valores, princípios e práticas, as quais são os principais diferenciais do método.

![Extreme Programming](https://upload.wikimedia.org/wikipedia/commons/thumb/8/84/Extreme_Programming.svg/240px-Extreme_Programming.svg.png)

Dentre os diversos valores, princípios e práticas, será utilizado na disciplina alguns desses para conquistar o objetivo e extrair o melhor da metodologia para o ambiente acadêmico. São eles:
* **Programação em pares**: No planejamento das Sprints, a equipe utiliza de um artefato bastante interessante que é o Quadro de Conhecimento. Este quadro permite que a equipe possa saber quem está melhor do que um outro membro em certa tecnologia e vice-versa. Com isso, utilizamos ele para poder definir o desenvolvimento em pares, que trata-se de separar duas pessoas para resolverem o mesmo problema, juntas, de forma a disseminar o conhecimento e igualar o nível de todos os envolvidos no problema;
* **Integração contínua**: Como a metodologia visa aumentar a qualidade do produto, é utilizado o mecanismo de integração contínua para estar sempre entregando o Software confiável e de qualidade para o cliente;
* **Deploy contínuo**: realizar a disponibilização da versão mais atual e estável do projeto assim que a mesma foi implementada e colocada na Master do projeto. Isso minimiza o esforço da equipe de sempre estar realizando o deploy e mantém o cliente atualizado de forma mais eficiente e o mais rápido possível.

# 4. Kanban
O Kanban é uma metodologia que visa transparecer o fluxo de atividades do projeto em formas de Post-its e "cartão" - significado de Kanban em Japonês. Não somente utilizado em projetos de desenvolvimento de Software, mas também em diversos projetos, essa metodologia objetiva melhorar o desempenho da equipe como um todo, reduzindo desperdício de tempo em atividades que não agreguem valor tanto para o cliente como para a equipe.

A ideia é criar um cartão ou um sinalizador que possa ser visto por todos onde existem algumas Colunas com significados específicos. Por exemplo:

![Kanban](https://d2myx53yhj7u4b.cloudfront.net/sites/default/files/kanban-1.jpg)

Nessa imagem é possível verificar as colunas de "TO DO", "DOING" e "DONE". Ou seja, as atividades que devem ser realizadas serão pregadas em "TO DO"; as que estiverem sendo feitas devem ser colocadas em "DOING"; as que já foram concluidas devem ser colocadas em "DONE". Essa organização é a mais conhecida nos modelos de Kanbans, mas o modelo não limita a quantidade de colunas a serem criadas, variando assim, da necessidade do projeto em questão.
O Kanban da equipe foi definido da seguinte maneira:
* **Backlog**: São as histórias cadastradas e selecionadas para serem implementadas na Release;
* **To Do**: Histórias priorizadas para a corrente Sprint;
* **Doing**: Histórias que já começaram a ser implementadas;
* **Test**: Histórias que foram implementadas e estão sendo testadas;
* **Review**: Histórias que devem ser revisadas pelos PO/Gestores por meio de Pull Requests;
* **Stand By**: Histórias que foram separadas por dívidas técnicas, impossibilidade de implementação;
* **Done**: Histórias concluídas;
* **Closed**: Histórias que já estão na Master do Projeto (semelhante ao Done).

# 5. Bibliografia

* http://www.desenvolvimentoagil.com.br/scrum/
* http://www.desenvolvimentoagil.com.br/xp/principios/
* https://www.ibm.com/developerworks/rational/library/content/03July/1000/1251/1251_bestpractices_TP026B.pdf
* https://www.agilealliance.org/agile101/the-agile-manifesto/
* https://www.culturaagil.com.br/kanban-do-inicio-ao-fim/