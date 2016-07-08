# Estatística
## Definição

> A estatística emprega métodos para: coleta, organização, descrição,análise e interpretação de dados para a tomada de decisão em ambientes de incertezas e variações.

Sua origem se dá pela necessidade dos governos saberem o censo. E hoje? Praticamente tudo, desde esportes (estatísticas de gol, performance do atleta, do time, etc) a economia (indicadores econômicos), sem esquecer em tecnologia (tráfego de rede, estatísticas de processamento, armazenamento, etc).

É importante entender que Estatística é a disciplina e estatísticas são os números caculados. Estatística se divide em duas áreas:
* Descritiva - Serve para descrever a população e amostra apresentando uma fotografia dos dados até ou naquele momento.
* Inferêncial - Serve para estimar e generalizar padrões para toda a população.

Além da Estatística, existe a **Probabilidade** que trata de aleatoriedade e da incerteza sobre os dados, tratado em separado.

## Conceitos

* População - Todos os indivíduos que queremos abranger (Censo - se as estatísticas são sobre toda população).
* Amostra - subconjunto de indivídos que usaremos para as análises (Amostragem - se as estatísticas são sobre a amostra).
* Parâmetro - Variáveis que iremos trabalhar.
* Estatística - valor para o parâmetro.
* Tabelas - organização dos dados usados em forma tabular.
* Séries - Dados organizados respeitando, de forma tabular, e que respeitem uma ordem (pro exemplo, tempo).

Além destas é bom entender que existem dados discretos e contínuos e cada um tem a sua próprio forma de realizar cálculos. Muitas vezes simplificamos os contínuos para discreto para podermos usar das análises discretas. 

## [Processo estatístico](https://drive.google.com/open?id=0B_GxpPdQDj4pQ1B2a245U1BMRjg) (para Descritiva)

