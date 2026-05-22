# Database | SQLutions

## Introdução
Este documento estabelece os parâmetros e requisitos técnicos de **Database** dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente
* **Objetivo:**
  - A gestão de Database no contexto de DevOps da equipe SQLutions visa garantir que os ambientes de desenvolvimento, testes (CI/CD) e produção possam ser provisionados de forma rápida, previsível e automatizada. Através da criação de comandos customizados no Django (`management/commands`), a equipe assegura a correta inicialização de schemas (via `smart_migrate.py`), o versionamento de estados do banco para testes ("Golden Database" através de `generate_fixture.py` e `setup_to_fixture.py`) e a injeção controlada de dados para simulação de cenários reais (`seed_db.py` e `seed_dynamic.py`). Essas práticas mantêm os sistemas operando de forma contínua e escalável, reduzindo gargalos de configuração e inconsistências entre os ambientes, além de acelerar substancialmente as rotinas de testes automatizados nas esteiras de integração contínua.

---

### 1.2 Parâmetros e Condições de Funcionamento
* **Requisitos Técnicos:**
  - **Engine de Banco de Dados:** A aplicação utiliza MySQL, operando nativamente no ambiente de produção ou através de containers Docker, exigindo integridade de conexão entre a API e o banco no momento do startup.
  - **Automação de Migrações (Schema Management):** Ao invés de usar o modelo padrão e lento em novos setups, a infraestrutura adota o comando inteligente `smart_migrate.py`. Ele identifica se o banco de dados está vazio e, em caso positivo, executa uma migração "from scratch" limpa, marcando as demais como concluídas. Caso contrário, executa as migrações incrementais do Django. Isso acelera o setup limpo e reduz a quantidade de operações em containers e bancos vazios em produção.
  - **Provisionamento de Dados (Seeding):**
    - `seed_dynamic.py`: Permite a geração de dados simulados em grande escala (usando a biblioteca Faker) através de parâmetros dinâmicos (`--programs`, `--projects`). Fundamental para testes de carga, escalabilidade e testes de estresse em ambiente de simulação.
  - **Gerenciamento de Fixtures (Golden Database):**
    - `generate_fixture.py`: Utilitário para realizar o dump do estado do banco para arquivos JSON, para uso posterior como fixtures durante testes e aplicando automaticamente o reajuste de propriedades de arquivos (chown baseado no UID/GID do host), resolvendo falhas comuns de permissão onde o Docker salva arquivos como `root`.
    - `setup_to_fixture.py`: Isola a rotina pesada de `setUp` de testes e a exporta como fixture. O Django carrega o banco de dados temporário, inicializa as funções e "congela" seu estado.

* **Políticas de Automação e Segurança:**
  - **Isolamento de Ambientes de Teste:** Toda a geração de fixtures (`setup_to_fixture.py`) isola os dados executando o setup dentro de bancos de dados efêmeros de teste do Django. Isso impede que sujeira ou conflitos interfiram nos bancos de desenvolvimento ou produção. Isso é uma característica do Django e uma das justificativas para seu uso.
  - **Permissões de Diretórios no Docker:** A política de automação prevê ativamente que artefatos gerados pelo sistema em contêineres sejam chown-ed de volta para o usuário hospedeiro, prevenindo impasses de permissão em edição de código local e falhas na esteira de CI/CD.
  - **Performance em Integração Contínua (CI):** A estratégia de Golden Database foi projetada para mitigar timeouts do banco e lentidão. O carregamento direto das tabelas a partir de fixtures reduz em ordens de magnitude o tempo e o consumo computacional nos runners de integração (como no GitHub Actions/SonarCloud).
  - **Controle de Reset e Limpeza (TearDown/Clear):** A injeção de novos dados dinâmicos com `seed_dynamic.py --clear` e o comando nativo garante que o banco seja consistentemente limpo e reconstruído sem afetar estruturas primárias, garantindo o princípio de idempotência nos deploys e testes.
