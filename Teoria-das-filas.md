# Definição

## O que é uma fila?

> A fila é uma forma de pessoas organizarem-se na espera de algum serviço ou bem. Numa fila, o primeiro a chegar é o primeiro a ser atendido. [Wikipedia](https://pt.wikipedia.org/wiki/Fila)

## E a teoria das filas?

> A teoria da filas é um ramo da probabilidade que estuda a formação de filas, através de análises matemáticas precisas e propriedades mensuráveis das filas. Ela provê modelos para demonstrar previamente o comportamento de um sistema que ofereça serviços cuja demanda cresce aleatoriamente, tornando possível dimensioná-lo de forma a satisfazer os clientes e ser viável economicamente para o provedor do serviço, evitando desperdícios e gargalos. [Wikipedia](https://pt.wikipedia.org/wiki/Teoria_das_filas) 

# Mas antes... é importante entender

Para entender a teoria das filas, precisa-se entender o alguns conceitos de probabilidade não apresentados [anteriormente](https://github.com/efremfilho/efremfilho.github.io/wiki/Estatística-e-Probabilidade).

## Variável Aleatória

> Uma variável aleatória é uma variável quantitativa, cujo resultado (valor) depende de fatores aleatórios. Matematicamente, variável aleatória é uma função que associa elementos de um espaço amostral a valores numéricos, ou seja, *X*:Ω->**R**...Ainda em termos formais, podemos conceituar Variável aleatória como uma função que associa a todo evento pertencente a uma partição do espaço amostral Ω um único número real [Wikipédia](https://pt.wikipedia.org/wiki/Vari%C3%A1vel_aleat%C3%B3ria)

![Variável Aleatória](https://upload.wikimedia.org/wikipedia/commons/b/b9/Exemplofuncao.png)

Com isso, temos que a **função de probabilidade** é F(x) = P\[X=x\]. E se quisermos a **função de probabilidade acumuluda**, P\[X<=x\].  

## Processo Estocático

> Processo estocástico é uma coleção de variáveis aleatórias que, em geral, são utilizadas  para estudar a evolução de fenômenos (ou sistemas) que são observados ao longo do tempo. Assim, ao invés de descrevermos o sistema através de equações determinísticas (como, equações diferenciais ordinárias), que dado uma condição inicial, conhecemos toda a evolução do sistema, vamos utilizar processos estocásticos, para o qual, dado uma condição inicial, ainda temos diversas trajetórias possíveis para a evolução do sistema. [Portal Action](http://www.portalaction.com.br/processo-estocastico)

# Conceitos básicos e Processos de chegada e atendimento

[Elementos de uma fila](https://drive.google.com/open?id=0B_GxpPdQDj4pMXFzMTdsTGZjODA)

* População - Toda a população de prováveis clientes
* Clientes - Entidades dentro do sistema (de fila)
* Fila - Formado pelos Clientes que estão no sistema, mas não estão em atendimento
* Atendimento - Quando o cliente está sendo atendido pelo servidor
* Servidor - Entidade que processa o cliente e o retira do sistema após o atendimento

## Processo de chegada

Trata-se do processo de quando a população se transforma em cliente e possui duas medidas e uma FDP:

* taxa média de chegada (ƛ)
* tempo médio entre as chegadas
* distribuição de probabilidade a qual essas chegadas está sujeita

## Processo de atendimento

Trata-se do processo de quando os clientes são atendidos (processados) e saem do sistema e possui três medidas e uma FDP:

* número de servidores no sistema
* ritmo médio de atendimento (µ)
* tempo médio de atendimento
* distribuição de probabilidade a qual o atendimento está sujeito

## Processo de Poisson

> A distribuição de Poisson aparece em vários problemas físicos, com a seguinte formulação: considerando uma data inicial (t = 0), seja N(t) o número de eventos que ocorrem até uma certa data t. Por exemplo, N(t) pode ser um modelo para o número de impactos de asteróides maiores que um certo tamanho desde uma certa data de referência...Uma aproximação que pode ser considerada é que a probabilidade de acontecer um evento em qualquer intervalo não depende (no sentido de independência estatística) da probabilidade de acontecer em qualquer outro intervalo disjunto.[Wikipeida](https://pt.wikipedia.org/wiki/Distribui%C3%A7%C3%A3o_de_Poisson#Processo_de_Poisson)

## Distribuição Exponencial (Negativa)

O processo de Poisson está relacionado a ritmos, já a **distribuição exponencial negativa** está relacionada a intervalos. Logo, quando uma acontece, a outra acontece e há uma relação direta entre elas para o processo de chegadas.

## Conceitos básicos (*continuação*)

* Balanceamento -  µ < ƛ
* Taxa de utilização (do servidor) = *p* = ƛ / (*c* \* µ) , onde *c* é a quantidade de servidor(es)
* Ciclo - População / ƛ

Um resumo pode ser encontrado [aqui](https://drive.google.com/open?id=0B_GxpPdQDj4pR25zVHhCQllPeXM)

# Modelos de fila

Vamos estudar alguns modelos de filas, uma apresentação mais extensa pode ser encontrada [aqui](http://www.deinf.ufma.br/~mario/grad/filas/TeoriaFilas_Cajado.pdf). Para isso é importante entender a notação de Kendall:
> As seis características apresentadas acima descrevem um sistema de filas. Para simplificar, utiliza-se a notação de Kendall, proposta em 1953, composta por uma série de símbolos da seguinte forma: **A/S/m/K/N/Q**, em que:

> A: Distribuição dos tempos entre as chegadas (Processo de chegada)

> S: Distribuição dos tempos de serviço

> m: Número de servidores

> K: Capacidade do sistema

> N: Tamanho da população

> Q: Disciplina de atendimento

* M/M/1

* M/M/c

* Erlang

# Execícios

* [Primeira explicação](https://www.youtube.com/watch?v=9XxTMe5iHwo)

* [Exercícios](http://www.pucrs.br/famat/viali/graduacao/producao/po_2/material/exercicios/filas/exercicios_filas.htm)

# Referências

\[1\] [Distribuição de probabilidades](http://www.cin.ufpe.br/~rmcrs/ESAP/arquivos/cap0304VA.pdf)

\[2\] [Teoria das filas- vídeo](https://www.youtube.com/watch?v=ybZe4spMFfk)

\[3\] [Apresentação Teoria das filas](http://www.lee.eng.uerj.br/~gil/filas/Filas.pdf)

\[4\] [Introdução a Teoria das filas - Coloqui SBM](http://www.sbm.org.br/docs/coloquios/CO-2.06.pdf)

\[5\] [Processo de Poisson](https://pt.khanacademy.org/math/probability/random-variables-topic/poisson-process/v/poisson-process-1)

\[6\] [M/M/1](https://www.youtube.com/watch?v=9XxTMe5iHwo)