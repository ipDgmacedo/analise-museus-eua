# analise-museus-eua
# Inteligência de Mercado: Análise Exploratória e Benchmarking para o Nur Mah Museum 🏛️

Este repositório contém uma análise aprofundada do panorama do setor cultural e museológico dos Estados Unidos. O projeto foi desenvolvido com o objetivo de mapear o mercado, identificar padrões regionais e compreender dinâmicas financeiras para apoiar a estratégia de expansão, captação de recursos e parcerias do **Nur Mah Museum**.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Base de Dados:** Dataset *Museum Directory* (com mais de 33.000 registos).
* **SGBD & Linguagem:** PostgreSQL e SQL para extração, filtragem e agregação dos dados.
* **Ambiente de Desenvolvimento:** Jupyter Notebook (`.ipynb`) para documentação e estruturação do relatório.
* **Visualização de Dados:** Gráficos personalizados gerados através do Microsoft Excel.

---

## 📊 Principais Insights da Análise

### 1. Distribuição por Tipos de Museu
O mercado americano apresenta uma forte concentração em instituições de preservação histórica (*Historic Preservation*), enquanto os museus de arte representam uma fatia consideravelmente menor do ecossistema total.
![Distribuição por Tipo](Captura%20de%20tela%202026-06-27%20193615.png)

### 2. Concentração Geográfica
Os principais polos culturais e de investimento concentram-se nos estados da **Califórnia (CA)**, **Nova Iorque (NY)** e **Texas (TX)**, sugerindo as melhores regiões para a realização de *benchmarking* e procura de parcerias.
![Distribuição Geográfica](Captura%20de%20tela%202026-06-27%20193558.png)

### 3. Cenário Financeiro e Outliers
Os museus de Ciência e Arte registam as maiores receitas médias. No entanto, a análise identificou distorções massivas causadas por grandes instituições académicas (como os museus da Universidade de Harvard), o que exige a utilização de métricas robustas (como medianas e percentis) para análises financeiras realistas.
![Receita Média por Tipo](Captura%20de%20tela%202026-06-27%20193535.png)

---

## 🎯 Recomendações Estratégicas para o Museu

1. **Modelos de Parceria:** Replicar modelos de sucesso de captação de recursos através de parcerias com universidades e grandes conglomerados culturais.
2. **Foco Regional:** Priorizar esforços de aproximação e estudos de mercado nos estados de forte concentração (CA e NY).
3. **Métricas de Avaliação:** Evitar decisões baseadas em médias simples do setor, utilizando sempre a mediana como referência para não ser influenciado por *outliers* financeiros.

---

## 📁 Estrutura deste Repositório

* `analysisMuseums.ipynb`: O caderno Jupyter contendo toda a narrativa do projeto e as consultas SQL executadas.
* `*.png`: Imagens dos gráficos gerados que alimentam o relatório visual.
