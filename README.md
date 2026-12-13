# Predict Students' Dropout and Academic Success

Projeto de aprendizagem de máquina desenvolvido para investigar a previsão da evasão e do sucesso acadêmico de estudantes, comparando diferentes algoritmos e a disponibilidade progressiva de informações acadêmicas.

## Pergunta de pesquisa

**Como a disponibilidade progressiva de informações acadêmicas influencia o desempenho de algoritmos de aprendizagem de máquina na predição da evasão e do sucesso acadêmico de estudantes?**

Para investigar essa questão, foram definidos três cenários:

- **Cenário A — Dados de matrícula:** utiliza somente informações disponíveis no momento da matrícula.
- **Cenário B — Matrícula + primeiro semestre:** acrescenta às informações de matrícula os dados acadêmicos do primeiro semestre.
- **Cenário C — Matrícula + dois primeiros semestres:** utiliza as informações de matrícula e os dados acadêmicos dos dois primeiros semestres.

## Dataset

Foi utilizado o conjunto de dados **Predict Students' Dropout and Academic Success**, disponibilizado por Realinho et al. (2021).

O dataset contém **4.424 registros e 35 colunas**, sendo 34 variáveis preditoras e uma variável-alvo (`Target`), responsável por classificar a situação acadêmica dos estudantes em três categorias:

| Classe | Registros | Percentual |
|---|---:|---:|
| Graduate | 2.209 | 49,93% |
| Dropout | 1.421 | 32,12% |
| Enrolled | 794 | 17,95% |

Na inspeção inicial, não foram identificados valores ausentes ou registros duplicados.

**Referência do dataset:**

REALINHO, V. et al. Predict Students' Dropout and Academic Success. 2021. DOI: [10.24432/C5MC89](https://doi.org/10.24432/C5MC89).

O conjunto de dados está disponibilizado sob a licença [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Algoritmos utilizados

Foram avaliados três algoritmos de classificação:

- Regressão Logística (*Logistic Regression*);
- Árvore de Decisão (*Decision Tree*);
- Random Forest.

A avaliação considera principalmente a métrica **Macro-F1**, além do *recall* da classe `Dropout`, devido à importância de identificar estudantes em situação de possível evasão.

Também foi analisada a importância das variáveis para compreender quais informações contribuem para as previsões dos modelos.

## Resultados

Os resultados são organizados de acordo com os três cenários experimentais, permitindo comparar o desempenho dos algoritmos conforme novas informações acadêmicas são incorporadas.

**Resumo dos resultados:**  
[Inserir aqui os principais resultados obtidos, destacando o melhor modelo em cada cenário, os valores de Macro-F1 e o recall de Dropout.]

## Estrutura do repositório

- `README.md`: documentação do projeto.
- Notebook `.ipynb`: implementação dos experimentos, com células executadas e resultados visíveis.
- Dataset: arquivo com os dados utilizados.
- Figuras: gráficos gerados durante a análise.

## Como executar

O projeto pode ser executado pelo Google Colab ou localmente em um ambiente Python com Jupyter Notebook.

### Google Colab

1. Acesse o notebook disponível neste repositório.
2. Abra o arquivo no Google Colab.
3. Certifique-se de que o dataset esteja disponível no caminho esperado pelo notebook.
4. Execute as células em ordem.

### Execução local

1. Clone este repositório:

   ```bash
   git clone URL_DO_REPOSITORIO
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd NOME_DO_REPOSITORIO
   ```

3. Instale as bibliotecas utilizadas:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

4. Abra o Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Abra o notebook do projeto e execute as células em ordem.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Autores

Pedro Henrique de Sousa Dantas Gomes

## Licença e atribuição

O dataset utilizado pertence aos seus respectivos autores e é disponibilizado sob a licença CC BY 4.0. Sua redistribuição deve preservar a atribuição original, conforme os termos da licença.

Este projeto possui finalidade acadêmica e experimental. As previsões dos modelos não devem ser interpretadas como decisões definitivas sobre a trajetória acadêmica dos estudantes.
