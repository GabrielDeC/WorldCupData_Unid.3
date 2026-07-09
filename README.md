# Análise de Dados das Copas do Mundo

Este projeto faz parte da Unidade 3 da Formação de Data Analytics da Digital College utilizando Python. Através das bibliotecas **Pandas** e **Matplotlib**, explorei o histórico das Copas do Mundo da FIFA para entender a dinâmica do torneio ao longo dos anos.

## 🛠️ Linguagem e Bibliotecas Utilizadas

* **Python:** Linguagem base.
* **Pandas:** Para leitura, limpeza e manipulação das tabelas de dados.
* **Matplotlib:** Para a criação das visualizações (gráficos).

---

### 📥 Passo 0: Baixando os Dados Diretamente do Kaggle (Setup)

**O Racional:** Em vez de entrar no site do Kaggle, baixar o arquivo ZIP, extrair e mover para a pasta do projeto manualmente, podemos fazer o Python trabalhar para nós. Utilizando a biblioteca `kagglehub`, o download é feito direto no código. Usei a biblioteca `os` para forçar o download a ir para a pasta onde o código está.

[Fonte dos Dados](https://www.kaggle.com/datasets/abecklas/fifa-world-cup/data "Site Kaggle")

```python
import os
import kagglehub

os.environ["KAGGLEHUB_CACHE"] = r"D:\Códigos\Unid_3_Python"

path = kagglehub.dataset_download("abecklas/fifa-world-cup")
```

### 1. Preparação e Limpeza (Setup Inicial)

**O Racional:** Antes de realizar análises importei as bibliotecas para tratar a base.

```python
import pandas as pd
import matplotlib.pyplot as plt

copas = pd.read_csv('WorldCups.csv')
partidas = pd.read_csv('WorldCupMatches.csv')

partidas = partidas.dropna(how='all')
```

---

### 2. Quem tem mais títulos?

**O Racional:** Utilizando uma contagem simples agrupada por país e escolhendo o **Gráfico de Barras**, que é a melhor opção visual para comparar quantidades absolutas entre diferentes categorias.

```python
campeoes = copas['Winner'].value_counts()

print("Quantas vezes cada país ganhou?")
print(campeoes)

campeoes.plot(kind='bar', color='skyblue', edgecolor='black')

plt.title('Países com mais títulos da Copa do Mundo')
plt.xlabel('País')
plt.ylabel('Quantidade de Títulos')

plt.show()
```
![Gráfico 1](Figure_1.png)

---

### 3. A Evolução do número de gols do Futebol

**O Racional:** Para visualizar tendências cronológicas e a evolução de uma métrica através dos anos, o **Gráfico de Linhas** é sempre a ferramenta ideal.

```python
plt.plot(copas['Year'], copas['GoalsScored'], marker='o', color='green')

plt.title('Evolução de Gols nas Copas do Mundo')
plt.xlabel('Ano da Copa')
plt.ylabel('Total de Gols Marcados')

plt.show()
```
![Gráfico 2](Figure_2.png)

---

### 4. Média de Gols

**O Racional:** A comparação justa entre as edições da década de 30 e as atuais, criei uma nova métrica: a **Média de Gols por Partida**.

```python
copas['Media_Gols'] = copas['GoalsScored'] / copas['MatchesPlayed']

resumo_gols = copas[['Year', 'Country', 'Media_Gols']]

print("Média de gols por partida em cada Copa:")
print(resumo_gols.head(10)) # Mostrando as 10 primeiras
```

---

### 5. O "Fator Casa"

**O Racional:** Para testar se as seleções "da casa" são melhores, somei absolutamente todos os gols marcados em casa e fora. Utilizei um **Gráfico de Pizza** pois o objetivo aqui é analisar a proporção.

```python
total_casa = partidas['Home Team Goals'].sum()
total_fora = partidas['Away Team Goals'].sum()

print(f"Gols dos Mandantes: {total_casa}")
print(f"Gols dos Visitantes: {total_fora}")

valores = [total_casa, total_fora]
nomes = ['Mandantes (Casa)', 'Visitantes (Fora)']
cores = ['#4CAF50', '#FF9800']

plt.pie(valores, labels=nomes, colors=cores, autopct='%1.1f%%', startangle=90)

plt.title('Quem faz mais gols na Copa do Mundo?')

plt.show()
```
![Gráfico 3](Figure_3.png)

---

### 6. Os Maiores Espetáculos (Top 5 Públicos)

**O Racional:** Muitas vezes, a análise de dados não exige um gráfico, mas sim um bom filtro e ordenação para responder a perguntas diretas. Aqui, o objetivo era montar um "Top 5" histórico de engajamento do público. Ordenamos a base de forma decrescente para trazer os maiores números de arquibancada para o topo.

```python
jogos_lotados = partidas.sort_values(by='Attendance', ascending=False)

colunas_que_quero = ['Year', 'Stadium', 'Home Team Name', 'Away Team Name', 'Attendance']

top_5_jogos = jogos_lotados[colunas_que_quero].head(5)

print("Os 5 jogos com maior público na história das Copas:")
print(top_5_jogos)
```
