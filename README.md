# Classificação de gêneros musicais com aprendizado de máquina utilizando dados do Spotify

Repositório do trabalho da disciplina de Deep Learning, da Universidade Federal do Rio Grande do Norte (UFRN).

- **Discente:** Lucila Gabriela Gomes Costa
- **Docente:** Helton Maia
- **Curso:** Engenharia da Computação

---

## 1. Introdução

Serviços de streaming organizam milhões de músicas por gênero, como rock, pop ou samba. Essas informações nem sempre são confiáveis, porque muitas vezes são preenchidas à mão ou vêm de dados incompletos.

Este trabalho testa se é possível descobrir o gênero de uma música usando apenas as medidas de som que o Spotify calcula para cada faixa. Foram comparados dois métodos de aprendizado de máquina: a regressão logística, que é simples, e a Random Forest, que combina muitas árvores de decisão.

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

### 3.2 Random Forest

Conjunto de 200 árvores de decisão. Cada árvore faz perguntas sobre as medidas (por exemplo, "a energia é maior que 0,6?") e dá um voto. O gênero final é o mais votado. Como cada árvore aprende com uma parte diferente dos dados, o conjunto costuma errar menos do que uma árvore sozinha.

### 3.3 Métricas

- **Acurácia:** porcentagem de músicas em que o modelo acertou o gênero.
- **F1 macro:** média da nota F1 dos 10 gêneros, com o mesmo peso para cada um. A nota F1 junta a precisão (quando o modelo diz um gênero, quantas vezes acerta) e a revocação (de todas as músicas de um gênero, quantas o modelo encontrou).
- **Matriz de confusão:** tabela que mostra para qual gênero cada música errada foi classificada.

## 4. Resultados

### 4.1 Comparação geral

| Modelo | Acurácia (validação) | F1 macro (validação) | Acurácia (teste) | F1 macro (teste) |
|---|---|---|---|---|
| Regressão logística | 0,5278 | 0,5043 | 0,5102 | 0,4901 |
| Random Forest | 0,6963 | 0,6909 | **0,6956** | **0,6914** |

A Random Forest acertou cerca de 18 pontos percentuais a mais que a regressão logística no teste. Os resultados na validação e no teste são parecidos, o que indica que os modelos não se ajustaram demais aos dados de validação.

### 4.2 Desempenho por gênero no teste

| Gênero | F1 regressão logística | F1 Random Forest |
|---|---|---|
| classical | 0,80 | 0,88 |
| metal | 0,69 | 0,81 |
| jazz | 0,57 | 0,78 |
| samba | 0,69 | 0,73 |
| country | 0,44 | 0,70 |
| rock | 0,15 | 0,68 |
| reggae | 0,39 | 0,63 |
| hip-hop | 0,39 | 0,59 |
| electronic | 0,49 | 0,58 |
| pop | 0,28 | 0,53 |

Os gêneros mais parecidos, como classical e metal, foram os mais bem classificados. Pop e rock foram os mais difíceis para a regressão logística, e a Random Forest melhorou bastante a separação desses gêneros.

### 4.3 Onde os modelos erram

- **Regressão logística:** rock foi confundido com country 45 vezes, e hip-hop com reggae 40 vezes.
- **Random Forest:** electronic foi confundido com hip-hop 20 vezes, hip-hop com reggae 20 vezes e hip-hop com pop 19 vezes.

Os erros mais comuns acontecem entre gêneros que compartilham características de som, como ritmo marcado e volume alto.

### 4.4 Medidas mais importantes na Random Forest

As medidas que as árvores mais usaram foram:

1. Acústica (cerca de 0,13)
2. Volume (cerca de 0,10)
3. Dançabilidade (cerca de 0,10)
4. Energia (cerca de 0,10)

Já as menos usadas foram *time_signature*, *explicit* e *mode*. Na regressão logística, acústica, dançabilidade, energia e volume também aparecem entre as medidas com pesos mais fortes, o que reforça que elas são as mais úteis para separar os gêneros.

## 5. Limitações

- As medidas de som vêm prontas do Spotify. Por isso, o trabalho não analisa diretamente o áudio.
- Os gêneros vêm da base de dados e podem ter erros. Uma música pode pertencer a mais de um gênero, e aqui foi mantido apenas um deles.
- Os resultados vêm de uma única divisão entre treino, validação e teste. Não foram testadas várias divisões nem várias configurações dos modelos.
- A Random Forest foi escolhida com base na validação. O teste foi usado uma única vez para cada modelo, para a nota final.
- A importância das medidas mostra quanto cada uma foi usada, mas não indica a direção do efeito. A regressão logística mostra a direção pelos pesos.

## 6. Referências

- Spotify Tracks Dataset (maharshipandya), Kaggle: https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset
- Belcic, Ivan. O que é classificação no aprendizado de máquina? 2024. Disponível em: https://www.ibm.com/br-pt/think/topics/classification-machine-learning
- Lee, Fangfang. O que é regressão logística? 2025. Disponível em: https://www.ibm.com/br-pt/think/topics/logistic-regression
