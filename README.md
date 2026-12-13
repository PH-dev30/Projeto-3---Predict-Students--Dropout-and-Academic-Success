# Predict Students' Dropout and Academic Success

Projeto acadêmico de aprendizagem de máquina que investiga como a disponibilidade progressiva de informações acadêmicas influencia a previsão da evasão e do sucesso acadêmico de estudantes.

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PH-dev30/Projeto-3---Predict-Students--Dropout-and-Academic-Success/blob/main/Predict_Students'_Dropout_and_Academic_Successipynb.ipynb)

## Pergunta de pesquisa

**Como a disponibilidade progressiva de informações acadêmicas influencia o desempenho de algoritmos de aprendizagem de máquina na predição da evasão e do sucesso acadêmico de estudantes?**

Para investigar essa questão, foram definidos três cenários experimentais:

- **Cenário A — Dados de matrícula:** utiliza 22 variáveis disponíveis no momento da matrícula.
- **Cenário B — Matrícula + primeiro semestre:** acrescenta as informações acadêmicas do primeiro semestre, totalizando 28 variáveis.
- **Cenário C — Matrícula + dois primeiros semestres:** utiliza os dados da matrícula e dos dois primeiros semestres, totalizando 34 variáveis.

## Dataset

Foi utilizado o conjunto de dados **Predict Students' Dropout and Academic Success**, publicado por Realinho et al. (2021).

O dataset contém **4.424 registros e 35 colunas**, sendo 34 variáveis preditoras e uma variável-alvo (`Target`), responsável por classificar a situação acadêmica dos estudantes em três categorias:

| Classe | Registros | Percentual |
|---|---:|---:|
| Graduate | 2.209 | 49,93% |
| Dropout | 1.421 | 32,12% |
| Enrolled | 794 | 17,95% |

Na análise inicial, não foram identificados valores ausentes ou registros duplicados.

**Fonte:** Realinho et al. (2021). DOI: [10.24432/C5MC89](https://doi.org/10.24432/C5MC89).

O dataset é disponibilizado sob a licença [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Algoritmos e metodologia

Foram comparados três algoritmos de classificação:

- Regressão Logística (*Logistic Regression*);
- Árvore de Decisão (*Decision Tree*);
- Random Forest.

A avaliação foi realizada utilizando uma divisão estratificada de 80% dos dados para treinamento e 20% para teste, com `random_state=42`.

Foram utilizadas as seguintes métricas:

- **Macro-F1:** avalia o equilíbrio do desempenho entre as três classes.
- **Recall de Dropout:** mede a capacidade de identificar estudantes classificados como evadidos.

Também foi realizada validação cruzada estratificada de cinco folds para o Random Forest, nos três cenários, utilizando Macro-F1.

A importância das variáveis foi analisada com o Random Forest no cenário C.

## Importância das variáveis

Foi realizada uma análise das dez variáveis mais importantes para o Random Forest no cenário C, considerando informações de matrícula e dos dois primeiros semestres.

## Resultados

### Comparação de Macro-F1

Resultados obtidos no conjunto de teste:

| Modelo | Cenário A | Cenário B | Cenário C |
|---|---:|---:|---:|
| Random Forest | **0,492** | **0,661** | **0,699** |
| Regressão Logística | 0,458 | 0,607 | 0,673 |
| Árvore de Decisão | 0,482 | 0,602 | 0,617 |

![Comparação de Macro-F1 entre cenários e modelos](graficos/Macro%20f1%20-%20cenario%20e%20modelos.png)

O Random Forest apresentou o melhor resultado de Macro-F1 nos três cenários. Também foi observada uma melhora progressiva de desempenho conforme foram adicionadas informações dos semestres acadêmicos.

### Recall da classe Dropout

| Modelo | Cenário A | Cenário B | Cenário C |
|---|---:|---:|---:|
| Random Forest | **0,599** | 0,729 | **0,768** |
| Regressão Logística | 0,574 | **0,771** | 0,750 |
| Árvore de Decisão | 0,542 | 0,662 | 0,676 |

A Regressão Logística apresentou o maior recall da classe `Dropout` no cenário B, enquanto o Random Forest obteve os melhores resultados nos cenários A e C.

### Validação cruzada — Random Forest

Resultados da validação cruzada estratificada de cinco folds:

| Cenário | Macro-F1 médio ± desvio padrão |
|---|---:|
| A — Matrícula | 0,514 ± 0,010 |
| B — Matrícula + 1º semestre | 0,647 ± 0,008 |
| C — Matrícula + 1º e 2º semestres | **0,693 ± 0,010** |

### Importância das variáveis

Foi realizada uma análise das dez variáveis mais importantes para o Random Forest no cenário B, considerando informações de matrícula e do primeiro semestre.

![Top 10 variáveis mais importantes](graficos/Top%2010%20variaveis%20mais%20importantes.png)

## Conclusão

Os experimentos indicaram que a inclusão progressiva de informações acadêmicas melhora o desempenho dos modelos na previsão da situação dos estudantes.

O Random Forest apresentou os melhores resultados de Macro-F1 nos três cenários, alcançando 0,699 no cenário C. A validação cruzada também reforçou a melhora de desempenho conforme novas informações acadêmicas foram incorporadas.

Os resultados destacam a importância dos dados acadêmicos para a identificação de possíveis situações de evasão, embora as previsões dos modelos não devam ser utilizadas como decisões definitivas sobre a trajetória dos estudantes.

## Estrutura do repositório

```text
.
├── README.md
├── Predict_Students'_Dropout_and_Academic_Successipynb.ipynb
├── dataset/
│   └── Predict Students' Dropout and Academic Success.csv
└── graficos/
    ├── Macro f1 - cenario e modelos.png
    └── Top 10 variaveis mais importantes.png
```

## Como executar

O notebook pode ser executado diretamente pelo Google Colab:

1. Acesse o notebook pelo botão **Abrir no Google Colab**, no início deste documento.
2. Execute as células em ordem.
3. Quando solicitado, faça o upload do arquivo CSV disponível na pasta `dataset/` deste repositório.
4. Aguarde a execução dos experimentos e a geração dos resultados.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Referência

REALINHO, V. et al. *Predict Students' Dropout and Academic Success*. 2021. Disponível em: [https://doi.org/10.24432/C5MC89](https://doi.org/10.24432/C5MC89).

## Licença

O dataset utilizado neste projeto está disponibilizado sob a licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), permitindo sua redistribuição desde que seja fornecida a devida atribuição aos autores originais.

Este projeto possui finalidade acadêmica e experimental.
