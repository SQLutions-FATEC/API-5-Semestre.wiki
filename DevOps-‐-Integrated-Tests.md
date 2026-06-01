# Integration Tests | SQLutions

## Introdução

Este documento estabelece os parâmetros e requisitos técnicos dos Testes de Integração dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente

**Objetivo:**

Os Testes de Integração atuam como a segunda camada de validação automatizada dentro da esteira de Integração Contínua (CI), complementando os Testes Unitários. Enquanto os testes unitários validam funções e componentes de forma isolada, os Testes de Integração verificam a comunicação real entre as camadas da aplicação.

Seu principal objetivo é garantir que os endpoints da API Django processem requisições HTTP corretamente, interajam adequadamente com o banco de dados MySQL e retornem resultados consistentes ao usuário.

Ao serem executados automaticamente durante a validação de Pull Requests, os Testes de Integração ajudam a identificar problemas de comunicação entre API, modelos e banco de dados antes que alterações cheguem aos ambientes de homologação e produção.

---

### 1.2 Parâmetros e Condições de Funcionamento

#### Requisitos Técnicos

* **Ecossistema Backend:** A infraestrutura de testes é baseada no ecossistema `pytest`, operando em conjunto com o plugin `pytest-django` para integração nativa com o framework Django 5.2 e o interpretador Python 3.12. O rastreamento de cobertura é realizado através de `pytest-cov` e `coverage`.

* **Banco de Dados de Teste:** O ambiente utiliza um banco de dados MySQL 8.4 temporário e isolado, provisionado automaticamente antes da execução dos testes. Todas as migrations da aplicação são aplicadas no banco temporário, que é destruído ao final da execução.

* **Ambiente de Execução:** Os Testes de Integração são executados automaticamente na mesma esteira de CI definida pela equipe DevOps, com provisionamento adicional de um banco MySQL temporário para validação da persistência dos dados.

---

#### Políticas de Automação

* **Isolamento Obrigatório de Dados:** Cada teste deve ser completamente autossuficiente. Todos os dados necessários para execução devem ser criados no próprio teste ou carregados por fixtures. Nenhum teste pode depender de dados criados por outros testes.

* **Tempo Limite de Execução (Timeout):** Devido ao uso de banco de dados real e requisições HTTP internas, a suíte completa de Testes de Integração deve manter tempo de execução inferior a **10 minutos**.

* **Cobertura e Aprovação em CI:** Os Testes de Integração participam da cobertura global auditada pela equipe DevOps e devem ser executados com sucesso para aprovação dos Pull Requests conforme as políticas definidas para o projeto.

---

### 1.3 Configuração do Ambiente

O arquivo de configuração central dos testes é o `pytest.ini`, localizado em `django/`. Ele foi configurado pelo DevOps e **não deve ser alterado sem alinhamento com o responsável DevOps**.

```ini
[pytest]
DJANGO_SETTINGS_MODULE = api.settings
python_files = tests.py test_*.py *_tests.py
django_find_project = true

markers =
    integration: testes que validam comunicação entre API e banco de dados
    unit: testes unitários isolados sem banco de dados

addopts = -v --cov=api --cov-report=term-missing

testpaths = api/tests api/tests_unit
```

#### O que cada diretiva faz

| Diretiva                 | Função                                                     |
| ------------------------ | ---------------------------------------------------------- |
| `DJANGO_SETTINGS_MODULE` | Aponta para o `settings.py` da aplicação                   |
| `markers`                | Registra oficialmente os marcadores `integration` e `unit` |
| `addopts`                | Aplica saída detalhada e cobertura automaticamente         |
| `testpaths`              | Define as pastas onde o pytest procura os testes           |

---

### 1.4 Estrutura de Pastas e Responsabilidades

```text
django/
├── pytest.ini
└── api/
    ├── tests/
    │   ├── __init__.py
    │   └── test_*.py
    ├── tests_unit/
    │   ├── __init__.py
    │   ├── testing_guide.md
    │   └── test_unit_*.py
    └── fixtures/
        ├── compras_golden.json
        ├── evolucao_gastos_golden.json
        └── fornecedores.json
```

| Pasta             | Tipo de teste | Usa banco real | Marcador obrigatório       |
| ----------------- | ------------- | -------------- | -------------------------- |
| `api/tests/`      | Integração    | ✅ Sim          | `@pytest.mark.integration` |
| `api/tests_unit/` | Unitário      | ❌ Não          | `@pytest.mark.unit`        |

> Testes fora da pasta correta podem não ser identificados adequadamente pelos filtros utilizados na esteira de CI.

---

### 1.5 Marcadores Obrigatórios

Toda classe de teste deve declarar o marcador correspondente ao tipo de teste executado.

#### Testes de Integração

```python
import pytest
from django.test import TestCase

@pytest.mark.integration
class NomeDoRecursoIntegrationTest(TestCase):
    pass
```

#### Testes Unitários

```python
import pytest

@pytest.mark.unit
class NomeDoRecursoUnitTest:
    pass
```

---

### 1.6 Execução dos Testes

Todos os comandos devem ser executados a partir da pasta `django/`.

```bash
cd django
```

| Comando                                             | O que faz                           |
| --------------------------------------------------- | ----------------------------------- |
| `pytest -m integration`                             | Executa apenas testes de integração |
| `pytest -m unit`                                    | Executa apenas testes unitários     |
| `pytest`                                            | Executa toda a suíte de testes      |
| `pytest api/tests/test_alertas.py`                  | Executa um arquivo específico       |
| `pytest -m integration --collect-only`              | Lista os testes sem executá-los     |
| `pytest -m integration --cov=api --cov-report=html` | Gera relatório HTML de cobertura    |

O relatório HTML de cobertura é gerado em:

```text
htmlcov/index.html
```

permitindo a análise detalhada da cobertura dos endpoints e fluxos testados.

---

### 1.7 Comportamento Automático do Ambiente

O ambiente gerencia automaticamente os seguintes processos:

| Evento                           | Momento                      |
| -------------------------------- | ---------------------------- |
| Banco de dados temporário criado | Antes da execução dos testes |
| Migrations aplicadas             | Antes da execução dos testes |
| Dados revertidos                 | Após cada teste              |
| Banco temporário destruído       | Após o término da execução   |

---

### 1.8 Fixtures Disponíveis

Fixtures são arquivos JSON utilizados para pré-carregar dados de teste no banco temporário.

| Arquivo                                | Conteúdo                        |
| -------------------------------------- | ------------------------------- |
| `fixtures/fornecedores.json`           | Dados de fornecedores           |
| `fixtures/compras_golden.json`         | Dados de compras para validação |
| `fixtures/evolucao_gastos_golden.json` | Dados de evolução de gastos     |

Exemplo de utilização:

```python
from django.test import TestCase

class NomeIntegrationTest(TestCase):
    fixtures = [
        'api/fixtures/compras_golden.json'
    ]
```

O uso de fixtures reduz a necessidade de criação manual de grandes volumes de dados durante o `setUp`.

---

### 1.9 Resultados da Execução

Os Testes de Integração são executados automaticamente durante a validação dos Pull Requests juntamente com os demais checks da esteira de CI.

A aprovação do Pull Request depende da conclusão bem-sucedida da suíte de testes e do atendimento aos critérios de qualidade definidos pela equipe DevOps.

