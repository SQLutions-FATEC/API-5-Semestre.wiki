# Template de Documentação – Deploy | SQLutions

## Introdução
Este documento detalha o papel e as responsabilidades operacionais da rotina de **Deploy** dentro da equipe SQLutions, garantindo a entrega contínua e segura de novas versões da aplicação para os usuários finais.

---

## 1. Dimensão: **DevOps** 

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
  A rotina de Deploy na SQLutions segue uma abordagem de Integração e Entrega Contínuas (CI/CD). O fluxo ocorre da seguinte maneira:
  1. **Análise e Chegada:** Uma nova funcionalidade ou correção é finalizada pelo desenvolvedor e enviada (Push) para uma *branch* secundária no repositório. Um *Pull Request* (PR) é aberto.
  2. **Validação de Pré-Deploy (Code Review e Sonar):** O código passa obrigatoriamente por uma etapa de análise estática e verificação de qualidade utilizando o **Sonar** nas PRs das *branches* secundárias. Além disso, a equipe realiza o *Code Review* manual. No Front-end, links temporários (*Previews*) são gerados automaticamente para validação visual e funcional antes de ir para o ar.
  3. **Execução do Deploy:** Após a aprovação, o código é mesclado (*Merge*) na *branch* principal (`main`). 
     * Para o Front-end, isso engatilha o *build* automático na nuvem, atualizando a interface gráfica instantaneamente.
     * Para o Back-end, a nova imagem da API é atualizada no servidor em nuvem (AWS) e os contêineres são reiniciados.
  4. **Conclusão:** O sistema após a realização de testes de integridade ja deixa no ar a nova versão do sistema.

---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**
  * **Git e GitHub:** Controle de versionamento e gatilhos de automação (Webhooks).
  * **Cloudflare Pages:** Plataforma de CI/CD e hospedagem nativa para o Front-end.
  * **Docker:** Motor de conteinerização para o Back-end.
  * **AWS (EC2):** Servidores de hospedagem elástica para a API.
  * **AWS RDS (MySQL):** Serviço gerenciado de banco de dados relacional na nuvem.
  * **Sonar:** Plataforma de inspeção contínua de qualidade de código e segurança.

* **Propósito de Uso:**
  * O **GitHub** centraliza o código e atua como o ponto de partida de qualquer deploy, além de armazenar variáveis sensíveis.
  * O **Cloudflare Pages** assume a responsabilidade de compilar o código do Front-end (ex: Vue.js/React) e distribuí-lo globalmente, sem onerar os servidores da aplicação.
  * O **Docker** garante que a API rode em um ambiente padronizado (Linux), empacotando o código e suas dependências.
  * A **AWS EC2** fornece a infraestrutura de processamento pesado para rodar esses contêineres.
  * O **AWS RDS (MySQL)** garante a persistência, integridade e segurança dos dados da aplicação, oferecendo escalabilidade sob demanda e gestão simplificada.
  * O **Sonar** atua como o inspetor de qualidade, identificando bugs, vulnerabilidades e *code smells* antes que o código chegue a produção.

* **Por que foram escolhidas:**
  Estas tecnologias foram adotadas para separar totalmente as responsabilidades. O Front-end no Cloudflare escala infinitamente a custo zero, enquanto a AWS gerencia o processamento seguro do Back-end (EC2) e o armazenamento robusto de dados (RDS MySQL). O Docker elimina o problema de "na minha máquina funciona", e o Sonar atua como uma barreira de segurança, tornando os deploys previsíveis e à prova de falhas de ambiente ou código mal escrito.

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
  * **Code Review Manual:** Exigência de aprovação por pares de código (PR Review) antes de qualquer código ser integrado à *branch* principal.