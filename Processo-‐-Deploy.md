# Deploy | SQLutions

## Introdução
Este documento detalha o papel, as responsabilidades operacionais da rotina de **Deploy** e o planejamento de evolução da infraestrutura dentro da equipe SQLutions, garantindo a entrega contínua, segura e escalável de novas versões da aplicação para os usuários finais.

---

## 1. Dimensão: DevOps

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
  A rotina de Deploy na SQLutions segue uma abordagem de Integração e Entrega Contínuas (CI/CD). O fluxo ocorre da seguinte maneira:
  1. **Análise e Chegada:** Uma nova funcionalidade ou correção é finalizada pelo desenvolvedor e enviada (*Push*) para uma *branch* secundária no repositório. Um *Pull Request* (PR) é aberto.
  2. **Validação de Pré-Deploy (Code Review e Sonar):** O código passa obrigatoriamente por uma etapa de análise estática e verificação de qualidade utilizando o **Sonar** nas PRs das *branches* secundárias. Além disso, a equipe realiza o *Code Review* manual. No Front-end, links temporários (*Previews*) são gerados automaticamente para validação visual e funcional antes de ir para o ar.
  3. **Execução do Deploy:** Após a aprovação, o código é mesclado (*Merge*) na *branch* principal (`main`). 
     * Para o Front-end, isso engatilha o *build* automático na nuvem, atualizando a interface gráfica instantaneamente.
     * Para o Back-end, a nova imagem da API é atualizada no servidor em nuvem (AWS) e os contêineres são reiniciados.
  4. **Conclusão:** O sistema, após a realização de testes de integridade, já disponibiliza a nova versão do sistema em produção.

---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**
  * **Git e GitHub:** Controle de versionamento e gatilhos de automação (Webhooks).
  * **Cloudflare Pages:** Plataforma de CI/CD e hospedagem nativa para o Front-end.
  * **Docker:** Motor de conteinerização para o Back-end.
  * **AWS (EC2 / ECS Fargate):** Servidores e infraestrutura de hospedagem para a API.
  * **AWS RDS (MySQL):** Serviço gerenciado de banco de dados relacional na nuvem.
  * **Sonar:** Plataforma de inspeção contínua de qualidade de código e segurança.

* **Propósito de Uso:**
  * O **GitHub** centraliza o código e atua como o ponto de partida de qualquer deploy, além de armazenar variáveis sensíveis.
  * O **Cloudflare Pages** assume a responsabilidade de compilar o código do Front-end (ex: Vue.js/React) e distribuí-lo globalmente, sem onerar os servidores da aplicação.
  * O **Docker** garante que a API rode em um ambiente padronizado (Linux), empacotando o código e suas dependências.
  * A **AWS** fornece a infraestrutura de processamento pesado para rodar esses contêineres e gerenciar os recursos de computação.
  * O **AWS RDS (MySQL)** garante a persistência, integridade e segurança dos dados da aplicação, oferecendo escalabilidade sob demanda e gestão simplificada.
  * O **Sonar** atua como o inspetor de qualidade, identificando bugs, vulnerabilidades e *code smells* antes que o código chegue a produção.

* **Por que foram escolheram:**
  Estas tecnologias foram adotadas para separar totalmente as responsabilidades. O Front-end no Cloudflare escala infinitamente a custo zero, enquanto a AWS gerencia o processamento seguro do Back-end e o armazenamento robusto de dados (RDS MySQL). O Docker elimina o problema de "na minha máquina funciona", e o Sonar atua como uma barreira de segurança, tornando os deploys previsíveis e à prova de falhas de ambiente ou código mal escrito.

* **Critérios de Aceite:**
  * O repositório deve estar conectado aos pipelines de automação e checagem de qualidade.
  * As variáveis de ambiente sensíveis (Credenciais de Banco, Tokens) de produção não podem estar expostas no código-fonte em hipótese alguma, devendo estar rigorosamente configuradas e gerenciadas através do **GitHub Secrets**.

---

### 1.3 Entrega e Implementação
* **Descrição do Fechamento:**
  O Deploy é considerado concluído e entregue quando as alterações feitas no código-fonte refletem perfeitamente no ambiente de produção (URL oficial do sistema) sem causar indisponibilidade para os usuários ativos e mantendo a integridade dos dados.

* **Critérios de Aceite da Entrega:**
  * O Front-end carrega corretamente sem erros de *build* ou arquivos estáticos quebrados.
  * O Back-end responde com *Status 200 OK* nas rotas atualizadas.
  * As conexões com o banco de dados (RDS MySQL) operam de maneira estável.
  * O certificado de segurança (HTTPS/SSL) continua válido e ativo após a transição da versão.

---

### 1.4 Procedimentos de Teste e Validação
* **Descrição da Checagem:**
  Para evitar que código defeituoso chegue aos usuários, a rotina de Deploy conta com as seguintes travas de segurança:
  * **Análise Estática Contínua:** Bloqueio automático do *merge* caso o Sonar identifique vulnerabilidades críticas, bugs ou se o código não atingir a cobertura mínima estabelecida.
  * **Ambientes de Homologação (Previews):** Geração de URLs de teste (via Cloudflare) para cada nova *branch* do Front-end, permitindo testar a tela antes do merge oficial.
  * **Code Review Manual:** Exigência de aprovação por pares de código (*PR Review*) antes de qualquer código ser integrado à *branch* principal.

---

## 2. Plano de Escalabilidade e Infraestrutura (SaaS Exclusivo)

