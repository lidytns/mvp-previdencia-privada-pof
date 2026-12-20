# Previdência privada no orçamento das famílias do Sudeste

MVP de Análise de Dados e Boas Práticas com os microdados da Pesquisa de Orçamentos Familiares (POF) 2024–2025 do IBGE. A análise abrange 20.405 unidades de consumo de Espírito Santo, Minas Gerais, Rio de Janeiro e São Paulo.

## Perguntas do estudo

- **H1.** Como varia, por quintil de renda mensal, a proporção de unidades de consumo que registraram despesa com previdência privada?
- **H2.** Entre as unidades com despesa registrada e renda mensal positiva, qual é o percentual mediano da renda destinado a essa despesa em cada quintil?

## Como executar

1. Abra o Google Colab e selecione **Arquivo → Abrir notebook → GitHub**.
2. Informe `https://github.com/lidytns/mvp-previdencia-privada-pof` e abra o arquivo `.ipynb`.
3. Em um ambiente novo, selecione **Ambiente de execução → Executar tudo**.

O notebook usa Python, pandas, NumPy e Matplotlib. Na seção 3, o código baixa automaticamente o pacote `Dados_20261127.zip` do IBGE.

## Dados e método

Os dados de renda vêm de `MORADOR.txt`. As despesas com previdência privada ou complementar foram selecionadas pelo código `43300601` em `DESPESA_INDIVIDUAL.txt`. Os lançamentos foram anualizados, somados por unidade de consumo e divididos por 12 para obter a despesa mensal equivalente.

[Microdados e documentação do IBGE](https://ftp.ibge.gov.br/Orcamentos_Familiares/Pesquisa_de_Orcamentos_Familiares_2024_2025/Microdados/)

## Resultados

| Indicador | Q1 — menor renda | Q5 — maior renda |
|---|---:|---:|
| H1 — Unidades com registro de despesa | 1,49% | 21,98% |
| H2 — Parcela mediana da renda destinada à despesa | 4,331% | 1,666% |

O registro de despesa ficou mais frequente a cada quintil. Na análise principal da H2, baseada em 1.583 unidades, a parcela mediana da renda destinada à despesa caiu a cada quintil. Essa queda se manteve ao retirar os três casos acima de 100% da renda. No teste que excluiu unidades com despesas imputadas, a mediana continuou maior no Q1 do que no Q5, mas subiu do Q3 para o Q4.

## Limites e declaração de uso de IA

Os resultados descrevem a amostra do Sudeste e foram calculados sem pesos amostrais. A ausência de registro de despesa é insuficiente para determinar se a unidade possuía um plano de previdência privada.

O ChatGPT foi usado como apoio à programação, à conferência de cálculos, à elaboração de gráficos e à revisão da documentação. Durante a preparação do trabalho, consultei o chatgpt para obter sugestões preliminares de redação. A conclusão entregue foi elaborada por mim a partir da minha interpretação dos resultados.
