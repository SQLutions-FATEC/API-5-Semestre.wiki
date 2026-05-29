# Continuous Integration | SQLutions

## Introdução
Este documento estabelece os parâmetros e requisitos técnicos de **Continuous Integration** dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente
* **Objetivo:**
  - O processo de Continuous Integration (CI) atua como a primeira linha de defesa e validação do código produzido pela equipe. No contexto de DevOps da SQLutions, ele garante que qualquer alteração enviada para a branch de desenvolvimento seja testada de forma contínua, automatizada e isolada. Ao dividir a execução em estágios (um rápido para análise estática/testes unitários e outro complexo para build/integração com banco de dados), o CI minimiza a introdução de regressões, assegura a integridade do código e mantém os sistemas sempre em um estado seguro e pronto para possíveis deploys.

---

### 1.2 Parâmetros e Condições de Funcionamento
* **Requisitos Técnicos:**
  - O CI opera inteiramente sob a infraestrutura do GitHub Actions, utilizando instâncias baseadas em ubuntu-latest. Para o Frontend, requer a configuração do Node.js (versão 20) com suporte a cache do npm. Para o Backend, exige Python 3.12 (com cache do pip), instalação de pacotes de sistema Linux (pkg-config, default-libmysqlclient-dev, build-essential) e suporte a containers via Docker Compose. A infraestrutura de testes de backend depende da injeção segura de variáveis de ambiente geradas no próprio runner para orquestrar um banco MySQL efêmero. O banco de dados passa por um mecanismo de healthcheck (tolerância de até 60 segundos) antes da execução das migrações e testes.

* **Políticas de Automação e Segurança:**
  - Os pipelines são disparados automaticamente através de eventos de push nas branches de desenvolvimento. A automação segue uma política de Fail-Fast dividida em dois estágios dependentes:
    - O Estágio 1 (Commit Build) valida linting e testes unitários rápidos.
    - O Estágio 2 só é acionado se o Estágio 1 for bem-sucedido, economizando recursos.
  - Do ponto de vista de segurança e qualidade, não é permitido ignorar a análise estática (ESLint/Flake8). Além disso, o backend opera em um banco de dados isolado com credenciais temporárias criadas em tempo de execução, garantindo que testes destrutivos ou dados sensíveis não afetem ambientes externos. Cobertura de testes é exigida no frontend como critério final de sucesso.