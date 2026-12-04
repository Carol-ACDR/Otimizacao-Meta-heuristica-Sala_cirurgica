# Alocação de horas de sala cirúrgica com programação linear

Projeto do Grupo 7 para o Desafio 1 da unidade de Otimização e Meta-Heurísticas da Residência em Inteligência Artificial.

Uma divisão hospitalar dispõe de 305,6 horas semanais de sala cirúrgica para distribuir entre 20 cirurgiões. O notebook usa programação linear para encontrar a alocação que maximiza a receita profissional estimada dentro dos limites do exercício. O caso é uma adaptação didática do estudo de Kuo et al. (2003). [Estudo original](https://scholars.duke.edu/publication/675642)

## Como funciona

1. O notebook explora os dados fornecidos no próprio arquivo. Cada cirurgião tem um código numérico e um valor de produtividade, medido em unidades monetárias normalizadas por hora de sala.
2. Cada variável de decisão representa as horas semanais atribuídas a um cirurgião. O modelo aloca todas as 305,6 horas, fixa 12 horas para cada um dos quatro cirurgiões de transplante e permite de 8 a 31 horas para cada um dos demais.
3. A função objetivo soma a produtividade por hora de cada cirurgião multiplicada pelas horas que ele recebe. O modelo é implementado em Pyomo e resolvido com GLPK.
4. O notebook verifica o total de horas e os limites individuais, apresenta a alocação por cirurgião e compara a receita otimizada com a referência histórica do exercício.

## Como executar no Colab

1. Baixe o [notebook do projeto](OM_Desafio_1_Sala_Cirurgica_G7.ipynb), importe-o no Google Colab e use um ambiente com CPU.
2. Execute a célula de setup para instalar o Pyomo e o pacote `glpk-utils`.
3. Execute as demais células em ordem para gerar a tabela de alocação, validar as restrições e reproduzir o gráfico de comparação.

## Resultados

O GLPK encontrou uma solução ótima que distribui as 305,6 horas e satisfaz as restrições. Cinco cirurgiões receberam 31 horas, dez receberam 8 horas e um recebeu 22,6 horas. Os quatro cirurgiões de transplante receberam 12 horas cada.

| Métrica | Resultado |
| --- | ---: |
| Receita semanal histórica | 207.700,00 |
| Receita semanal otimizada | 257.856,40 |
| Ganho semanal estimado | 50.156,40 |
| Aumento em relação ao histórico | 24,15% |

As receitas são expressas em unidades monetárias normalizadas. O ganho se refere ao cenário didático. A formulação usa produtividade constante por hora e distribui o tempo em escala semanal. Uma agenda de cirurgias também depende de fatores como urgência, disponibilidade das equipes e horários de cada sala.

## Tecnologias

Python, Pyomo, GLPK, pandas e Matplotlib.

## Equipe

Ana Carolina Dutra, Camila Gois de Jesus e Guilherme Magalhães Junior.  
**Professor** — Matheus Vanzan.
