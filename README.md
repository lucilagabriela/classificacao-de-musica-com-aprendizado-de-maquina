# Classificação de gêneros musicais com aprendizado de máquina utilizando dados do Spotify

Repositório do trabalho da disciplina de Deep Learning, da Universidade Federal do Rio Grande do Norte (UFRN).

- **Discente:** Lucila Gabriela Gomes Costa
- **Docente:** Helton Maia
- **Curso:** Engenharia da Computação

---

## 1. Introdução

Serviços de streaming organizam milhões de músicas por gênero, como rock, pop ou samba. Essas informações nem sempre são confiáveis, porque muitas vezes são preenchidas à mão ou vêm de dados incompletos.

Este trabalho testa se é possível descobrir o gênero de uma música usando apenas as medidas de som que o Spotify calcula para cada faixa. Foram comparados três métodos de aprendizado de máquina: a regressão logística, que é simples; a Random Forest, que combina muitas árvores de decisão; e uma rede neural do tipo perceptron multicamadas (MLP).

O problema é uma **classificação**: para cada música, o programa escolhe um entre 10 gêneros.

## 2. Dados

- **Fonte:** base *Spotify Tracks Dataset*, disponível no Kaggle: https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset
- **Tamanho original:** 114.000 músicas e 114 gêneros.
- **Gêneros usados:** 10 gêneros bem diferentes entre si: pop, rock, hip-hop, jazz, classical, electronic, metal, country, reggae e samba.
- **Limpeza:**
  - Coluna de índice removida, por não trazer informação sobre a música.
  - Música com dados faltando removida (uma linha, com artista, álbum e nome vazios).
  - Mantidos apenas os 10 gêneros escolhidos.
  - Músicas repetidas removidas, mantendo a primeira aparição de cada uma.
- **Resultado final:** 9.458 músicas, entre 836 e 1.000 por gênero. Os gêneros estão equilibrados.
- **Medidas usadas:** 14 medidas de som, como duração, energia, volume, dançabilidade, acústica e ritmo (*tempo*). A popularidade foi deixada de fora, porque não mede o som.
- **Divisão:** 70% para treino (6.620 músicas), 15% para validação (1.419) e 15% para teste (1.419). A divisão mantém a mesma proporção de cada gênero em todas as partes e usa sempre o mesmo sorteio (`random_state=42`).
- **Escala:** todas as medidas foram colocadas na mesma escala. A escala foi calculada só com os dados de treino, para não influenciar o teste.

## 3. Métodos

### 3.1 Regressão logística

Modelo simples de classificação. Para cada gênero, ele calcula uma pontuação somando as medidas com pesos, e escolhe o gênero com a maior pontuação. Serve como ponto de comparação.

![Matriz de confusão da Regressão Logística](Gráficos/matriz-de-confusao-rl.png)

### 3.2 Random Forest

Conjunto de 200 árvores de decisão. Cada árvore faz perguntas sobre as medidas (por exemplo, "a energia é maior que 0,6?") e dá um voto. O gênero final é o mais votado. Como cada árvore aprende com uma parte diferente dos dados, o conjunto costuma errar menos do que uma árvore sozinha.

![Matriz de confusão da Random Forest](Gráficos/matriz-de-confusao-rf.png)

### 3.3 Rede neural (MLP)

Rede neural com duas camadas escondidas, de 64 e 32 neurônios, e função de ativação ReLU. Cada neurônio faz uma soma ponderada das entradas e aplica a ReLU, que transforma valores negativos em zero. Durante o treino, os pesos são ajustados a cada época, para reduzir o erro (*loss*) nas músicas de treino. O treino foi limitado a 300 épocas. Os tamanhos das camadas foram escolhidos como ponto de partida, sem ajuste fino.

![Matriz de confusão da Rede Neural MLP](Gráficos/matriz-de-confusao-mlp.png)

### 3.4 Métricas