* Definição do problema
* Planejamento da pesquisa
* Coleta de dados
* Apuração dos dados
* Apresentação dos dados (se for em [gráfico](https://drive.google.com/open?id=0B_GxpPdQDj4pOXhpNFBqTkZicG8))
* Análise e interpretação dos dados

## [Processo estatístico](https://pt.khanacademy.org/math/probability/statistics-inferential) (para Inferêncial)

* Selecionar a amostra
* Determinar o(s) parâmetro(s)
* Definir as hipóteses
* Definir os testes de hipóteses
* Obter dados
* Analisar e decidir

## Medidas
* Medidas de tendência central - incluem média,mediana e moda. 
* Medidas de variabilidade - incluem desvio padrão,variância, o valor máximo e mínimo, obliquidade e curtose.

# Probabilidade

## Definição

> [Probabilidade de frequência ou probabilidade aleatória](https://pt.wikipedia.org/wiki/Probabilidade#Conceitos_de_probabilidade), que representa uma série de eventos futuros cuja ocorrência é definida por alguns fenômenos físicos aleatórios. Este conceito pode ser dividido em fenômenos físicos que são previsíveis através de informação suficiente e fenômenos que são essencialmente imprevisíveis. Um exemplo para o primeiro tipo é uma roleta, e um exemplo para o segundo tipo é um decaimento radioativo.

## Conceitos

Para se ter um problema de probabilidade, precisa-se saber que:
* Os possíveis resultados são conhecidos.
* O resultado não :)
* O experimento pode ser repetido.
* Há uma regularidade (padrão), apesar de ser um [**experimento aleatório**](https://pt.wikipedia.org/wiki/Experimento_aleat%C3%B3rio)

Os conceitos básicos:
* Espaço amostral (S)
* Evento (E)
* Probabilidade (P(E))
* Evento complementar (Ē)

Algumas características dos eventos que vale ressaltar:
* Eventos equiprováveis - todos os eventos possuem a mesma probabilidade de acontece.
* Eventos mutuamente excludentes - Se um ocorre, o outro não ocorre.  
* União dos Eventos - a área total dos eventos que participam da união.
* Interseção dos eventos - a área que os dois eventos se sobrepõem.

E temos alguns [axiomas](https://pt.wikipedia.org/wiki/Probabilidade_de_Axiomas)
* P(Ø) = 0
* P(Ω) = 1
* P(Ē) = 1 - P(E)
* P(E∪F) = P(E) + P(F) - P(E∩F), e para eventos mutuamente excludentes, a interseção é igual a 0.

## Teoria da contagem

As vezes, em sistemas mais complexos,é difícil contar as possibilidades de resultados "no braço" e temos que usar de artifícios da [teoria da contagem](http://www.infoescola.com/matematica/principio-fundamental-da-contagem/). Os que vale ressaltar - e podem ser encontrados [aqui](http://www.infoescola.com/matematica/analise-combinatoria/):

* Combinação - Não importa a ordem, mas a quantidade de elementos e as possíveis combinações. Exemplo, 10 pessoas para 3 vagas -> 10!/(3!(10-3)!).

* Arranjo - Importa a ordem, a quantidade de elementos e as possíveis combinações. Exemplo, 10 pessoas para três cargos: presidente, vice-presidente e secretário geral -> 10!/(10!-3!).

## [Probabilidade condicional](https://www.youtube.com/watch?v=Jt-iO0VeBY4)

Trata-se de conseguir calcular uma probabilidade de um evento, dado que outro evento aconteceu (normalmente tratado como evidência). para entender, devemos compreender dois conceitos:

* [Eventos independentes](https://www.youtube.com/watch?v=GUdnxoeL_fA) - Quer dizer que um evento não interfere na ocorrência do outro. Ou seja, a P(B|A) = P(B), pois um não depende do outro.

* [Teorema do produto](https://www.youtube.com/watch?v=UQf9Gcqus7I) - Temos que a probabilidade de P(A|B) = P(A∩B)/P(B) e se reorganizamors a função, temos que P(A∩B) = P(B)\*P(A|B). Caso A e B sejam independentes, logo a P(A|B) é igual a P(A). Assim, temos como teorema do produto - P(A∩B) = P(A)\*P(B).

## [Teorema de Bayes](https://www.youtube.com/watch?v=fYqeu1ckHv4)

O Teorema de Bayes se demonstra necessão quando a gente não sabe a probabilidade de B, porém temos evidências (probabilidade *a priori*) de outro evento conhecido, relacionado com B e sabemos a probabilidade condicional de cada ocorreência em relação a B. Logo podemos dizer que: P(B) = ƩP(A\[*i*\])\*P(B|A\[*i*\]), no qual o índice é varia de 1 a *n*, cobrindo todo o espaço amostral. 

#Exercícios

[Estatística](http://www.est.unb.br/index.php?option=com_content&view=article&id=134%3Aexercicios-gabaritos-e-textos-estatistica&catid=21%3Adisciplinas&Itemid=53) (até a lista 4 e nesta têm exercícios de probabilidade).

[Probabilidade](http://www.solar.unifei.edu.br/pdf/pre401-mmo01/GAB_L05_PRE401-MMO-01.pdf) e [arquivos complementares](http://www.solar.unifei.edu.br/pre401-mmo01_2011.html) (lista 5).

[Teorema der Bayes](http://www.ime.unicamp.br/~veronica/Coordenadas1s/aula3pr.pdf) ou [aqui](https://drive.google.com/open?id=0B_GxpPdQDj4pRXlNaDEyUXc1Ykk) e o complemento para o exemplo 3, está [aqui](http://www.ime.unicamp.br/~veronica/Coordenadas1s/aula1pr.pdf) no slide 10 em diante

# Referências

\[1\] [Fundamentos Estatísticos e Distribuição de Probabilidades](https://www.youtube.com/playlist?list=PLxI8Can9yAHfGeWW2TS_o4bAueT_ySiqG)

\[2\] [Estatística Descritiva](https://pt.wikipedia.org/wiki/Estat%C3%ADstica_descritiva)

\[3\] [Inferência estatística](https://pt.khanacademy.org/math/probability/statistics-inferential)

\[4\] [Probabilidade](https://pt.wikipedia.org/wiki/Probabilidade)

\[5\] [Axiomas](https://pt.wikipedia.org/wiki/Probabilidade_de_Axiomas)

\[6\] [Teoream de Bayes](https://www.youtube.com/watch?v=6HCJn4I8FF4)