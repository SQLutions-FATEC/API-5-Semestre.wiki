# Monitoring | SQLutions

## Introdução
Este documento estabelece os parâmetros e requisitos técnicos de **Monitoramento** dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente
* **Objetivo:**
  - O ecossistema de Monitoramento e Testes de Carga utilizados para testar gargalos atua como a camada de observabilidade, garantia de resiliência e planejamento de capacidade da aplicação. A partir das tecnologias utilizadas teremos a capacidade de monitorar o comportamento do sistema sob estresse físico e lógico.
  - Seu principal objetivo é identificar preventivamente gargalos de infraestrutura (CPU, Memória, Escrita em Disco) e concorrência (Bloqueio de Threads, Esgotamento de Pools de Banco de Dados) no backend Python. Através da emulação de restrições severas de hardware a partir de containers e da geração de tráfego sintético volumoso do locust, a equipe garante que o software seja resiliente o suficiente para operar com eficiência nas limitações de instâncias Free Tier na nuvem antes de atingir o ambiente de produção, além de apontar quando um escalonamento é necessário.

---

### 1.2 Parâmetros e Condições de Funcionamento
* **Requisitos Técnicos:**
  - Métricas e Observabilidade: O ambiente utiliza o Prometheus como banco de dados temporal para raspagem (scraping) ativa de métricas expostas pela aplicação, e o Grafana para a renderização, consolidação e visualização de dashboards em tempo real para identificação de possíveis problemas com a saúde da aplicação.
  - Geração de Carga (Estresse): A simulação de tráfego e usuários simultâneos é executada através do Locust, operando de forma isolada para não distorcer o consumo real de recursos da aplicação monitorada.
  - Limitação de Recursos (Emulação de Hardware): Para simular a escassez de recursos de ambientes de nuvem de entrada (ex: AWS t3.micro), os containers Docker do projeto podem ser modificados para operar sob limites estritos de hardware extremamente baixos configurados via cgroups:
    - Container do Backend (Python): Limitado ao teto de 0.5 vCPU e 512 MB de memória RAM.
    - Container do Banco de Dados (Postgres): Limitado ao teto de 1.0 vCPU e 1 GB de memória RAM.

* **Políticas de Automação e Segurança:**
  - Métrica Alvo de Sucesso (Método RED): A aplicação é considerada estável se mantiver a Taxa de Erros HTTP 5xx abaixo de 1% e a latência de entrega em percentil p95 abaixo de 200ms sob a carga normal estimada para o projeto.
  - Gestão de Massa de Testes: Os scripts do Locust incluídos no repositório devem utilizar URLs relativas apontando para o ambiente local (localhost) e dados de entrada (massa de teste) 100% fictícios, sendo proibida a inclusão de credenciais ou endpoints de produção no código versionado.

#### 1.2.1 Endereços para acesso
**Grafana:**
  - http://localhost:3001
 
**Prometheus:**
  - http://localhost:9090

**Locust:**
  - http://localhost:8089 (Só funciona com o modo de execução com interface web)

---

### 1.3 Configuração do Ambiente de Testes

O arquivo de configuração centralizado que define os limites físicos do ambiente de testes é o docker-compose.yml.
Abaixo está um exemplo das configurações utilizadas para realizar os testes.

**Aviso:** O exemplo a seguir utiliza a cpu Ryzen 5 5600GT, adaptações para o processador utilizado localmente podem ser necessárias, explicarei a seguir o que cada linha importante faz para alteração manual do arquivo.
```yaml
version: '3.8'

services:
  # -------------------- Database --------------------
  custom-mysql:
    build:
      context: ./mysql
    container_name: mysql-db
    environment:
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - mysqldata:/var/lib/mysql
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
    healthcheck:
      test: ["CMD", "mysqladmin" ,"ping", "-h", "127.0.0.1", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 10s

  # -------------------- Backend --------------------
  backend:
    build:
      context: ../django
      dockerfile: ../deploy/backend/Dockerfile
    container_name: django-app
    command: ["python", "manage.py", "runserver", "0.0.0.0:8000"]
    ports:
      - "8000:8000"
    env_file:
      - .env
    environment:
      - DB_NAME=${MYSQL_DATABASE}
      - DB_USER=${MYSQL_USER}
      - DB_PASSWORD=${MYSQL_PASSWORD}
      - DB_HOST=custom-mysql
      - DB_PORT=3306
      - RUN_SEED=${RUN_SEED:-false}
      - DATABASE_POOL_SIZE=5
      - LOG_LEVEL=INFO
    depends_on:
      custom-mysql:
        condition: service_healthy
    volumes:
      - ../django:/app
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
```
---

Diretiva | Função Técnica | Impacto no Diagnóstico de Gargalos
-- | -- | --
cpus: '0.5' | Limita o container Python a meio núcleo de CPU. | Permite validar se o código sofre com CPU Throttling ou processamento ineficiente de JSON/Dados.
memory: 512M | Estipula o teto máximo de memória RAM do app. | Expõe vazamentos de memória (Memory Leaks) e picos de latência causados pelo comportamento do Garbage Collector do Python.
DATABASE_POOL_SIZE=5 | Limita a quantidade de conexões ativas com o banco. | Simula a escassez do Free Tier e valida se as requisições estão empilhando por falta de conexão disponível.

