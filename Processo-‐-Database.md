# Processo – Database | SQLutions

## Introdução
Este documento detalha o papel e as responsabilidades operacionais de **Database** dentro da equipe SQLutions.

---

## 1. Dimensão: **Processo** 

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
  A rotina de manipulação e alteração do Database se inicia com a chegada de uma nova demanda de negócio ou funcionalidade técnica. O fluxo segue os seguintes passos:
  1. **Análise de Requisitos:** O desenvolvedor avalia as necessidades de novos modelos, novas tabelas ou modificações nos relacionamentos existentes.
  2. **Modelagem e Migrações:** As alterações são implementadas através dos Models do Django e os scripts de migração são gerados utilizando as ferramentas nativas (`makemigrations`) para migrações incrementais e atualizando o script de migração inicial "from scratch" para migrações em bancos vazios.
  3. **Atualização de Fixtures e Seeds:** Caso as alterações estruturais afetem os dados necessários para os testes, os desenvolvedores utilizam os comandos desenvolvidos pelo time (`seed_dynamic.py` e/ou `generate_fixture.py`/`setup_to_fixture.py`) para atualizar as informações de preenchimento (Golden Database em formato JSON) garantindo compatibilidade com o novo schema.
  4. **Testes Locais:** São rodados os testes automatizados localmente, preferencialmente dentro do container da aplicação (`docker exec -it django-app python manage.py test`), para garantir que o banco em nova versão não causou regressões na lógica ou indisponibilidade.
  5. **Review e Conclusão:** O código modificado (incluindo migrações e fixtures) é submetido via Pull Request, passando pela esteira de CI para validação limpa de integração e um Code Review pela equipe antes do merge na branch principal.

---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**
  - **MySQL:** Engine do Banco de Dados.
  - **Django ORM:** Framework e Mapper para abstração de modelagem e consultas em código.
  - **Docker & Docker Compose:** Containerização para manter ambientes locais idênticos ao de CI/CD e Produção.
  - **Python Faker:** Biblioteca integrada no back-end para injeção de dados dinâmicos em massa.
  - **GitHub Actions & SonarCloud:** Ferramentas de Pipeline de CI/CD, Quality Gate e análise de código.

* **Propósito de Uso:**
  - O **MySQL** é o SGBD relacional usado no projeto.
  - O **Django ORM** traduz o modelo conceitual escrito em Python para o banco, centralizando o controle de migrações e de esquemas.
  - O **Docker** isola a instância do banco local (`mysql-db`), evitando que configurações de máquina quebrem os scripts de provisionamento.
  - O **Python Faker** permite a geração procedural de dados em grande volume para rodar testes de escalabilidade ou para mockar dados sem dados sensíveis de produção.
  - As **Pipelines** validam as alterações contra um banco provisório recém-levantado em nuvem, rejeitando falhas antes de integrações completas.

* **Por que foram escolhidas:**
  O MySQL foi um requisito do cliente, e o Django foi escolhido para ser integrado ao ecossistema por meio de Docker para garantir agilidade, abstração rápida e versionamento automático de schema. As soluções adjacentes, como os scripts customizados do Django e a biblioteca Faker, foram elaboradas especificamente para resolver desafios de "Setup de Testes" no Django, cortando drasticamente a carga em tempo e complexidade para recriar bases com muitos registros.

* **Critérios de Aceite:**
  * O uso do ORM do Django é o padrão arquitetural obrigatório para as consultas (consultas usando SQL bruto - `Raw SQL` - são desencorajadas e devem ter justificativa de performance bem elaborada).
  * Toda nova tabela ou campo deve ter o seu respectivo arquivo de migração versionado no repositório de código.
  * O acesso e a inicialização de uma versão espelho do banco de dados na máquina do desenvolvedor devem obrigatoriamente funcionar subindo os containers através do arquivo `docker-compose.yaml`.

---

### 1.3 Entrega e Implementação
* **Descrição do Fechamento:**
  A entrega funcional das modificações de rotinas ou entidades do Database se concretiza quando todo o conjunto de artefatos é validado em bloco. Isso significa que as migrações subiram de forma limpa na base de desenvolvimento, os testes da aplicação rodaram contra o novo formato com sucesso e a esteira de Integração Contínua (rodando em um banco de testes do zero) passa positivamente. A finalização ocorre formalmente pelo Merge do Pull Request e o deployment na branch correspondente a staging/produção.

* **Critérios de Aceite da Entrega:**
  * As alterações e novos dados refletem os requisitos modelados das entidades demandadas.
  * A execução local de `python manage.py test` é integralmente aprovada utilizando o docker.
  * Nenhuma migração conflita ("unapplied migrations") quando o container for inicializado do zero com o comando inteligente `smart_migrate.py`.
  * As fixtures e scripts de "seed" estão funcionais e não apresentam erros no console se chamados imediatamente após as modificações.

---

### 1.4 Procedimentos de Teste e Validação
* **Descrição da Checagem:**
  O processo de checagem contra erros do banco de dados inclui várias frentes de segurança adotadas pela equipe:
  1. **Bancos Temporários (Efêmeros) por Design:** Os testes no Django isolam execuções de checagem. Qualquer dado modificado em rotinas de teste ocorre apenas no banco temporário `test_database`, garantindo que o dev ou a produção nunca sejam sobrescritos na validação.
  2. **Congelamento por Golden Database:** Como checagem de integridade, usa-se a carga via Fixtures pré-processadas do banco. Esse estado congelado garante que cada teste se inicie sempre de um ponto válido do negócio, independentemente do que aconteceu em steps de testes anteriores.
  3. **Code Reviews Focados:** Checagem humana rigorosa no fluxo de Pull Request observando o design de models (relacionamentos, regras de exclusão em cascata, atomicidade e integridade referencial).
  4. **SonarCloud e Cobertura:** Análises estáticas acopladas à esteira para prevenir código não testado, más práticas em conexões não fechadas, ou lógicas complexas e vulneráveis de ORM que poderiam causar degradação ou estouro no limite de conexões da base MySQL.
