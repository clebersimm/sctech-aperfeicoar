# PoupaEnergia — A sala está ocupada ou vazia?

> Projeto Avaliativo do curso SCTEC Aperfeiçoar: Integração de IA com Dados [T1] — Módulo Único

---

## Qual problema o PoupaEnergia resolve?

Imagine um prédio industrial com várias salas técnicas e escritórios. Muitas vezes o ar-condicionado
e as luzes ficam ligados em salas onde não há ninguém, e isso gera desperdício de energia e dinheiro.

O PoupaEnergia usa as informações de sensores instalados nas salas para descobrir automaticamente
se o ambiente está ocupado ou vazio. Com essa resposta, o sistema do prédio pode desligar o
ar-condicionado e a iluminação quando ninguém estiver usando a sala.

---

## Quais informações os sensores fornecem?

| Informação | O que significa |
|---|---|
| Temperatura | Quão quente está a sala (°C) |
| Umidade | Quanto vapor de água existe no ar (%) |
| Luminosidade | Quanta luz há no ambiente (Lux) |
| CO₂ | Quantidade de gás carbônico no ar; aumenta quando há pessoas respirando |
| Razão de umidade | Um cálculo que combina umidade e temperatura |
| Ocupação | A resposta que queremos prever: 0 = vazia, 1 = ocupada |  