### 1.4 Estrutura de Pastas e Responsabilidades
As pastas de importancia para o monitoramento ficam dentro da pasta deploy do repositório do backend do projeto, elas são:
  - monitoring: Pasta principal para tudo relacionado a monitoramento do projeto
  - grafana: Configurações principais para o grafana como, modelos em json para gráficos de monitoramento (dashboards_models), fontes de alimentação (provisioning) de dados como prometheus e criação de pastas para importação dos dashboards.
  - mysql_exporter: Configurações do exportador de métricas do mysql
  - perfomance_tests: Configuração principal para o locust com os cenários de teste da aplicação, possui pastas de:
    - smoke_tests: Roda um teste fixo de todos os endpoins por pouco tempo
    - stress_tests: Essa pasta tem os arquivos para serem modificados e rodarem os testes de estresse por tempo prolongado.
  - prometheus: Configuração principal dos urls do prometheus

```text
├── monitoring
│   ├── grafana
│   │   ├── dashboards_models
│   │   │   ├── Django_Dashboard.json
│   │   │   └── MySQL_Dashboard.json
│   │   ├── Dockerfile
│   │   └── provisioning
│   │       ├── dashboards
│   │       │   └── dashboards.yaml
│   │       └── datasources
│   │           └── datasource.yaml
│   ├── mysql-exporter
│   │   ├── Dockerfile
│   │   └── mysql-exporter.cnf
│   ├── perfomance_tests
│   │   ├── smoke_test
│   │   │   ├── locust.conf
│   │   │   └── locustfile.py
│   │   └── stress_tests
│   │       ├── locust.conf
│   │       └── locustfile.py
│   └── prometheus
│       ├── Dockerfile
│       └── prometheus.yml
```

---

### 1.5 Métricas Obrigatórias de Monitoramento

Para identificar com clareza a causa raiz de uma brusca queda de performance, o Dashboard do Grafana deve focar estritamente nas seguintes métricas coletadas pelo Prometheus:
  - Rate (Taxa): Volume de requisições por segundo (RPS). Identifica anomalias e picos de tráfego.
  - Errors (Erros): Volume e proporção de respostas HTTP 5xx. Indica que a aplicação quebrou sob pressão.
  - Duration (Duração): Tempo de resposta medido em percentis p95 e p99. Revela a lentidão percebida pelos usuários mais afetados na fila de concorrência.
  - Esgotamento do Pool de Banco de Dados: Mede conexões ativas vs limite do pool. Linhas horizontais perfeitas no limite configurado indicam que a aplicação travou esperando liberação do banco.

---

### 1.6 Execução dos Testes de Carga

Todos os comandos devem ser executados a partir do diretório onde o Locust está configurado.

É possível rodar sem esta parte do comando mas os testes podem não ser consistentes

#### 1.6.1 Modo interface gráfica
```bash
locust -f deploy/monitoring/performance_tests/locustfile.py
```

Explicação:
  - locust -f locustfile.py: Inicia o servidor web do Locust na porta padrão 8089.

Abrir http://localhost:8089 no navegador para configurar o teste.

#### 1.6.2 Modo sem interface
```bash
locust -f deploy/monitoring/performance_tests/locustfile.py --headless -u 50 -r 5 -t 10m --host=http://localhost:8000
```

Explicação das flags:
  - --headless: Desativa a interface web e roda o teste imediatamente no terminal.
  - -u 50: Define o pico máximo de 50 usuários simultâneos.
  - -r 5: Define a taxa de subida (Spawn Rate). Sobe 5 novos usuários por segundo até atingir 50.
  - -t 10m: O teste roda por 10 minutos e para sozinho.
  - --host: Diz para o Locust qual é a URL do container Docker do seu backend Python.

---

### 1.7 Possibilidades de Escalonamento baseado nos resultados dos Testes

Os dados obtidos através do cruzamento entre as métricas de estresse do Locust e a telemetria de aplicação do Grafana servem para correlacionar o comportamento do software sob carga e validar o modelo de arquitetura de nuvem planejado pela equipe. O principal gargalo identificável através dos painéis atuais é:

    Latência Alta + Pool de Banco no Teto: Identificado no monitoramento do MySQL quando as conexões ativas atingem o limite máximo configurado simultaneamente, gerando filas de espera na API. A solução envolve o redesenho de queries ineficientes (como o problema de consultas N+1) ou o aumento controlado do pool no backend, justificando diretamente a necessidade de transição de fases da nossa infraestrutura.

#### 1.7.1 Testes executados

A partir dos testes de fumaça e estresse executados localmente, validamos as premissas de escalabilidade contidas no Plano de Escalabilidade e Infraestrutura (SaaS Exclusivo) do projeto:

  -  Validação da Operação Inicial (Fase 1): O monitoramento das conexões ativas do banco e o tempo de resposta da API sob carga controlada justificam a escolha inicial de 1x Tarefa no AWS ECS Fargate (1 vCPU / 3 GB RAM) e 1x AWS RDS MySQL (db.t4g.micro), garantindo estabilidade para o volume inicial de usuários sem desperdício financeiro.

  -  Gatilhos para Escalabilidade Horizontal (Fases 2 e 3): Em vez de utilizarmos métricas brutas de hardware local, os gatilhos para o acionamento do balanceador de carga (ALB) e das regras de Auto Scaling no AWS Fargate serão orientados pelo tempo de resposta (latência) da API e volume de requisições por segundo (RPS) medidos na aplicação. Se a latência média ultrapassar o limite aceitável sob estresse, a nuvem clonará novos contêineres automaticamente para dividir o tráfego, conforme arquitetado no planejamento de negócios da plataforma Synthesi.