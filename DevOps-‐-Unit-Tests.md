# Unit Tests | SQLutions

## Introdução
Este documento estabelece os parâmetros e requisitos técnicos de **Testes Unitários** dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente
* **Objetivo:**
- Os Testes Unitários atuam como a primeira linha de defesa e o principal Quality Gate (Portão de Qualidade) automatizado dentro da esteira de Integração Contínua (CI) da SQLutions. Eles têm o papel de validar isoladamente as menores unidades de código manipuláveis do sistema — como funções utilitárias de formatação, métodos de serviços de API e componentes visuais individuais — garantindo o determinismo lógico. Ao rodarem automaticamente a cada alteração, os testes unitários fornecem feedback instantâneo aos desenvolvedores, impedindo que defeitos lógicos ou regressões de bugs antigos alcancem os ambientes de homologação e produção (como a instância EC2 na nuvem), reduzindo drasticamente o custo de manutenção do software.

---

### 1.2 Parâmetros e Condições de Funcionamento
* **Requisitos Técnicos:**
- Ecossistema Frontend: A infraestrutura de testes é baseada no ecossistema Vitest, operando em conjunto com a React Testing Library (RTL) e `@testing-library/user-event` para simular interações realistas do usuário no ambiente React/TypeScript. A análise e extração de métricas de cobertura de código são executadas pelo motor nativo do `@vitest/coverage-v8`.

- Ecossistema Backend: O ambiente utiliza o test runner nativo do framework Django (`manage.py test`) integrado ao interpretador Python 3.12. O rastreamento de cobertura lógica é gerenciado através do pacote de mercado `coverage`, responsável por consolidar as ramificações e linhas executadas.

- Análise Estática e Métricas: Centralização de relatórios de qualidade através do SonarCloud (SonarQube Cloud), alimentado via artefatos gerados nos formatos XML de cobertura (`coverage.xml`). O SonarCloud audita a presença de Code Smells, vulnerabilidades de segurança e duplicações de código.

- Ambiente de Execução (CI): Orquestração automatizada via GitHub Actions utilizando executores baseados em `ubuntu-latest`. Para isolamento completo de testes que dependem de persistência no backend, o pipeline levanta serviços efêmeros em contêineres Docker (banco de dados MySQL 8.4 temporário), garantindo testes rápidos, limpos e independentes de fatores externos à aplicação.

* **Políticas de Automação e Segurança:**
- Bloqueio de Merge (Branch Protection): Aplicação estrita de Regras de Proteção de Branches nas ramificações estáveis do repositório (`main` e ramificações de desenvolvimento ativo como `develop-3`). Fica estipulado o bloqueio obrigatório para mesclagem de Pull Requests (Require status checks to pass before merging) caso qualquer um dos testes lógicos do pipeline falhe.

- Métrica Mínima de Cobertura (Quality Gate): É exigido um patamar mínimo de 80% de cobertura de código (Coverage) em arquivos de lógica de negócios, utilitários e serviços de requisição, auditado automaticamente pela ferramenta de análise estática antes de autorizar o fluxo para a esteira de deploy.

- Tempo Limite de Execução (Timeout): Devido ao isolamento rigoroso imposto pelo uso de mocks, dublês de teste (stubs) e a ausência de chamadas reais para redes externas, a bateria completa de testes unitários deve manter uma execução ágil (tempo de execução inferior a 5 minutos), otimizando o consumo de recursos de computação do GitHub Actions e acelerando o ciclo de entrega de software.