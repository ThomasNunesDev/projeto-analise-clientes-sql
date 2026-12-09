# Análise de Perfil dos Leads com SQL

Projeto de análise de dados para entender **quem são os leads** de uma empresa de venda de veículos e **quais veículos eles mais visitam**, usando SQL para extrair as informações e Excel para montar o dashboard.

## Dashboard

![Dashboard do perfil dos leads](dashboard.png)

## Perguntas de negócio

**Perfil do lead**
- Qual a distribuição por gênero?
- Qual a faixa etária predominante?
- Qual a faixa salarial dos leads?
- Qual o status profissional (CLT, autônomo, empresário etc.)?

**Interesse em veículos**
- Os leads buscam veículos novos ou seminovos?
- Qual a idade dos veículos mais visitados?
- Quais marcas e modelos recebem mais visitas?

## Principais insights

- **Perfil predominante:** 60% dos leads são mulheres e 40% são homens.
- **Faixa etária:** 41% dos leads têm entre 20 e 40 anos e 34% entre 40 e 60 anos.
- **Renda:** 71% dos leads estão na faixa de R$ 5.000 a R$ 10.000.
- **Ocupação:** 65% dos leads são CLT, seguidos por outros (9%), empresários (8%) e autônomos (7%).
- **Seminovos dominam:** 96% das visitas são a veículos seminovos (acima de 2 anos) e apenas 4% a veículos novos.
- **Veículos mais antigos:** cerca de 48% das visitas são a veículos com mais de 8 anos de uso.
- **Modelos mais visitados:** marcas populares como Fiat, Volkswagen e Chevrolet concentram boa parte das visitas, com modelos como Palio, Uno, Gol e Onix.

## Ferramentas e técnicas

- **SQL:** `SELECT`, `CASE WHEN`, `LEFT JOIN`, `GROUP BY`, subqueries, CTEs (`WITH`), funções de data e conversão de tipos
- **Excel:** tabelas de saída e dashboard com gráficos

## Regras de negócio

- Veículos **novos** têm até 2 anos de uso; **seminovos**, acima de 2 anos.
- A idade do veículo é calculada pela diferença entre o ano da visita e o ano do modelo.

## Estrutura do projeto

| Arquivo | Descrição |
|---|---|
| [`Projeto_Perfil_dos_leads.xlsx`](Projeto_Perfil_dos_leads.xlsx) | Arquivo completo com 3 abas: **Dashboard**, **Output** (tabelas prontas) e **Queries** |
| [`queries/analise_clientes.sql`](queries/analise_clientes.sql) | As 7 consultas SQL usadas na análise, comentadas |
| [`dashboard.png`](dashboard.png) | Imagem do dashboard |

## Como explorar

1. Veja o dashboard acima para ter a visão geral.
2. Abra o arquivo [`analise_clientes.sql`](queries/analise_clientes.sql) para conferir o código de cada gráfico.
3. Baixe o Excel para explorar o dashboard e as tabelas completas.

## Autor

**Thomas Nunes**
[LinkedIn](https://www.linkedin.com/in/thomas-nunes-5675101b2/)