### 2.1 Fase 1: Operação Enxuta (0 a 200 usuários totais)
Fase inicial focada em validar o produto utilizando a estrutura base em arquitetura de contêineres *Serverless* (Região AWS: São Paulo). Os parâmetros desta fase foram consolidados e homologados através de testes práticos de carga e estresse.

* **Backend:** 1x Tarefa no **AWS ECS Fargate** (Contêineres Serverless). Configuração validada em ambiente de teste com **1 vCPU e 3 GB de RAM** para a API, mitigando gargalos iniciais de processamento e concorrência.
* **Banco de Dados:** 1x **AWS RDS MySQL** `db.t4g.micro` (15 GB gp3). Configuração validada em teste com **2 vCPU e 1 GB de RAM**, ideal para a sustentação das consultas estruturais iniciais.
* **Front-end:** Cloudflare Pages (Plano Free - Escalabilidade automática via CDN).
* **Custo Estimado AWS:** ~USD 50 (Aprox. R$ 260/mês, englobando Fargate, RDS e um Application Load Balancer básico).

#### 💰 Modelo de Faturamento (Contrato Exclusivo)
Como o contrato é focado em um único cliente, a tarifa inicial por login deve cobrir o custo fixo de infraestrutura rapidamente, garantindo margem saudável sobre o desenvolvimento.
* **Valor Único por Login:** **R$ 35,00 /mês**
* **Exemplo de Cenário (100 logins ativos):** Faturamento de **R$ 3.500,00 /mês**
* **Métrica de Saúde:** O custo da AWS representará apenas ~7,4% da receita bruta. O ponto de equilíbrio da infraestrutura é atingido com apenas 8 logins liberados.

---

### 2.2 Fase 2: O Primeiro Gargalo (300 a 1.500 usuários totais)
A RAM do banco de dados RDS se torna o primeiro gargalo no processamento dos insights, seguido pela necessidade de dividir o tráfego simultâneo para não sobrecarregar um único contêiner.

#### O Upgrade Crítico:
* **1. Banco de Dados:** Subimos o RDS para uma `db.t4g.small`. Isso dobra a RAM do banco, permitindo que ele processe os Dashboards mais rápido sem travar.
* **2. Load Balancer (ALB):** O Balanceador de Carga passa a atuar de forma ativa na distribuição do tráfego.
* **3. Backend Redundante (Fargate):** Aumentamos a contagem desejada para **2x Tarefas no ECS Fargate**. O Load Balancer divide as requisições entre os dois contêineres. Se um contêiner travar processando um CSV pesado, a AWS automaticamente o substitui, enquanto o segundo contêiner continua atendendo os clientes sem gerar indisponibilidade.
* **Custo Estimado AWS:** ~USD 120 a USD 140 (Aprox. R$ 630 a R$ 740/mês).

#### 💰 Modelo de Faturamento (Contrato Exclusivo)
Com a expansão do uso para novos setores ou filiais da empresa, o valor por login diminui por ganho de escala, incentivando o cliente a engajar mais funcionários na plataforma.
* **Valor Único por Login:** **R$ 20,00 /mês**
* **Exemplo de Cenário (800 logins ativos):** Faturamento de **R$ 16.000,00 /mês**
* **Métrica de Saúde:** O custo de infraestrutura cai para ~4,6% da receita bruta, mantendo uma excelente margem de lucro operacional.

---

### 2.3 Fase 3: O Padrão Enterprise (10.000 a 20.000+ usuários totais)
Crescimento massivo exigindo escalabilidade elástica da API e uso de Redis para aliviar o banco de dados. O sistema reage automaticamente a picos de acesso sem intervenção humana.

#### O Upgrade Crítico:
* **Backend com Auto Scaling (ECS Fargate):** Implementação de políticas de escalonamento automático. Em vez de um número fixo de contêineres, o Fargate monitora o consumo de CPU/Memória. Durante o horário de pico (ex: fechamento de mês), ele "clona" novos contêineres automaticamente para dar conta do tráfego. De madrugada, ele desliga os contêineres ociosos para economizar custos.
* **Amazon ElastiCache (Redis):** Ele guarda em memória (cache) o resultado dos dashboards. Se 50 gerentes da mesma empresa abrirem o painel simultaneamente, o banco de dados só faz o cálculo para o primeiro; os outros 49 recebem os dados do Redis quase instantaneamente.
* **RDS Multi-AZ:** O banco sobe para instâncias robustas (ex: `db.t4g.large`) e passa a ser espelhado. Existe um banco principal e um "reserva" sincronizado em outro data center da AWS. Se houver falha física, o tráfego migra em segundos sem tirar o sistema do ar.
* **Segurança Front-end:** Migração para o Cloudflare Pro (USD 20) para mitigar ataques DDoS avançados e regras rígidas de WAF.
* **Custo Estimado AWS:** ~USD 750 a USD 950 (Aprox. R$ 3.900 a R$ 5.000/mês, dependendo do volume dinâmico do Auto Scaling e tráfego de saída - Data Transfer OUT).

#### 💰 Modelo de Faturamento (Contrato Exclusivo)
Na adoção em massa corporativa, o custo marginal por usuário é diluído. A tarifa unitária torna-se extremamente atrativa para a empresa contratante, gerando uma receita recorrente previsível e em alto volume.
* **Valor Único por Login:** **R$ 10,00 /mês**
* **Exemplo de Cenário (15.000 logins ativos):** Faturamento de **R$ 150.000,00 /mês**
* **Métrica de Saúde:** Mesmo no cenário de custo máximo da AWS (R$ 5.000,00), a infraestrutura consome apenas ~3,3% da receita bruta.