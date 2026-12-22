# Megaline: qual plano de telefonia gera mais receita?

Análise estatística dos planos pré-pagos **Surf** e **Ultimate** da operadora Megaline, com dados de 500 clientes em 2018. Projeto desenvolvido no bootcamp de Análise de Dados da TripleTen.

## Contexto e objetivo
O departamento comercial quer ajustar o orçamento de publicidade e precisa saber qual plano gera mais receita. A análise também investiga como o consumo varia entre os planos e entre regiões.

## Os planos

| | Surf | Ultimate |
|---|---|---|
| Mensalidade | US$ 20 | US$ 70 |
| Minutos incluídos | 500 | 3.000 |
| Mensagens incluídas | 50 | 1.000 |
| Internet incluída | 15 GB | 30 GB |
| Minuto excedente | US$ 0,03 | US$ 0,01 |
| Mensagem excedente | US$ 0,03 | US$ 0,01 |
| GB excedente | US$ 10 | US$ 7 |

## Dados

| Arquivo | Conteúdo |
|---|---|
| `megaline_users.csv` | Clientes, cidade, plano e datas de adesão e cancelamento |
| `megaline_calls.csv` | Data e duração das chamadas |
| `megaline_messages.csv` | Data das mensagens |
| `megaline_internet.csv` | Data e volume de cada sessão |
| `megaline_plans.csv` | Condições dos planos |

## Metodologia
1. **Preparação:** correção de tipos de dados, verificação de duplicatas e criação de novas colunas.
2. **Regras de cobrança:** cada chamada arredondada para o minuto seguinte e o total mensal de internet para o GB seguinte.
3. **Agregação:** consumo de minutos, mensagens e dados por cliente e mês.
4. **Receita:** mensalidade somada às cobranças excedentes.
5. **Análise exploratória:** médias, variâncias, histogramas e diagramas de caixa.
6. **Testes de hipóteses:** teste t para comparar a receita entre planos e entre regiões (α = 0,05).

## Resultados

### Consumo médio por cliente ao mês

| | Surf | Ultimate |
|---|---|---|
| Minutos | 427 | 428 |
| Mensagens | 31 | 37 |
| Internet (GB, antes do arredondamento) | 16,1 | 16,7 |

O consumo é parecido, mas as franquias são bem diferentes. No Surf, o limite de internet foi ultrapassado em **58%** dos registros mensais; no Ultimate, em **6%**.

### Receita

| | Surf | Ultimate |
|---|---|---|
| Clientes na amostra | 339 | 161 |
| Receita média mensal por cliente | US$ 60,55 | US$ 72,30 |
| Mediana | US$ 40,18 | US$ 70,00 |
| Desvio padrão | US$ 55,34 | US$ 11,36 |
| Receita total na amostra | US$ 95.611 | US$ 52.346 |

### Testes de hipóteses

| Comparação | Valor p | Conclusão |
|---|---|---|
| Surf x Ultimate | < 0,001 | As receitas médias são diferentes |
| NY–NJ x demais regiões | 0,0497 | Diferença no limite da significância |

A receita média em NY–NJ foi de US$ 59,95, contra US$ 65,09 nas demais regiões.

## Conclusão
- O **Ultimate** rende mais por cliente a cada mês e tem receita previsível.
- O **Surf** rende mais no total da amostra, por ter mais clientes e cobranças excedentes, mas sua receita varia muito.
- A escolha do foco publicitário depende da meta: previsibilidade por cliente (Ultimate) ou volume de receita (Surf).

## Limitações
A análise usa uma amostra de um único ano. Os testes consideram cada registro de cliente por mês como uma observação, embora um mesmo cliente apareça em vários meses.

## Tecnologias
Python · Pandas · NumPy · SciPy · Matplotlib · Jupyter Notebook

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Autor
**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)
