<!-- Em nome da prática / função se especifica se é Processo ou DevOps -->
# Processo – Requirement Tracking | SQLutions

## Introdução
Este documento detalha o papel e as responsabilidades operacionais de **Requirement Tracking** dentro da equipe SQLutions.

---

<!-- Abaixo descreve qual é a dimensão do processo [ processo ou devops] -->
## 1. Dimensão: **Processo** 

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
  O processo de Requirement Tracking inicia-se com a criação de uma tarefa no Jira, recebendo um identificador único, que será utilizado durante o ciclo de desenvolvimento. O fluxo segue os seguintes passos:

     **1.** O **Product Owner (PO)** registra a tarefa no **Jira**, recebendo seu identificador;

     **2.** Durante o planejamento da sprint, a tarefa é analisada e priorizada; 

     **3.** O desenvolvedor responsável pela tarefa cria uma branch utilizando o identificador do card;

     **4.** Os commits são registrados seguindo o padrão **Conventional Commits** e contendo referência ao identificador do card;

     **5.** Após a conclusão da tarefa e de seus requisitos, é aberto um **Pull Request (PR)** contendo referência ao card do Jira;

     **6.** Outro membro da equipe realiza o **Code Review (CR)** no código finalizado;

     **7.** Caso sejam identificados ajustes necessários, o desenvolvedor realiza as correções e atualiza o Pull Request;

     **8.** Após aprovação, o Pull Request é integrado à branch de desenvolvimento;

     **9.** Ao final da sprint, as alterações aprovadas são integradas à branch principal do projeto.
 
---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**

  - **Jira:** Gerenciamento de tarefas, requisitos e acompanhamento dos cards.
  - **GitHub:** Versionamento do código-fonte do projeto.
  - **Conventional Commits:** Padronização das mensagens de commit.

* **Propósito de Uso:**

  - O **Jira:** realiza a organização do backlog e das sprints da equipe, além do acompanhamento das tarefas através dos identificadores únicos de cada card.
  - O **GitHub:** é responsável pelo armazenamento e versionamento do código-fonte, onde também ocorre o gerenciamento de branches e Pull Requests.
  - O **Conventional Commits:** contribuiu para melhor rastreabilidade de cada card através de mensagens padronizadas de commit. 

* **Por que foram escolhidas:**
  O Jira e o Github foram escolhidos devido a utilização da equipe em API's passadas, onde podemos rastrear com precisão os cards devido a integração entre eles. O Conventional Commits tem o objetivo de padronizar os commits e facilitar o processo de rastreamento entre a equipe. 

* **Critérios de Aceite:**
  - Todas as ferramentas devem estar acessíveis aos membros da equipe.
  - Os identificadores dos cards devem ser utilizados na criação de branches, commits e Pull Requests.
  - O processo deve ser seguido por todos os integrantes do projeto.
  - As integrações entre Jira e GitHub devem permanecer operacionais.

---

### 1.3 Entrega e Implementação
* **Descrição do Fechamento:**
  Uma tarefa é considerada concluída quando sua implementação foi finalizada, revisada e integrada ao fluxo principal de desenvolvimento. A validação ocorre através da conferência dos requisitos definidos no Jira e da aprovação do Code Review. A rastreabilidade deve permitir a visualização:

     **1.** A tarefa no Jira;

     **2.** A branch utilizada;

     **3.** Os commits realizados;

     **4.** O Pull Request associado;

     **5.** A aprovação do Code Review e a implementação do código.

* **Critérios de Aceite da Entrega:**
  - Todos os requisitos definidos pela tarefa foram implementados e estão sendo cumpridos.
  - Foi seguido a padronização de commits, branches e Pull Requests.
  - Foi realizado o Code Review e Pull Request foi aprovado.
  - A implementação pode ser rastreada até o requisito original.

---

### 1.4 Procedimentos de Teste e Validação
* **Descrição da Checagem:**
  Antes da conclusão de uma tarefa, são realizadas verificações acordadas pela equipe:

     **1. Verificação da Rastreabilidade:** Conferência de que a branch criada possui referência ao identificador do card no Jira e que os commits e Pull Requests também estão vinculados ao mesmo requisito.

     **2. Validação dos commits:** Análise das mensagens de commit para garantir o padrão Conventional Commits adotado pela equipe.

     **3. Revisão de código (Code Review):** Inspeção realizada rigorosamente por outro integrante da equipe para identificar possíveis erros de lógica, problemas de padronização e vulnerabilidades.

     **4. Testes funcionais:** Execução da funcionalidade implementada para verificar se o comportamento esperado pelo requisito foi atendido.

     **5. Testes automatizados:** Execução de testes unitários para garantir que a alteração não introduziu falhas em funcionalidades existentes.