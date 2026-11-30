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

