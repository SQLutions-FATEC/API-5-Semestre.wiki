# Deploy | SQLutions

## Introdução
Este documento estabelece os parâmetros e requisitos técnicos de **Deploy** dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente
* **Objetivo:**
  - O processo de Deploy na SQLutions tem como objetivo central garantir a entrega ágil, automatizada e segura das novas funcionalidades e correções de bugs, minimizando o tempo de inatividade (downtime). No contexto de DevOps da equipe, o deploy atua como a ponte entre o desenvolvimento e a produção, assegurando que o código aprovado no repositório seja refletido imediatamente nos ambientes em nuvem. A arquitetura foi desenhada para separar as responsabilidades, garantindo que o Front-end e o Back-end escalem de forma independente e operem com máxima estabilidade e performance.

---

### 1.2 Parâmetros e Condições de Funcionamento
* **Requisitos Técnicos:**
  - **Infraestrutura em Nuvem (Cloud-Native):** Toda a operação está alocada na nuvem, dividindo responsabilidades entre provedores específicos (como AWS para Back-end/Banco de Dados e Cloudflare para Front-end).
  - **Servidores e Sistema Operacional:** O Back-end é hospedado em instâncias computacionais elásticas (EC2) rodando estritamente distribuições **Linux**, garantindo estabilidade e alta compatibilidade.
  - **Banco de Dados:** Utilização de instâncias de banco de dados relacionais gerenciadas na nuvem (AWS RDS) executando **MySQL**, configuradas para suportar escalabilidade vertical (RAM/CPU) conforme o crescimento do tráfego.
  - **Conteinerização:** O ambiente de Back-end opera de forma isolada via **Docker**, padronizando a infraestrutura entre as máquinas de desenvolvimento e o servidor de produção, além de facilitar a orquestração e monitoramento de recursos.
  - **Ferramentas de CI/CD:** Integração direta do repositório Git (GitHub) com as plataformas de nuvem (como Cloudflare Pages) para garantir *builds* e deploys automatizados do Front-end.
  - **Variáveis de Ambiente:** Credenciais e chaves sensíveis (senhas do banco, tokens de API) são injetadas no ambiente via arquivos `.env` no servidor Linux e através do gerenciador de segredos do provedor de nuvem, mantendo o código-fonte limpo e seguro.

* **Políticas de Automação e Segurança:**
  - **Automação de Deploy (CI/CD):** O fluxo do Front-end é engatilhado automaticamente: novos *commits* ou *Pull Requests* aprovados na *branch* principal de produção (ex: `main`) iniciam o deploy sem intervenção manual. O sistema também permite a criação de ambientes de *preview* isolados para homologação antes do *merge* final.
  - **Restrições de Acesso ao Servidor:** O acesso ao terminal Linux de produção é bloqueado para credenciais de usuário/senha tradicionais, sendo permitido exclusivamente através de **chaves criptográficas (SSH Keys)** configuradas apenas para administradores autorizados.
  - **Isolamento de Banco de Dados:** A instância MySQL opera estritamente dentro de uma rede privada virtual (VPC). Ela não expõe um IP público para a internet, aceitando conexões somente a partir do servidor Back-end autorizado, prevenindo acessos externos indevidos.
  - **Proteção de Borda e HTTPS:** O tráfego direcionado à aplicação passa obrigatoriamente por um proxy/firewall (WAF) que criptografa a conexão garantindo o certificado SSL/HTTPS automático e atua como mitigador contra picos anômalos e ataques de negação de serviço (DDoS).
