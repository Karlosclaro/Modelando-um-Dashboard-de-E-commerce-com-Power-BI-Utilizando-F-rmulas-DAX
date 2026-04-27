📊 Projeto de Modelagem de Dados – Star Schema (Financial Sample)
📌 Visão Geral do Projeto
Este repositório contém o desenvolvimento de um modelo dimensional no formato Star Schema, construído a partir da base Financial Sample, com foco em análise de vendas e performance comercial.
O projeto foi realizado no Power BI, utilizando uma tabela origem única como base para a criação de tabelas dimensão e fato, aplicando boas práticas de modelagem de dados e uso de DAX para cálculos e transformações.
O objetivo principal foi estruturar os dados de forma otimizada para análise, facilitar a criação de métricas e melhorar a performance dos relatórios.

🗂️ Estrutura das Tabelas
🔒 Tabela Origem

Financials_origem

Cópia da tabela original
Mantida em modo oculto, servindo apenas como backup e referência


<img width="1317" height="805" alt="image" src="https://github.com/user-attachments/assets/dd3e5324-9577-40f2-a522-5228368f0584" />


📐 Tabelas Dimensão
📦 D_Produtos
Contém informações consolidadas dos produtos.
Campos:

ID_produto
Produto
Média de Unidades Vendidas
Média do Valor de Vendas
Mediana do Valor de Vendas
Valor Máximo de Venda
Valor Mínimo de Venda


Criada a partir de agrupamentos e agregações, utilizando funções DAX como AVERAGE, MEDIAN, MAX e MIN.


🧾 D_Produtos_Detalhes
Tabela com informações operacionais dos produtos.
Campos:

ID_produto
Discount Band
Sale Price
Units Sold
Manufacturing Price


💸 D_Descontos
Tabela dedicada aos dados de desconto.
Campos:

ID_produto
Discount
Discount Band


🧩 D_Detalhes
Tabela criada para armazenar informações não contempladas nas demais dimensões, garantindo que dados relevantes para análise de vendas não fossem perdidos.

✅ Atende ao requisito:
“Verifique as informações que não foram contempladas nas demais tabelas dimensão que fornecem maiores detalhes sobre vendas.”


📅 D_Calendário
Tabela de datas criada exclusivamente com DAX.
Função utilizada:
DAXCalendar = CALENDAR (DATE(2013,1,1), DATE(2014,12,31))Mostrar mais linhas
Essa dimensão permite análises temporais como:

Ano
Mês
Trimestre
Dia da semana


⭐ Tabela Fato
📈 F_Vendas
Tabela central do modelo Star Schema.
Campos:

SK_ID
ID_Produto
Produto
Units Sold
Sales Price
Discount Band
Segment
Country
Sales
Profit
Date

Relaciona-se com todas as dimensões por meio de chaves substitutas (SK) e IDs de negócio.

🔄 Processo de Construção do Diagrama

Importação da base Financial Sample
Criação da tabela Financials_origem (backup)
Duplicação da tabela para gerar novas visões
Seleção e reorganização das colunas conforme o papel de cada tabela
Criação de métricas e colunas calculadas com DAX
Construção do modelo em estrela (Star Schema)
Validação dos relacionamentos
Organização visual do diagrama


🧮 Funcionalidades e Funções DAX Utilizadas

AVERAGE()
MEDIAN()
MAX()
MIN()
CALENDAR()
IF() para colunas condicionais
Agregações com SUM()
Criação de índice de produtos baseada em lógica condicional

📌 Exemplo de uso:

Classificação de produtos por faixa de desempenho
Cálculo de métricas estatísticas de vendas
Estruturação de dados para análises temporais


⭐ Exemplo de Coluna Condicional – Índice de Produtos
A partir de regras de negócio, foi criada uma coluna que classifica os produtos conforme seu desempenho em vendas, utilizando funções condicionais (IF).

🧭 Reorganização das Colunas

Todas as tabelas foram reorganizadas para:

Melhor leitura
Padronização de nomenclatura
Clareza semântica dos campos




🔍 Destaque: Checklist do Desafio ✅
✔ O que foi entregue neste repositório?
✅ Projeto salvo em formato .pbix
✅ Imagem do modelo Star Schema
✅ README descrevendo todo o processo de construção do diagrama
✅ Descrição detalhada das etapas, funcionalidades e funções DAX utilizadas

💼 Considerações Finais
Este projeto demonstra:

Domínio de modelagem dimensional
Aplicação prática de Star Schema
Uso eficiente do DAX
Organização e documentação profissional no GitHub.

📍 O repositório foi estruturado como um portfólio, visando apoiar tanto o aprendizado de outros estudantes quanto a avaliação técnica por recrutadores e equipes de dados.
