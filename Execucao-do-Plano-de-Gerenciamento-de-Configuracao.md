### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 18/04/2017 | 1.0 | Elaboração Inicial | Danilo Barros |


# 1. Introdução
<p align="justify">Este documento visa explicitar as atividades do processo de gerenciamento de configuração descrito no Plano de Gerenciamento de Configuração do projeto.</p>


# 2. Ações da equipe de Gerenciamento
<p align="justify">Este documento é de total responsabilidade da equipe de gerencia do projeto, os quais são responsáveis por identificar e realizar toda a execução do processo.</p>

# 3. Integração contínua

## 3.1 Ferramenta

Foi escolhido a ferramenta [AppVeyor](https://www.appveyor.com/) para realizar a integração contínua. Essa ferramenta foi escolhida por não necessitar nenhum _setup_ de ambiente local e possuir um plano de graça para projetos _open source_. Para a ferramenta funcionar corretamente com a tecnologia _Xamarin_ necessita apenas a configuração do arquivo .yml do _AppVeyor_.

### 3.1.2 Configurações do arquivo .yml

Para funcionamento correto e compilação correta do projeto, foi necessário adicionar passos para restaurar os pacotes _Nuget_ do projeto e configurar o caminho para o SDK 1.8.x para compilar corretamente a versão _Android_ do aplicativo.


Abaixo pode ser visto as linhas de configuração do arquivo [appveyor.yml](https://github.com/fga-gpp-mds/2017.1-Forum-Coordenadores-DEG/blob/master/appveyor.yml) do projeto. A especificação do caminho do SDK foi necessário para resolver um [erro](https://github.com/appveyor/ci/issues/1486) que surgiu em uma atualização do _Visual Studio_ da semana do dia 10/04/2017, onde a _build_ do _Xamarin Android_ quebra pelo _msbuild_ do _Visual Studio_.
```
before_build:
- ps: >-
    nuget restore ForumDEG.sln
environment:
    project_name: 'ForumDEG'
    JavaSdkDirectory: C:\Program Files (x86)\Java\jdk1.8.0

```

Foi configurado também onde será compilado a imagem da solução e a configuração da _build_:
```
configuration: Release

image: Visual Studio 2017
```
### 3.1.3 Comentários sobre a ferramenta

A ferramenta possui uma integração muito boa com a plataforma _Windows_ e suas ferramentas. Por não necessitar de configurações locais, _downloads_ ou pagamento para utilização de seus serviços no contexto do projeto, se tornou uma escolha muito atrativa para a equipe. A comunidade e equipe da ferramenta é muito ativa e solicita quando um erro é encontrado, propiciando um suporte rápido e correto. A ferramenta também suporta deploy contínuo para lojas da _Google_ e execução de testes unitários e de integração em sua _build_.
