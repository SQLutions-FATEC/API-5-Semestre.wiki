# Requirement Tracking | SQLutions

## Introdução
Este documento estabelece os parâmetros e requisitos técnicos do rastreamento de requisitos **Requirement Tracking** dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente
* **Objetivo:**
  - O Requirement Tracking no contexto de DevOps visa garantir a rastreabilidade entre os requisitos definidos pela equipe SQLutions e as alterações realizadas no código-fonte do projeto. A equipe utiliza o Jira como ferramenta de gerenciamento de demandas e o GitHub como plataforma de versionamento. A integração entre essas ferramentas permite acompanhar todo o ciclo de desenvolvimento de uma funcionalidade, desde a criação da tarefa até sua implementação. Cada requisito recebe um identificador único no Jira, utilizado na criação de branches, commits e Pull Requests. Assim sendo possível relacionar diretamente alterações no código às demandas originalmente registradas.

  - O processo de rastreabilidade ocorre através dos seguintes passos:

1. Criação de cards no Jira;
2. Utilização de branches para cada card, especificadas através do identificador;
3. Padronização de commits utilizando Conventional Commits;
4. Associação de Pull Requests aos cards correspondentes;
5. Realização dos Code Review antes da integração das alterações.

---

### 1.2 Parâmetros e Condições de Funcionamento
* **Requisitos Técnicos:**

  - **Jira:** Responsável pelo gerenciamento das demandas, organização do backlog e acompanhamento das tarefas do projeto. Cada requisito recebe um identificador, permitindo relacionar funcionalidades desenvolvidas às solicitações registradas pela equipe.

  - **GitHub:** Utilizado para versionamento do código-fonte, gerenciamento de branches e Pull Requests e pelo processo de revisão de código antes de sua integração.

  - **Conventional Commits:** Padrão adotado pela equipe para padronização das mensagens de commit, facilitando a leitura do histórico do projeto e melhorando a rastreabilidade das alterações implementadas.

  - **Estratégia de Branches:** Adotado a separação de branches de desenvolvimento em diferentes níveis, em **branch main**, **branch develop** e **branch tarefa**, seguindo um padrão de nomenclatura associado ao identificador único do card, permitindo compreender qual requisito está relacionado a cada implementação.

  - **Pull Requests:** Toda alteração deve ser enviada através de Pull Requests para possibilitar revisão e validação antes do merge. Assim como a Estratégia de Branches, é seguido um padrão de nomenclatura relacionado ao card da tarefa no Jira, facilitando a identificação do requisito associado à implementação.

  - **Code Review:** Antes da implementação do código, é realizado o processo de Code Review, no qual outros membros da equipe analisam o código desenvolvido com o objetivo de identificar possíveis erros, inconsistências, problemas de padronização ou oportunidades de melhoria antes que a alteração seja integrada ao ambiente principal.

* **Políticas de Automação e Segurança:**

  - Toda branch deve possuir referência ao card correspondente no Jira;
  - Todo commit deve seguir o padrão de Conventional Commits adotado pela equipe;
  - Pull Requests abertos devem conter referência à tarefa relacionada;
  - Nenhuma alteração pode ser integrada diretamente na branch main;
  - O processo de merge deve ocorrer apenas através de Pull Requests;
  - O código deve passar pelo Code Review antes da aprovação;
  - As branches de desenvolvimento são utilizadas para integração das funcionalidades da sprint atual;
  - A branch main representa exclusivamente versões estáveis do sistema.