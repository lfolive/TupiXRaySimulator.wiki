# Introdução

> A técnica de Monte Carlo é amplamente utilizada nas implementações 
  computacionais que simulam processos estocásticos. Exemplos na 
  Física não faltam. Simuladores computacionais para aplicações em 
  física das radiações utilizam a técnica de Monte Carlo com muita 
  frequência.

> Estes simuladores utilizam, em sua maioria, processos como 
  **histórias de eventos**, isto é, simulam a criação de eventos 
  com características controladas por distribuições de 
  probabilidade e acompanham a evolução deste evento. A evolução 
  em si também é função de distribuições de probabilidade. 
  O final de cada história depende de condições tais como 
  absorção, detecção ou perda para o meio e, ao encerrar uma 
  história, dá-se início a um novo evento (nova história).

>  Como os simuladores são geralmente utilizados, entre outros 
   objetivos, como fonte de dados para planejamento e avaliação de 
   cenários de resultados experimentais, o parâmetro **estatística 
   de contagem** é sempre um elemento de grande peso, ou seja, o 
   número de eventos (histórias) deve ser suficientemente grande 
   para garantir que os resultados obtidos pela simulação possam 
   ser considerados estatisticamente representativos. Como 
   consequência, o tempo de processamento, o tempo de simulação, 
   normalmente é elevado.

>  Para se reduzir este tempo de simulação, mantendo-se a 
   estatística de contagem, pode-se adotar diferentes estratégias. 
   Neste projeto, o foco está no uso de processamento paralelo e 
   distribuído pela implementação de um simulador desenvolvido em 
   linguagem de programação paralela/distribuída: **Charm++**
   (KALE; ZHENG, 2013). 

>  Na física do raio x, como as histórias dos fótons (os eventos) 
   não se interferem, ou seja, são processos independentes, e os 
   estados intermediários das histórias não dependem dos estados 
   anteriores, isto é, são processos **markovianos**, uma abordagem 
   possível para redução do tempo de simulação é a 
   paralelização/distribuição das histórias dos fótons.

## Lei de Amdahl

>  Em um ambiente de computação com $n$ processadores disponíveis, 
   pode-se executar $n$ histórias simultaneamente. Logo, o tempo 
   de processamento paralelizado tende a $T(n)=T(1)/n$, onde 
   $T(1)$ é o tempo de execução com 1 processador. A otimização 
   é medida como <b>speedup</b> $s$ que é a taxa de "aceleração" 
   do processamento:

1. $s=T(1)/T(n)$.

>  No caso ideal, isto é, com processos trivialmente paralelizáveis 
   (sem execuções seriais), o speedup será $s=n$.

>  No dia a dia, o tempo de processamento é a soma dos tempos 
   de processamento serial $T_s$ mais os de processamento 
   paralelizável $T_p$ mais os de troca de mensagens $T_m$:

2. $T(1)=T_s+T_p+T_m$. 

>  Normalizando a expressão: 

3. $\dfrac{T_s+T_m}{T(1)}+\dfrac{T_p}{T(1)}=$ $NP + P$ $= (1-P) + P$, 

>  onde $NP$ e $P$ são os percentuais de processamento não 
   paralelizável e paralelizável respectivamente. Por uma 
   questão de simplicificação, expressa-se o percentual não 
   paralelizável como $NP=1-P$.

>  Assim, pode-se expressar o tempo $T(n)$ como o tempo não paralelizável $(T_s + T_m)$ mais o paralelizável $(\dfrac{T_p}{n})$, ou seja:

4. $T(n) = T_s + T_m + \dfrac{T_p}{n} = T(1)\left[(1-P)+\dfrac{P}{n}\right]$.

>  O speedup $s$ passa a ser expresso como: 

5. $s = \dfrac{T(1)[(1-P)+P]}{T(1)\left[(1-P)+\dfrac{P}{n} \right]}=$ 
     $\dfrac{1}{(1-P)+\dfrac{P}{n}}=$ 
     $\dfrac{n}{n-(n-1)P}$.

>  Esta análise é conhecida como <b>argumento de Amdahl</b> ou 
   <b>lei de Amdahl</b> (AL-HAYANNI, 2020).

>  Para uma execução completamente serial $(P=0),$ o speedup é 1 e 
   para uma execução completamente paralelizável $(P=1),$ o speedup 
   é igual ao número de processos paralelos ($n$). Para valores 
   intermediários de $P$, percebe-se que o speedup tende para a 
   razão $1/(1-P)$ conforme $n$ aumenta. Este valor é ditado pela 
   porção não paralelizável do processo.

>  A figura 1 a seguir exemplifica o comportamento para o caso 
   hipotético de $n=10$. Na figura 2, observa-se, para diferentes 
   taxas de paralelismo, o comportamento do speedup em função do 
   número de processos paralelos.

***

> Figura 1.

 ![Figura 1.](https://github.com/lfolive/TupiXRaySimulator/assets/104803624/8af3512d-e270-4c61-988d-e4ebd36bf46a)

***

> Figura 2.

![Figura 2.](https://github.com/lfolive/TupiXRaySimulator/assets/104803624/60f9f0e7-d2b2-4d97-bd95-60a48c030208)

***

>  Se $n$ processos paralelos trocam mensagens entre si, tem-se 
   que cada processador consome $(n-1)T_m$ para encaminhar suas 
   mensagens. Por simplicidade, assume-se que o tempo é da ordem 
   de $nT_m$. Assim, a expressão do speedup será:

6. $s=\dfrac{T(1)}{T(n)} = \dfrac{S+M+P}{S+nM+\dfrac{P}{n}}$,

>  onde $S=T_s/T(1)$ é a fração serial, $M=T_m/T(1)$ é a fração 
   na comunicação de uma mensagem e $P=T_p/T(1)$ é a fração 
   paralelizável.

>  É perceptível que, com o aumento do número de processos 
   paralelos, o tempo para as trocas de mensagens aumenta 

   proporcionalmente. Para uma arquitetura de comunicação de 
   baixa performance, o tempo consumido na comunicação pode 
   tornar-se proibitivo e comprometer o ganho de processamento 
   com o aumento de processos paralelos, ou seja, a performance 
   deteriora-se-se.



