📌 Aprendizagem por Projetos Integrados

Semestre: 2025-2
Parceiro: SIATT
Período / Curso: 5º BD (Banco de Dados) Noturno
👨‍🏫 Professores

    Professor M2: Eduardo sakaue 
    Professor P2: Juliana Pasquini

🎯 Tema do Semestre

    1) Aplicação Web com Dashboard ou 2) Projeto e Implementação de Data Warehouse (Será mantido um dos temas conforme o preenchimento do desafio e requisitos apresentados para os alunos.)

🏆 Título do Desafio: Synthesi

Ambiente Analítico para Centralização e Governança de Dados de Projetos
📖 Descrição do Desafio

O projeto nasce da necessidade de resolver a fragmentação de informações em grandes programas de engenharia/gestão. O desafio consiste em:

    Unificar Dados Dispersos: Consolidar informações que hoje estão isoladas em diferentes planilhas e sistemas (Compras, RH/Horas e Suprimentos).

    Transformação Analítica: Converter dados brutos de CSVs em uma estrutura de Data Warehouse (Fatos e Dimensões) que permita cálculos complexos de performance.

    Visibilidade Gerencial: Substituir a busca manual por informações por um ambiente centralizado onde o status de custos e materiais esteja a apenas um clique.

✅ Objetivo do Projeto

Construir uma plataforma de inteligência de dados focada em controle de projetos:

    Integração e Normalização: Criar um motor de processamento que receba arquivos dispersos e os organize em uma base de dados relacional íntegra.

    Controle Financeiro de Precisão: Automatizar a soma de gastos com materiais e esforços de mão de obra para gerar o custo real por projeto (US-1).

    Monitoramento de Pipeline de Suprimentos: Rastrear o ciclo de vida dos materiais, desde a solicitação até o recebimento, destacando itens que impactam o cronograma (US-2).

    Navegação Hierárquica: Implementar um painel que permita ao gestor transitar entre a visão macro (Programas) e a visão micro (Projetos e Tarefas) de forma instantânea (US-7).

    Dashboard de Acompanhamento: Criar interfaces visuais que demonstrem a saúde do estoque, a eficiência dos fornecedores e o andamento das tarefas (US-3, US-4 e US-5).

🔹 Requisitos Funcionais
ID | Funcionalidade | Descrição | Prioridade
-- | -- | -- | --
RF-1 | Importação e normalização de Dados | Permitir que dados possam ser importados a partir de arquivos csv e sejam convertidos para dimensões e fatos do banco. | Alta
RF-2 | Processamento de Horas Totais | Deve calcular horas totais trabalhadas de um projeto. | Alta
RF-3 | Painel de projetos centralizados | Lista todos os projetos e programas cadastrados em uma unica tela | Alta
RF-4 | Filtragem por Programa | O sistema deve permitir que os dados de cada tela possam ser filtrados por programas além de apenas um projeto. | Média
RF-5 | Busca de projetos | O sistema Possui um campo de pesquisa para localizar e pesquisar projetos | Alta
RF-6 | Custo total por projeto | O sistema deve calcular o valor de todos os materiais empenhados em um projeto e demonstra-lo junto com horas totais trabalhadas | Alta
RF-7 | Visualização de Pipeline de compra | A aplicação deve exibir informações sobre o fluxo de materiais pedidos e recebidos | Alta
RF-8 | Alerta de entregas atrasadas | O sistema deve conter informações de materiais que ultrapassaram a previsão de entrega e não foram recebidas | Alta
RF-9 | Gestão de estoque de projeto | A aplicação precisa exibir informações da quantidade de materiais no estoque | Media
RF-10 | Monitorar prioridades | O sistema deve possuir um filtro de pedidos de prioridade "Urgente" ou "Alta" não entregues. | Baixa
RF-11 | Lista de status de tarefas | A aplicação deve possuir uma exibição das tarefas de cada projeto | Baixa
RF-12 | Indicadores de produtividade | O sistema deve monitorar os engenheiros e disponibilizar uma porcentagem de produtividade comparando horas estimadas com horas trabalhadas para finalizar uma tarefa | Baixa
RF-13 | Dados de fornecedores | A aplicação deve fornecer dados dos fornecedores, como tempo de entrega, histórico de atraso frequente e preço | Media
RF-14 | Importação de dados feita pelo gestor | O sistema deve permitir o gestor importar arquivos .csv para novos projetos | Media

