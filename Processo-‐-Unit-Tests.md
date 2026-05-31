<!-- Em nome da prática / função se especifica se é Processo ou DevOps -->
# Template de Documentação – Testes unitários | SQLutions

## Introdução
Este documento detalha o papel e as responsabilidades operacionais de Testes unitários dentro da equipe SQLutions.

---

<!-- Abaixo descreve qual é a dimensão do processo [ processo ou devops] -->
## 1. Dimensão: **[Processo]** 

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
  A rotina de testes de integração é iniciada imediatamente após a estabilização lógica e homologação individual das unidades de código (através de testes unitários bem-sucedidos). O fluxo processual desenvolve-se mediante as seguintes etapas:
 1. **Análise de Dependências e Contratos**: O responsável de QA ou de Engenharia de Software analisa a demanda e mapeia os pontos de acoplamento do sistema, tais como a comunicação entre os endpoints do Back-end e os esquemas da base de dados, ou o consumo de dados lógicos do Axios por parte das telas e gráficos do Front-end.
 2. **Modelagem de Cenários Integrados**: São desenhados roteiros que testam a transferência de dados e os efeitos colaterais entre múltiplos subsistemas, garantindo que alterações numa camada não corrompam os contratos de interface das demais.
 3. **Escrita da Automação**: Codificam-se os testes simulando interações de subsistemas completos, recorrendo a infraestruturas e ambientes temporários para testar o comportamento do sistema de forma fidedigna ao ambiente de produção.
 4. **Fusão e Conclusão**: O código é validado localmente e integrado ao pipeline global, servindo de barreira de qualidade antes de qualquer avanço para homologação final.

---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**
1. **Pytest**: Framework de testes para o ecossistema Python / Django.
2. **Vitest**: Framework de testes nativo para projetos Vite / React.
3. **Docker / Docker Compose**: Ferramenta de conteinerização de ambientes.
4. **GitHub Actions**: Plataforma de integração e entrega contínuas (CI/CD).
5. **SonarQube**: Ferramenta de análise estática e monitoramento da qualidade do código.

* **Propósito de Uso:**
1. **Pytest** valida as regras de negócio integradas das views, models e rotas do Django, garantindo que a persistência e as respostas HTTP estejam corretas.
2. **Vitest** é usado para montar componentes de interface e simular chamadas de API feitas pelos serviços do Axios, garantindo a integridade do fluxo de dados visual.
3. **Docker** isola e uniformiza as dependências do ambiente de testes, replicando o banco de dados MySQL localmente em um contêiner idêntico ao de produção.
4. **GitHub Actions** automatiza a execução da suíte completa de testes a cada Pull Request.
5. **SonarQube** avalia a cobertura de código dos testes, duplicidade e possíveis vulnerabilidades de segurança (Security Hotspots).

* **Por que foram escolhidas:**
1. O **Pytest** e o **Vitest** foram selecionados por sua alta velocidade de execução, suporte a testes assíncronos e fácil integração com os ecossistemas do Django e Vite.
2. O **Docker** elimina o problema clássico de "funciona na minha máquina", garantindo previsibilidade.
3. O ecossistema **GitHub Actions** + **SonarQube** centraliza a governança de engenharia, criando portões automáticos de validação que diminuem o retrabalho de revisão e bloqueiam falhas estruturais antes que cheguem à homologação.

* **Critérios de Aceite:**
  * A configuração do Pytest (pytest.ini) e do Vitest (vitest.setup.ts) deve estar homologada e adotada de forma idêntica por toda a equipe de desenvolvimento.
  * Os contêineres definidos no docker-compose.yaml devem subir de forma estável, permitindo a execução isolada da suíte de testes locais sem conflito de portas ou dados residuais.
  * As credenciais e secrets dos pipelines do GitHub Actions devem estar claras e configuradas de forma segura para os membros autorizados.

---

### 1.3 Entrega e Implementação
* **Descrição do Fechamento:**
  As atividades desta função são validadas localmente através da execução bem-sucedida das ferramentas de automação (pytest e vitest run). Uma vez enviadas para o repositório remoto, o pipeline de CI do GitHub Actions assume a verificação final. O time adquire certeza de que o trabalho atendeu aos padrões quando o fluxo de automação gera relatórios de cobertura sem falhas estruturais e o SonarQube emite o selo de aprovação (Quality Gate Passed) diretamente no Pull Request.

* **Critérios de Aceite da Entrega:**
  * Todos os cenários planejados de integração e contratos de API (compras, fornecedores, etc.) foram integralmente testados e apresentaram status verde.
  * O índice de cobertura de testes mínimos estabelecido no sonar-project.properties foi atingido ou superado.
  * A entrega foi documentada na estrutura Git correspondente, permitindo o rastreamento pontual do commit causador de qualquer comportamento anômalo.

---

### 1.4 Procedimentos de Teste e Validação
* **Descrição da Checagem:**
Os procedimentos baseiam-se em uma estratégia de tripla validação:

1. **Execução Pré-Commit**: O desenvolvedor roda a suíte local de testes automatizados integrada aos contêineres Docker de apoio para atestar a estabilidade lógica imediata do código.
2. **Análise Estática Automática**: O pipeline do GitHub Actions valida se a formatação (via linter configurado em .flake8) e a qualidade do código atendem às diretrizes de arquitetura, gerando relatórios de cobertura para o SonarQube.
3. **Code Review**: Outro membro da equipe realiza a revisão humana do código e da modelagem do teste de integração, prevenindo falhas de lógica de negócio e efeitos colaterais ocultos antes de autorizar o merge final no branch principal.