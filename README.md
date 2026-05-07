# Projeto Python IA: Inteligência Artificial e Previsões

## Case: Score de Crédito dos Clientes

Este projeto foi desenvolvido como parte de um curso de Python com foco em Inteligência Artificial. O objetivo é criar um modelo de machine learning capaz de analisar dados de clientes de um banco e prever automaticamente o score de crédito de cada cliente: **Ruim**, **Ok** ou **Bom**.

### Arquivos do Projeto
- `clientes.csv`: Base de dados com informações dos clientes existentes (usada para treinar o modelo).
- `novos_clientes.csv`: Base de dados com novos clientes para os quais queremos prever o score de crédito.
- `inicial.ipynb`: Notebook Jupyter contendo o código passo a passo do projeto.
- `gabarito.ipynb`: Possivelmente um notebook com respostas ou exemplos (não detalhado aqui).

### Passo a Passo do Projeto

#### Passo 0: Entender o Desafio
- O banco precisa de um sistema automatizado para classificar o score de crédito dos clientes.
- Baseado em dados históricos, o modelo deve aprender padrões e prever se um cliente tem score "Ruim", "Ok" ou "Bom".
- Isso ajuda o banco a tomar decisões de crédito de forma mais eficiente e precisa.

#### Passo 1: Importar a Base de Dados
- Utilizamos a biblioteca `pandas` para ler o arquivo CSV `clientes.csv`.
- Exibimos as primeiras linhas da tabela para visualizar os dados.
- Verificamos as informações da tabela (tipos de dados: int, float, object) para entender as colunas disponíveis.

#### Passo 2: Preparar a Base de Dados para a Inteligência Artificial
- As colunas categóricas (como "profissao", "mix_credito" e "comportamento_pagamento") precisam ser convertidas em números para que o modelo de IA possa processá-las.
- Usamos `LabelEncoder` do `sklearn.preprocessing` para transformar essas colunas em valores numéricos.
- A coluna alvo é "score_credito", que queremos prever. As outras colunas (exceto "id_cliente") serão usadas como features (variáveis de entrada).

#### Passo 3: Criar e Treinar o Modelo de IA
- Explicação básica: O modelo de IA aprende com os dados de treinamento para fazer previsões.
- Separamos os dados em treino (70%) e teste (30%) usando `train_test_split`.
- Testamos dois algoritmos de machine learning:
  - **Árvore de Decisão (Random Forest)**: Modelo baseado em árvores que decide com base em regras aprendidas dos dados.
  - **KNN (K-Nearest Neighbors)**: Modelo que classifica baseado na proximidade com outros pontos no espaço de dados.
- Treinamos ambos os modelos com os dados de treino.

#### Passo 4: Testar o Modelo e Escolher o Melhor
- Fazemos previsões nos dados de teste com ambos os modelos.
- Calculamos a acurácia (precisão) de cada modelo comparando as previsões com os valores reais.
- Escolhemos o modelo com melhor desempenho. Neste caso, a **Árvore de Decisão (Random Forest)** teve melhor acurácia.

#### Passo 5: Usar o Modelo em Produção para Novos Clientes
- Carregamos os dados dos novos clientes do arquivo `novos_clientes.csv`.
- Aplicamos os mesmos codificadores (LabelEncoder) ajustados no treino para transformar as colunas categóricas.
- Usamos o melhor modelo (Random Forest) para fazer previsões nos novos clientes.
- Exibimos os resultados: para cada novo cliente, o score previsto ("Ruim", "Ok" ou "Bom").

### Tecnologias Utilizadas
- **Python**: Linguagem de programação principal.
- **Pandas**: Para manipulação e análise de dados.
- **Scikit-learn (sklearn)**: Biblioteca para machine learning, incluindo pré-processamento, modelos e métricas.
- **Jupyter Notebook**: Ambiente interativo para desenvolvimento e execução do código.

### Como Executar o Projeto
1. Certifique-se de ter Python instalado (recomendado versão 3.8+).
2. Instale as bibliotecas necessárias: `pip install pandas scikit-learn`.
3. Baixe os arquivos CSV (`clientes.csv` e `novos_clientes.csv`) do link fornecido no notebook.
4. Abra o notebook `inicial.ipynb` no Jupyter e execute as células em ordem.
5. Para novos dados, substitua `novos_clientes.csv` e ajuste o código conforme necessário.

### Resultados Esperados
- O modelo deve alcançar uma boa acurácia (geralmente acima de 80-90% dependendo dos dados).
- Para novos clientes, o output será uma lista de scores previstos, ajudando o banco a decidir sobre concessões de crédito.

### Observações
- Este é um projeto educacional para aprender conceitos básicos de IA e machine learning.
- Em um cenário real, seria necessário mais validação, tratamento de dados ausentes e otimização de hiperparâmetros.
- Arquivos da aula: [Link do Google Drive](https://drive.google.com/drive/folders/1FbDqVq4XLvU85VBlVIMJ73p9oOu6u2-J?usp=drive_link)

---

Desenvolvido como parte do curso de Python IA.