# Análise da Relação entre Anos de Experiência e Salário

Este projeto tem como objetivo analisar a relação entre anos de experiência profissional e salário, utilizando modelos de regressão com diferentes níveis de complexidade. A partir de uma abordagem exploratória e quantitativa, busca-se avaliar se a relação pode ser adequadamente representada por um modelo linear ou se modelos não lineares apresentam melhor desempenho preditivo e interpretativo.

---

## Objetivos

- Investigar a relação entre experiência profissional e salário
- Avaliar a adequação de um modelo de regressão linear simples
- Identificar possíveis padrões de não linearidade por meio da análise dos resíduos
- Estimar um modelo com termo quadrático para capturar retornos não lineares
- Comparar modelos quanto ao desempenho preditivo dentro e fora da amostra
- Gerar previsões salariais para diferentes níveis de experiência

---

## Conjunto de Dados

O conjunto de dados contém observações de salários anuais associados a diferentes níveis de experiência profissional, medidos em anos. As variáveis utilizadas são:

- `years_experience`: anos de experiência profissional  
- `salary`: salário anual (USD)

O dataset não apresenta valores ausentes e possui estrutura adequada para análise econométrica básica.

---

## Metodologia

O trabalho foi desenvolvido em etapas sequenciais:

1. **Análise exploratória dos dados**  
   - Inspeção da estrutura e estatísticas descritivas  
   - Visualização da relação entre experiência e salário  

2. **Modelo de regressão linear**  
   - Estimação do modelo linear simples  
   - Interpretação dos coeficientes  
   - Avaliação do ajuste via R²  

3. **Análise dos resíduos**  
   - Verificação de padrões sistemáticos  
   - Avaliação de heterocedasticidade e não linearidade  

4. **Extensão do modelo: termo quadrático**  
   - Inclusão de um termo quadrático para anos de experiência  
   - Interpretação econômica dos coeficientes  
   - Comparação visual entre modelos linear e quadrático  

5. **Comparação quantitativa dos modelos**  
   - Avaliação por métricas de erro (MAE e RMSE)  
   - Comparação no conjunto de treino  

6. **Avaliação fora da amostra**  
   - Divisão em conjuntos de treino e teste  
   - Estimação de modelo Ridge para avaliar regularização  
   - Comparação de desempenho preditivo no conjunto de teste  

7. **Predição de salários**  
   - Geração de previsões para níveis específicos de experiência  
   - Análise do comportamento preditivo do modelo selecionado  

---

## Principais Resultados

- O modelo linear apresenta bom ajuste global, mas exibe padrões nos resíduos que indicam violação da suposição de linearidade estrita.
- O modelo quadrático captura melhor a relação entre experiência e salário, especialmente em níveis mais elevados de experiência.
- As métricas de erro (MAE e RMSE) indicam melhora moderada do desempenho com a inclusão do termo quadrático.
- No conjunto de teste, o modelo quadrático apresentou menor erro médio absoluto em comparação ao modelo linear.
- A aplicação de regularização via Ridge não resultou em melhora adicional significativa, sugerindo ausência de overfitting relevante no modelo quadrático.
- As previsões indicam crescimento salarial não linear, com retornos decrescentes da experiência profissional.

---

## Conclusão

Os resultados mostram que a relação entre anos de experiência e salário não é estritamente linear. A inclusão de um termo quadrático melhora a capacidade explicativa e preditiva do modelo, sem comprometer sua generalização. A análise dos resíduos e a avaliação fora da amostra foram fundamentais para a escolha do modelo final, reforçando a importância de validações além do ajuste dentro da amostra.

Ressalta-se que os resultados são baseados em dados observacionais e não permitem inferência causal.

---

## Tecnologias Utilizadas

- Python
- pandas
- numpy
- matplotlib
- scikit-learn

---

## Estrutura do Projeto

SALARY-ANALYSIS/
├── analysis/
│   └── analysis.ipynb
├── data/
│   └── Salary.csv
└── README.md

---

## Observações Finais

Este projeto tem caráter educacional e exploratório, com foco na aplicação prática de técnicas de regressão e avaliação de modelos. Ele pode ser facilmente estendido para incluir validação cruzada, modelos não paramétricos ou variáveis adicionais.
