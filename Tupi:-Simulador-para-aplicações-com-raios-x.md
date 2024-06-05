# Introdução

A técnica de Monte Carlo é amplamente utilizada nas implementações computacionais que simulam processos estocásticos. Exemplos na Física não faltam. Simuladores computacionais para aplicações em física das radiações utilizam a técnica de Monte Carlo com muita frequência.

Estes simuladores utilizam, em sua maioria, processos como **histórias de eventos**, isto é, simulam a criação de eventos com características controladas por distribuições de probabilidade e acompanham a evolução deste evento. A evolução em si também é função de distribuições de probabilidade e o final de cada história depende de condições tais como absorção, detecção ou perda para o meio. Assim, ao se encerrar uma história, dá-se início a um novo evento, nova história.

Como os simuladores são geralmente utilizados, entre outros objetivos, como fonte de dados para planejamento e avaliação de cenários de resultados experimentais, o parâmetro **estatística de contagem** é sempre um elemento de grande peso, ou seja, o número de eventos (histórias) deve ser suficientemente grande para garantir que os resultados obtidos pela simulação possam ser considerados estatisticamente representativos. Como consequência, o tempo de processamento, o tempo de simulação, normalmente é elevado.

Para se reduzir este tempo de simulação, mantendo-se a estatística de contagem, pode-se adotar diferentes estratégias. Neste projeto, o foco está no uso de processamento paralelo e distribuído pela implementação de um simulador desenvolvido em linguagem de programação paralela/distribuída: **Charm++** (KALE; ZHENG, 2013).

Na física do raio x, como as histórias dos fótons (os eventos) não se interferem, ou seja, são processos independentes, e os estados intermediários das histórias não dependem dos estados anteriores, isto é, são processos **markovianos**, uma abordagem possível para redução do tempo de simulação é a paralelização/distribuição das histórias dos fótons. As histórias dos fótons são trivialmente paralelizáveis, mas o processamento de cada história individualmente, do seu início ao fim, é um processo serial.

Como computar o desempenho de um simulador otimizado com paralelismo/distribuição de processos? Uma ferramenta útil para esta medida é a análise de Amdahl.

# Lei de Amdahl

## Desempenho

Define-se um parâmetro chamado **desempenho** $d$ que representa a carga total de processamento $W$ dividido pelo tempo de processamento $T$:

> $d={W}/{T}$.

A carga total pode ser: volume de dados processados, número de instruções ou operações executadas ou outro parâmetro que seja relevante no tocante do consumo de tempo.

Uma estratégia de otimização é avaliada em função da comparação entre dois desempenhos: um considerado referência e outro obtido com a implementação da estratégia em si. O desempenho de referência é assumido ser normalmente a razão entre a carga de processamento $W$ e o tempo $T_1$ comprometido no seu processamento usando apenas um processador: $d_1={W}/{T_1}$.

Assumindo um processo paralelizável e um ambiente de execução com $n$ elementos de processamento independentes, percebe-se que o tempo de processamento da carga $W$ é reduzido por um fator de aproximadamente $1/n$ dado que cada processador trata de uma fração da carga total $W/n$. Logo, o tempo para processar esta fração de de carga $W/n$ deve ser $T_n=T_1/n$.

Mas é importante perceber que neste tempo $T_n$, os $n$ elementos de processamento realizam simultaneamente os seus trabalho, isto é, processam a garga total $W$. Assim, observando o ambiente como um todo, o desempenho será: $d_n = W/T_n$.

A razão entre os desempenhos é uma medida que indica a otimização do sistema em função da adoção da estratégia de otimização. Esta razão, chamada de ***speedup*** $s$, é a taxa de "aceleração" do processamento:

> $s = \dfrac{d_n}{d_1} = \dfrac{\frac{W}{T_n}}{\frac{W}{T_1}} = \dfrac{T_1}{T_n} = n$.

## O tempo de processamento

No dia a dia, o tempo de processamento total é o tempo de processamento serial $T_s$ mais o tempo de processamento paralelizável $T_p$ mais o tempo para processamento de mensagens $T_m$:

> $T_1 = T_s+T_p+T_m$.

Normalizando a expressão:

> $\dfrac{T_s+T_m}{T_1}+\dfrac{T_p}{T_1}=$ $NP + P$ $= (1-P) + P$,

onde $NP$ e $P$ são os percentuais de processamento não paralelizável e paralelizável respectivamente. Por uma questão de simplicificação, expressa-se o percentual não paralelizável como $NP=1-P$.

Assim, pode-se expressar o tempo $T_n$ como o tempo não paralelizável $(T_s + T_m)$ mais o paralelizável $({T_p}/{n})$, ou seja:

> $T_n = T_s + T_m + \dfrac{T_p}{n}$
>
> $\dfrac{T_n}{T_1} = \dfrac{T_s + T_m}{T_1} + \dfrac{1}{n}\dfrac{T_p}{T_1} = (1-P)+\dfrac{P}{n}$.

O speedup $s$ passa a ser expresso como:

> $s = \dfrac{1}{(1-P)+\dfrac{P}{n}}=$ $\dfrac{n}{n-(n-1)P}$.

Esta análise é conhecida como **argumento de Amdahl** ou **lei de Amdahl** (AL-HAYANNI, 2020).

Para uma execução completamente serial $(P=0),$ o speedup é 1 e para uma execução completamente paralelizável $(P=1),$ o speedup é igual ao número de processos paralelos ($n$). Para valores intermediários de $P$, percebe-se que o speedup tende para a razão $1/(1-P)$ conforme $n$ aumenta. Este valor é ditado pela porção não paralelizável do processo.

A figura 1 a seguir exemplifica o comportamento para o caso hipotético de $n=10$. Na figura 2, observa-se, para diferentes taxas de paralelismo, o comportamento do speedup em função do número de processos paralelos.

> Figura 1.
>
>![Figura 1.](https://github.com/lfolive/TupiXRaySimulator/assets/104803624/8af3512d-e270-4c61-988d-e4ebd36bf46a)

> Figura 2.
>
>![Figura 2.](https://github.com/lfolive/TupiXRaySimulator/assets/104803624/60f9f0e7-d2b2-4d97-bd95-60a48c030208)

Se $n$ processos paralelos trocam mensagens entre si, tem-se que cada processador consome $(n-1)T_m$ para processar as mensagens encaminhadas e $T_m$ para encaminhar sua mensagem. Logo, o tempo envolvido na troca de mensagens é de ordem $nT_m$ e a expressão do speedup será:

> $s=\dfrac{T_1}{T_n} = \dfrac{S+M+P}{S+nM+\dfrac{P}{n}}$,

onde $S=T_s/T_1$ é a fração serial, $M=T_m/T_1$ é a fração na comunicação de uma mensagem e $P=T_p/T_1$ é a fração paralelizável.

Observando a figura 3, é perceptível que, com o aumento do número de processos paralelos, o tempo para as trocas de mensagens aumenta proporcionalmente. Para uma arquitetura de comunicação de baixa performance, o tempo consumido na comunicação pode tornar-se proibitivo e comprometer o ganho de processamento com o aumento de processos paralelos, ou seja, a performance deteriora-se-se.

Na figura 3, o tempo comprometido com o processamento das mensagem representa 5% da fração não paralelizável.

> Figura 3.
>
>![speedup03](https://github.com/lfolive/TupiXRaySimulator/assets/104803624/8b9b70cc-97f2-4073-8330-c7579825ffdd)



