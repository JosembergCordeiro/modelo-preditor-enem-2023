# Modelo Preditor de Desempenho no ENEM

Rede neural artificial (MLP) que prevê, ao mesmo tempo, as cinco notas do ENEM 2023 (Ciências da Natureza, Ciências Humanas, Linguagens, Matemática e Redação) a partir do questionário socioeconômico do candidato. O modelo é a base do meu Trabalho de Conclusão de Curso no CST em Gestão de Dados (UFPI), que compara o efeito das funções de ativação **ReLU, Sigmoid e Tanh** nas camadas ocultas.

## Principais resultados

**Modelo base (ReLU), conjunto de teste com 419.195 candidatos:**

| Prova | MAE (pontos) | RMSE (pontos) | R² |
|---|---|---|---|
| Ciências da Natureza | 56,93 | 76,59 | 0,226 |
| Ciências Humanas | 59,74 | 76,38 | 0,225 |
| Linguagens e Códigos | 50,30 | 64,28 | 0,240 |
| Matemática | 87,12 | 110,25 | 0,297 |
| Redação | 131,40 | 161,26 | 0,174 |
| **Geral** | **77,10** | **103,91** | **0,232** |

- A rede reduz o erro em **14,3%** em relação a um baseline ingênuo que sempre prevê a média (MAE de 89,92 pontos).
- O sinal preditivo do questionário socioeconômico é real, mas limitado: a variável isolada mais correlacionada com a nota de Matemática tem correlação de apenas ~0,31.

**Experimento do TCC: comparação das funções de ativação**

| Ativação | MAE (pontos) | RMSE (pontos) | R² | Épocas |
|---|---|---|---|---|
| ReLU | 77,067 | 103,977 | 0,232 | 16 |
| Sigmoid | 77,087 | 103,949 | 0,232 | 21 |
| Tanh | 77,149 | 104,052 | 0,230 | 15 |

O teste de Wilcoxon pareado (com correção de Bonferroni) apontou diferenças estatisticamente significativas, mas elas ficam entre 0,020 e 0,083 ponto de erro médio por candidato: **sem relevância prática** na escala do ENEM. Nesta arquitetura rasa (duas camadas ocultas), a escolha da ativação não muda o resultado de forma relevante.

## Etapas do projeto

1. Importação das bibliotecas e dos dados
2. Análise exploratória e filtragem dos candidatos válidos (presentes nas 4 provas, redação avaliada, não treineiros)
3. Pré-processamento: codificação *one-hot* do questionário socioeconômico
4. Divisão treino/teste (80/20) e normalização sem *data leakage*
5. Arquitetura da RNA: entrada (119) → 64 → 32 → 5 saídas
6. Treinamento com Adam, MSE e *EarlyStopping*
7. Avaliação em pontos reais do ENEM e comparação com baseline
8. Experimento comparativo das funções de ativação, com medição da norma do gradiente por camada
9. Validação estatística (Wilcoxon pareado)
10. Conclusão, limitações e trabalhos futuros

## Tecnologias

Python · pandas · NumPy · scikit-learn · TensorFlow/Keras · SciPy · Matplotlib · Google Colab

## Dados

- **Fonte:** Microdados do ENEM 2023 (INEP), na versão disponibilizada no Kaggle: [microdados-enem-2023](https://www.kaggle.com/datasets/llssatcesar/microdados-enem-2023)
- **Tamanho:** 2.166.843 candidatos na base original; 2.095.974 após a filtragem.
- O arquivo de dados **não está neste repositório** por causa do tamanho. Baixe o arquivo `MICRODADOS_ENEM_2023_trabalhado.csv` no link acima.
- Os microdados do INEP são públicos e não identificam os candidatos.

## Como executar

**No Google Colab (recomendado):**
1. Abra o notebook `Modelo_Preditor_de_Desempenho_no_ENEM.ipynb` no Colab.
2. Envie o arquivo `MICRODADOS_ENEM_2023_trabalhado.csv` para a pasta `/content` (ícone de pasta, na barra lateral).
3. Execute todas as células (Ambiente de execução → Executar tudo).

**No computador:**
```bash
pip install -r requirements.txt
```
Depois, troque o caminho `/content/MICRODADOS_ENEM_2023_trabalhado.csv` na seção 1 pelo local onde você salvou o arquivo.

## Limitações

- Cada configuração foi treinada uma única vez (semente 42); não foi medida a variação entre sementes.
- A topologia é rasa; redes com 5 a 8 camadas ocultas são o cenário em que o desvanecimento do gradiente teria mais chance de aparecer.
- Os resultados se restringem ao ENEM 2023 e às variáveis do questionário socioeconômico.

## Autor

**Josemberg Cordeiro** – Analista de Dados
[LinkedIn](https://www.linkedin.com/in/josemberg-cordeiro)
