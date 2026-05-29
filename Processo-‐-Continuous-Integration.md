# Documentação – Continuous Integration (CI) | SQLutions

## Introdução
Este documento detalha o papel e as responsabilidades operacionais de **Continuous Integration (CI)** dentro da equipe SQLutions.

---

## 1. Dimensão: **DevOps** 

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
  A rotina é iniciada automaticamente quando um desenvolvedor realiza um push na branch de desenvolvimento. O GitHub Actions intercepta a alteração e inicia processos paralelos para Frontend e Backend. O fluxo segue uma esteira de dois passos: primeiro, faz o checkout do código e executa uma validação rápida (instalação de dependências, linter e testes unitários básicos). Se o código for aprovado, o fluxo avança para a fase secundária. No Frontend, essa fase realiza o build do projeto e mede a cobertura de testes. No Backend, o pipeline levanta um container Docker com um banco MySQL, aguarda sua prontidão, executa as migrações (Evolutionary DB) e dispara testes de integração completos contra essa base real. A demanda só é considerada concluída e segura quando todos esses passos terminam com status de sucesso.

---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**
  GitHub Actions, Node.js (npm), Python (pip), Docker & Docker Compose, MySQL, Vitest, Pytest, Flake8.

* **Propósito de Uso:**
  O GitHub Actions orquestra todo o processo e provisiona as máquinas virtuais. Node.js e Python fornecem os ambientes de execução para as aplicações. O ecossistema Docker virtualiza o banco de dados MySQL exclusivamente para os testes do backend. As bibliotecas Vitest e Pytest são os motores responsáveis por rodar os testes e gerar relatórios, enquanto o Flake8 e o linter do npm garantem a padronização do código.

* **Por que foram escolhidas:**
  Foram escolhidas por serem ferramentas nativas de seus respectivos ecossistemas (Node/Python) e garantirem alta compatibilidade. O uso do GitHub Actions centraliza o código e o pipeline na mesma plataforma, reduzindo a complexidade de gestão. O uso do Docker para o banco de dados assegura que os testes de integração do backend sejam precisos e próximos da realidade de produção, sem gerar custos de hospedagem extra.

* **Critérios de Aceite:**
  * O pipeline completo deve rodar de forma 100% automatizada e headless, sem necessidade de intervenção humana.
  * O ambiente de banco de dados deve ser criado e destruído dinamicamente a cada execução.

---

### 1.3 Entrega e Implementação
* **Descrição do Fechamento:**
  A atividade do pipeline é validada por meio de "status checks" verdes nas plataformas de versionamento de código. Quando um código atravessa os Estágios 1 e 2 sem apresentar falhas, a entrega é homologada automaticamente. O time tem certeza da qualidade pois a automação provou que o código está no padrão (Lint), a lógica funciona isoladamente (Testes Unitários), a integração com o banco persiste os dados corretamente (Testes de Integração) e o empacotamento não quebra (Build).

* **Critérios de Aceite da Entrega:**
  * Status "Passed" em todos os jobs do GitHub Actions (Frontend e Backend).
  * Geração do relatório de cobertura para o Frontend.
  * Migrações de banco de dados aplicadas sem conflitos no Backend.

---

### 1.4 Procedimentos de Teste e Validação
* **Descrição da Checagem:**
  O coração desta prática é a própria verificação automatizada. A prevenção de erros ocorre em camadas:
  - Análise Estática: npm run lint e flake8 analisam a sintaxe e o estilo do código em busca de anti-patterns antes mesmo de tentar executá-lo.
  - Testes Unitários: O Vitest atua validando regras de negócios isoladas no Frontend de forma veloz.
  - Testes de Integração: O Pytest valida fluxos complexos do Backend interagindo diretamente com as tabelas do MySQL criado pelo Docker, garantindo que a comunicação entre API e Persistência de Dados funcione integralmente.