Os dados vêm de uma base pública chamada Occupancy Detection Dataset (UCI / Kaggle).
A base usada no projeto pode ser baixada [neste link](https://drive.google.com/drive/folders/1smRISvWXPVRgpe3Hvj44j1KO5_ftJPT0?usp=sharing).


## Fase 1 - Análise Exploratória (EDA)

Nesta etapa os dados foram analisados antes de qualquer modelo ser criado.

- A base tem 20.560 registros, com uma medição por minuto durante cerca de duas semanas, e nenhum valor faltando.
- A coluna de data e hora foi avaliada e depois removida, porque os modelos usam apenas as medições dos sensores.
- Foram criados três gráficos: a distribuição de cada sensor com a sala vazia e ocupada, a proporção entre os dois casos e a relação entre os sensores.

O que os dados mostraram:

- A sala está vazia em 77% dos registros. Um modelo só será útil se acertar mais do que isso.
- A luminosidade é o sinal mais forte de ocupação. CO₂ e temperatura ajudam, e a umidade quase não ajuda.
- Os sensores trabalham em escalas muito diferentes (a luz vai de 0 a 1697, a temperatura de 19 a 24), o que precisará ser ajustado para um dos modelos.

## Fase 2: Limpeza e Tratamento de Dados (Data Prep)

Nesta etapa os dados foram preparados para que os modelos aprendam apenas com informações confiáveis.

- Registros repetidos foram removidos: 1.441 linhas eram iguais a outras, quase todas com a sala vazia. A base ficou com 19.119 registros.
- A base não tinha valores faltando. Para testar o tratamento, alguns valores foram apagados de propósito em uma cópia e preenchidos de novo: com a média nos sensores de comportamento equilibrado e com a mediana nos que têm valores extremos (temperatura, luminosidade e CO₂).
- Gráficos boxplot mostraram valores fora do padrão, principalmente em temperatura e CO₂. Eles foram mantidos, porque não são erros: aparecem quando a sala está em uso e ajudam o modelo a reconhecer a ocupação.


## Fase 3: Feature Engineering   

Nesta etapa foi criada uma nova informação a partir das que já existiam.

- A nova coluna divide o CO₂ pela luminosidade. Ela junta dois sinais de presença em um só número: com a sala vazia o valor fica alto (perto de 477), e com a sala ocupada cai para perto de 2.
- Foi somado 1 à luminosidade antes da divisão para evitar divisão por zero, já que a luz fica apagada na maior parte do tempo com a sala vazia.


## Fase 4: Divisão e Balanceamento dos Dados   

Nesta etapa os dados foram separados em duas partes: uma para o modelo aprender e outra para testar se ele aprendeu de verdade.

- As informações dos sensores (incluindo a nova coluna criada na Fase 3) foram separadas da resposta que queremos prever, que é se a sala está ocupada ou vazia.
- 80% dos registros (15.295) ficaram para o modelo aprender e 20% (3.824) foram guardados para o teste final.
- As duas partes mantêm a mesma proporção da base completa: 75% de sala vazia e 25% de sala ocupada. Assim o teste representa bem a situação real do prédio.
- O sorteio da divisão é sempre o mesmo, para que qualquer pessoa que rode o projeto chegue aos mesmos resultados.
- A divisão foi feita antes de qualquer ajuste nos dados. Se o ajuste usasse também os dados de teste, o modelo "veria" parte das respostas antes da prova e pareceria melhor do que realmente é.


## Fase 5: Escalonamento de Variáveis (StandardScaler)

Nesta etapa os dados foram preparados de forma diferente para cada um dos dois modelos que serão testados.

- O primeiro modelo (KNN) decide comparando a sala com situações parecidas do passado e mede essa semelhança pela distância entre os números dos sensores. Como a luz vai de 0 a 1.697 e a temperatura só de 19 a 24, a luz pesaria muito mais que os outros sensores. Por isso todos os sensores foram colocados na mesma escala.
- O ajuste de escala foi calculado apenas com os dados de aprendizado e depois aplicado aos dados de teste, do mesmo jeito que acontecerá com as medições novas dos sensores no prédio.
- O segundo modelo, Árvore de Decisão, usa os dados originais. Ele faz perguntas sobre um sensor de cada vez, como "a luz está acima de certo valor?", então a diferença de escala entre os sensores não atrapalha. Manter os valores originais também deixa as regras do modelo fáceis de entender.

## Fase 6: Ajuste de Parâmetros e Combate ao Overfitting

Nesta etapa os dois modelos foram treinados várias vezes, cada vez com um ajuste diferente, para encontrar o ponto em que eles aprendem o padrão sem decorar os dados.

- Um modelo que decora acerta tudo nos dados que já viu, mas não melhora com os dados novos. Por isso cada ajuste foi medido nas duas partes: a de aprendizado e a de teste.
- No primeiro modelo (KNN) foi testado quantas situações parecidas do passado ele consulta antes de decidir: 1, 3, 5, 7 e 9. Consultando só 1, ele acertou 100% no aprendizado e menos no teste, sinal de que decorou. Consultando 5, os acertos ficaram praticamente iguais nas duas partes (cerca de 99,5%), o resultado mais equilibrado.
- No segundo modelo (Árvore de Decisão) foi testado quantas perguntas em sequência ele pode fazer: 3, 5, 7, 10 ou sem limite. Sem limite, ele chegou a 18 perguntas e acertou 100% no aprendizado, mas no teste ficou igual ao modelo com 10 perguntas. Com 3 perguntas, os resultados das duas partes ficaram quase iguais, mas com um pouco menos de acerto no teste.
- Todos os ajustes acertaram mais de 98% no teste, bem acima dos 75% que alguém acertaria dizendo sempre que a sala está vazia. A escolha do melhor ajuste de cada modelo e a comparação entre os dois ficam para a Fase 7.


## Fase 7: Avaliação da Acurácia e Veredito Final

Nesta etapa o melhor ajuste de cada modelo foi colocado à prova com os dados de teste, que nenhum dos dois tinha visto, para decidir qual deles o prédio deve usar.

- Do primeiro modelo (KNN) foi escolhido o ajuste que consulta 5 situações parecidas do passado, o mais equilibrado da Fase 6. Da Árvore de Decisão foi escolhido o limite de 7 perguntas em sequência, que acerta mais que as árvores menores sem decorar os dados.
- Nos 3.824 registros de teste, o KNN acertou 99,48% e errou 20 vezes. A Árvore de Decisão acertou 99,01% e errou 38 vezes, quase o dobro.
- O erro mais grave para o prédio é dizer que a sala está vazia quando tem gente dentro, porque o sistema desligaria a luz e o ar-condicionado com pessoas na sala. O KNN errou assim 7 vezes, e a árvore 13.
- O outro erro, dizer que a sala está ocupada quando está vazia, só deixa os equipamentos ligados sem necessidade. O KNN errou assim 13 vezes, e a árvore 25.

O modelo escolhido para o PoupaEnergia é o KNN. Ele acertou mais, errou menos nos dois tipos de erro e teve o mesmo desempenho nos dados de aprendizado e nos dados novos. A Árvore de Decisão continua sendo uma boa opção quando for preciso explicar com facilidade por que o sistema tomou cada decisão.

## Arquivos 

Resolução - [Notebook poupaenergia](notebooks/poupaenergia.ipynb)   
Fonte de dados utilizada - [Data](data/)
