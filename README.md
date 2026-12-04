# 📊 TechStore Informática — Painel Comercial (Power BI)

Dashboard interativo desenvolvido no **Power BI** para acompanhamento de performance comercial, rentabilidade e distribuição de receitas por canal, produto, vendedor e praça.

![Dashboard Comercial TechStore](dashboard_comercial.png)

---

### 🗄️ Arquitetura e Modelagem de Dados (Star Schema)

O modelo relacional foi estruturado seguindo as boas práticas de Business Intelligence em **Esquema Estrela (Star Schema)**, separando a tabela fato das dimensões e isolando os cálculos numa tabela exclusiva de medidas:

* **Tabela Fato (`fVendas`):** Registos transacionais de vendas, quantidades, preços unitários, descontos e custos, com chaves estrangeiras ocultas para otimização do modelo.
* **Tabelas Dimensão:** `dProdutos`, `dClientes`, `dVendedores` e `dCalendario` conectadas via relacionamentos `1:*` unidirecionais.
* **Tabela de Medidas (`Medidas DAX`):** Centralização dos indicadores `Faturamento`, `Custo total`, `Margem lucro` e `Meta`.

![Modelo de Dados Star Schema](modelo_dados.png)

---

### 🎯 KPIs e Indicadores Monitorados
* **Faturamento Total:** R$ 56,9 Mil
* **Custo Total:** R$ 42,8 Mil
* **Preço Médio Unitário:** R$ 1,5 Mil
* **Margem de Lucro:** 24,89% (acompanhamento em relação à meta de 20,00%)

---

### 🔍 Principais Insights
* **Liderança por Canal:** **Vendas B2B Diretas** representam a maior fatia do faturamento (R$ 19,5 Mil / 34,3%), seguidas pela **Loja Física Matriz** (R$ 15,2 Mil / 26,65%).
* **Mix de Produtos:** **Notebook Dell Inspiron i7** e **Placa de Vídeo RTX 4070 Super** lideram a geração de receita da loja.
* **Concentração Regional:** **Joinville - SC** destaca-se como a principal praça de faturamento, seguida por **São Paulo - SP** e **Londrina - PR**.
* **Sazonalidade Diária:** Picos de vendas concentrados na terceira semana do mês, com filtro dinâmico por dia para análise granular.

---

### 🛠️ Ferramentas e Técnicas Aplicadas
* **Power BI Desktop:** Modelagem Star Schema, criação de medidas em **DAX** e design de layout.
* **Excel / Power Query:** Tratamento, limpeza e estruturação da base relacional (`tabela_relacional_vendas.xlsx`).

---

### 🚀 Como Visualizar o Projeto
1. Baixe o ficheiro [`analiseLojaInfo.pbix`](analiseLojaInfo.pbix) neste repositório.
2. Abra-o utilizando o **Microsoft Power BI Desktop** (gratuito) para interagir com os filtros dinâmicos por dia, canal, produto e vendedor.