- **Acurácia:** porcentagem de músicas em que o modelo acertou o gênero.
- **F1 macro:** média da nota F1 dos 10 gêneros, com o mesmo peso para cada um. A nota F1 junta a precisão (quando o modelo diz um gênero, quantas vezes acerta) e a revocação (de todas as músicas de um gênero, quantas o modelo encontrou).
- **Matriz de confusão:** tabela que mostra para qual gênero cada música errada foi classificada.

## 4. Resultados

### 4.1 Comparação geral

| Modelo | Acurácia (validação) | F1 macro (validação) | Acurácia (teste) | F1 macro (teste) |
|---|---|---|---|---|
| Regressão logística | 0,5278 | 0,5043 | 0,5102 | 0,4901 |
| Random Forest | 0,6963 | 0,6909 | **0,6956** | **0,6914** |
| MLP | 0,6089 | 0,6022 | 0,5962 | 0,5920 |

A Random Forest acertou cerca de 18 pontos percentuais a mais que a regressão logística no teste. A MLP ficou no meio: cerca de 9 pontos acima da regressão logística e cerca de 10 pontos abaixo da Random Forest. Nos três modelos, os resultados na validação e no teste são parecidos, o que indica que eles não decoraram os dados de treino.

![Resultado dos três métodos](Gráficos/resultado-3-metodos.png)

### 4.2 Desempenho por gênero no teste

| Gênero | F1 regressão logística | F1 Random Forest | F1 MLP |
|---|---|---|---|
| classical | 0,80 | 0,88 | 0,86 |
| metal | 0,69 | 0,81 | 0,76 |
| jazz | 0,57 | 0,78 | 0,71 |
| samba | 0,69 | 0,73 | 0,65 |
| country | 0,44 | 0,70 | 0,57 |
| rock | 0,15 | 0,68 | 0,44 |
| reggae | 0,39 | 0,63 | 0,51 |
| hip-hop | 0,39 | 0,59 | 0,52 |
| electronic | 0,49 | 0,58 | 0,44 |
| pop | 0,28 | 0,53 | 0,45 |

Classical e metal foram os gêneros mais bem classificados pelos três modelos, porque têm características de som mais marcadas. Pop e rock foram os mais difíceis para a regressão logística. A Random Forest melhorou bastante a separação desses dois gêneros, e a MLP também melhorou, mas em menor grau.

### 4.3 Onde os modelos erram

- **Regressão logística:** rock foi confundido com country 45 vezes, e hip-hop com reggae 40 vezes.
- **Random Forest:** electronic foi confundido com hip-hop 20 vezes, hip-hop com reggae 20 vezes e hip-hop com pop 19 vezes.
- **MLP:** reggae foi confundido com hip-hop 33 vezes, e country foi confundido com rock 21 vezes.

Os erros mais comuns acontecem entre pares de gêneros que os modelos têm dificuldade de separar.

### 4.4 Medidas mais importantes na Random Forest

As medidas que as árvores mais usaram foram:

1. Acústica (cerca de 0,13)
2. Volume (cerca de 0,10)
3. Dançabilidade (cerca de 0,10)
4. Energia (cerca de 0,10)

Já as menos usadas foram *time_signature*, *explicit* e *mode*. Na regressão logística, acústica, dançabilidade, energia e volume também aparecem entre os pesos mais fortes. Essa coincidência sugere que essas medidas são importantes para separar os gêneros, mas não prova que elas causam a diferença entre eles. A MLP não tem uma medida de importância direta, por isso não entra nesta comparação.

## 5. Conclusões
- Os melhores resultados foram, respectivamente, da Random Forest (70%), MLP (60%) e Regressão logística (51%).
- Os gêneros melhores classificados foram classical e rock.
  - Provavelmente porque têm características mais marcantes.
- Gêneros com ritmo e volume parecidos provavelmente se confundem.

## 6. Referências

- Spotify Tracks Dataset (maharshipandya), Kaggle: https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset
- Belcic, Ivan. O que é classificação no aprendizado de máquina? 2024. Disponível em: https://www.ibm.com/br-pt/think/topics/classification-machine-learning
- Lee, Fangfang. O que é regressão logística? 2025. Disponível em: https://www.ibm.com/br-pt/think/topics/logistic-regression
