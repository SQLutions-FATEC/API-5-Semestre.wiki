# Integration Tests | SQLutions

## Introdução

Este documento estabelece os parâmetros e requisitos técnicos dos Testes de Integração dentro da dimensão de DevOps da equipe SQLutions.

Os Testes de Integração são responsáveis por validar o funcionamento completo da aplicação Django em conjunto com o banco de dados MySQL, garantindo que os fluxos entre API, persistência e regras de negócio funcionem de forma consistente em um ambiente isolado e reproduzível.

---

# 1. Dimensão: DevOps

## 1.1 Visão Geral do Ambiente

Os Testes de Integração atuam como a camada de validação entre a aplicação e o banco de dados.

Enquanto testes unitários validam componentes isolados, os testes de integração verificam o comportamento real da aplicação, incluindo:

- Requisições HTTP via Django Test Client
- Execução de queries no MySQL
- Aplicação de *migrations*
- Validação de regras de negócio em cenários completos


O objetivo principal é garantir que a aplicação funcione corretamente quando todos os seus componentes estão integrados.

---

## 1.2 Parâmetros e Condições de Funcionamento

### Requisitos técnicos

**Backend:**
- Python 3.12
- Django 5.2
- pytest + pytest-django
- pytest-cov para cobertura

**Banco de dados:**
- MySQL 8.4 em container isolado
- Ambiente descartável por execução
- Migrations aplicadas automaticamente antes dos testes

---

### Ambiente de execução

O ambiente de testes é totalmente isolado via Docker e executa:

1. Inicialização do MySQL de teste
2. Healthcheck do banco
3. Execução de migrations
4. Execução dos testes de integração
5. Geração de relatório de cobertura
6. Encerramento do ambiente

---

## 1.3 Políticas de execução

### Isolamento e independência

Os testes devem ser independentes e reprodutíveis.

Cada teste deve:
- Criar seus próprios dados ou utilizar fixtures controladas
- Não depender de estado de outros testes
- Ser executável isoladamente

---

### Tempo de execução

A suíte de testes deve manter execução eficiente mesmo com banco de dados real, garantindo tempo adequado para execução em ambiente Docker.

---

### Cobertura de código

A cobertura é gerada sobre o código de produção (API e ETL), não incluindo arquivos de teste.

---

## 1.4 Estrutura de pastas


django/
└── api/
├── tests/ → testes de integração
├── tests_unit/ → testes unitários
└── fixtures/ → dados de apoio para testes


---

## 1.5 Execução dos testes

Todos os comandos devem ser executados a partir da pasta `django/`.

### Execução completa (ambiente local)

```js
pytest
```

### Execução de testes de integração
```js
pytest api/tests/ etl/tests/test_extraction.py -v
```

### Execução com cobertura
```js
pytest api/tests/ etl/tests/test_extraction.py \
  --cov=api --cov=etl \
  --cov-report=term-missing \
  --cov-report=xml
```

## 1.6 Comportamento do ambiente
| Etapa                | Descrição                       |
| -------------------- | ------------------------------- |
| Criação do banco     | Container MySQL é iniciado      |
| Migrations           | Estrutura do banco é aplicada   |
| Execução dos testes  | API + ETL são validados         |
| Geração de cobertura | Relatório de qualidade é criado |
| Finalização          | Ambiente é destruído            |

## 1.7 Fixtures

Fixtures são utilizados para fornecer dados consistentes durante os testes.

Exemplo:

```js
class ComprasIntegrationTest(TestCase):
    fixtures = ['api/fixtures/compras_golden.json']
```


Benefícios:

- Redução de setup manual
- Reprodutibilidade de cenários
- Padronização de dados de teste

### 1.8 Resultado esperado

Ao final da execução:

- Todos os testes devem passar
- Banco deve ser criado e destruído corretamente
- Cobertura deve ser gerada automaticamente
- Nenhuma dependência externa é necessária além do Docker

## 1.9 Papel no ciclo DevOps

O ambiente de integração representa o ponto central de validação do sistema.

O desenvolvedor implementa e mantém o código com testes automatizados, enquanto a validação ocorre continuamente através do ambiente de integração, que executa os testes em um banco de dados real e isolado.

Este processo garante que alterações não quebrem fluxos críticos antes de chegarem a ambientes superiores.

### 1.10 Conclusão

Os Testes de Integração garantem a confiabilidade do sistema ao validar o comportamento real da aplicação em conjunto com o banco de dados.

O uso de Docker garante isolamento, reprodutibilidade e consistência entre ambientes, tornando o processo previsível e padronizado dentro do ciclo DevOps.