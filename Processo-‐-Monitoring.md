<!-- Em nome da prática / função se especifica se é Processo ou DevOps -->
# Monitoring | SQLutions

## Introdução
Este documento detalha o papel e as responsabilidades operacionais de Monitoramento de Desempenho e Testes de Carga dentro da equipe SQLutions.

---

<!-- Abaixo descreve qual é a dimensão do processo [ processo ou devops] -->
## 1. Dimensão: **[Processo]** 

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
A rotina operacional de Engenharia de Performance e análise de gargalos deve ser utilizada em ciclos de encerramento de sprints ou logo após mudanças estruturais críticas em queries ORM, lógica de negócios complexa ou fluxos integrados com o banco de dados. O fluxo segue os seguintes passos operacionais:
  - 1. Identificação e Mapeamento de Rotas Críticas: A equipe analisa o backlog/User stories e mapeia quais endpoints ou funcionalidades sofrerão o maior impacto de acessos simultâneos (ex: rotas que realizam escritas massivas, buscas complexas ou processamento pesado de dados).
  - 2. Construção de Cenários de Usuário (Locust): O responsável operacional traduz o comportamento esperado do cliente final em ações de usuários virtuais no script do Locust, definindo caminhos comuns de acesso ao navegar pela aplicação e proporções de cliques por recurso.
  - 3. Configuração do Ambiente Limitado Local: Antes de iniciar a simulação, a equipe valida se os containers locais do projeto estão operando sob os limites restritos de hardware estabelecidos e confere o isolamento de threads no processador daquele que vai realizar os testes para garantir a fidelidade do teste.
  - 4. Execução e Monitoria: O teste de carga é iniciado com uma rampa progressiva de usuários (subida gradual) enquanto os painéis do Grafana são observados ativamente para identificar anomalias, picos de latência ou estouro de recursos físicos.
  - 5. Análise de Ruptura e Registro: Ao atingir o ponto de quebra da aplicação (onde a latência estoura ou erros começam), o teste é encerrado. Os dados extraídos do Grafana e os relatórios do Locust são cruzados para documentar formalmente a capacidade atual do software.

---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**

  - Prometheus: Mecanismo de armazenamento de métricas temporais.

  - Grafana: Plataforma de visualização e análise de dados operacionais.

  - Locust: Framework de testes de carga e desempenho.

* **Propósito de Uso:**

  - O Prometheus serve como a memória de séries temporais que raspa continuamente o comportamento do hardware e da aplicação durante o estresse, guardando os dados analíticos necessários para gerar os históricos de desempenho.

  - O Grafana atua como a interface analítica central onde a equipe lê, interpreta e correlaciona as métricas de saúde da aplicação e infraestrutura visualmente em tempo real.

  - O Locust simula o comportamento real de centenas de usuários concorrentes atacando a API de forma simultânea e distribui as requisições proceduralmente.

* **Por que foram escolhidas:**

O Locust foi escolhido por permitir a escrita de cenários de teste puramente em Python, integrando-se a estrutura Python do projeto e facilitando eventuais manutenções no sistema para avaliações e testes.

O Prometheus e o Grafana foram escolhidos por sua grande presença no mercado, documentação extensa, grande quantidade de bibliotecas, adaptação ao ambiente docker com containers, facilidade com bancos MySQL, por serem ferramentas leves comparado ao valor entregue e facilidade de escalonamento de armazenamento de logs a partir do grafana cloud.

Em questão dos desenvolvedores, a equipe consegue obter visões analíticas limpas com facilidade de exportação, o que reduz drasticamente o tempo necessário para identificar se um gargalo é causado por infraestrutura ou por uma má estruturação de código.

* **Critérios de Aceite:**
  - Todos os desenvolvedores da equipe devem ter acesso e saber ler o dashboard oficial de diagnóstico (Visão de Engenharia - Core) no Grafana local.
  - Os scripts do Locust devem estar limpos de endpoints estáticos de nuvem, operando de forma autônoma na máquina de qualquer membro do grupo que execute os comandos básicos documentados.

---

### 1.3 Entrega e Implementação
* **Descrição do Fechamento:**
  * A entrega da rotina de testes e validação de capacidade se concretiza quando os relatórios de performance são consolidados e as assinaturas de gargalo mapeadas são resolvidas em código ou transformadas em regras de escalonamento após analise da equipe e acordo com o cliente. A tarefa operacional é considerada finalizada quando o script do Locust representativo da funcionalidade é versionado e a capacidade máxima suportada pelo sistema é registrada na documentação de governança do repositório.

* **Critérios de Aceite da Entrega:**
  - O script de teste de estresse foi adicionado na pasta /deploy/monitoring/performance_tests/versions/{branch_name} sem conter quaisquer dados reais de credenciais ou chaves.

  - O ponto de quebra físico foi encontrado, medido e registrado em um README.md (ex: "A aplicação sob limite de 0.5 CPU atinge o teto operacional em X usuários simultâneos").

  - O dashboard simplificado e limpo foi testado e seu arquivo JSON correspondente foi devidamente versionado no diretório correto de monitoramento.

---

### 1.4 Procedimentos de Teste e Validação
* **Descrição da Checagem:**
A garantia de qualidade e mitigação de erros no processo de monitoramento operacional inclui as seguintes defesas e boas práticas adotadas pela equipe:
  * Isolamento Total contra Ambientes Produtivos: A execução de testes de estresse ou picos de carga é terminantemente proibida contra ambientes de produção ou servidores de Free Tier ativos em nuvem, prevenindo incidentes de indisponibilidade real e estouros de custos.
  * Uso de Massa de Dados Controlada e Fictícia: Os dados consumidos ou enviados pelo Locust em rotinas de alta carga são gerados artificialmente ou limpos, evitando poluir ambientes de homologação ou vazar informações reais de entidades do sistema.
  * Revisão e Verificação de Dashboards: Revisão crítica humana e Review sobre os modelos JSON de painéis do Grafana para remover métricas duplicadas, redundantes ou poluídas caso sejam adicionadas novos gráficos, assegurando que apenas os indicadores vitais façam parte da tela de visualização principal da equipe.
  * Nível Correto de Verbosidade dos Logs de Teste: O monitoramento operacional exige que o nível de verbosidade de logs da aplicação seja alterado para INFO ou WARNING durante o estresse, impedindo que o excesso de escrita em console mascare os resultados de CPU reais com gargalos de I/O de disco locais.