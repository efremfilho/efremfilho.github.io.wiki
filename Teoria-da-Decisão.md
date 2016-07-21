Na Teoria da decisão o que vimos em aula é comumente chama de **Análise de Decisão**. Principalmente os modelos simples de visam otimizar mais de um objetivo simultaneamente, como também os fatores de risco e incerteza. 

> Um fator que pode complicar bastante a solução de um problema de pesquisa operacional é a incerteza. Grande parte das decisões são tomadas baseando-se em algum tipo de previsão. Mesmo em casos nos quais não sejam necessárias previsões, outro fator complicador é a insuficiência de informações. Desta forma, torna-se importante uma análise do grau de incerteza existente no processo de decisão. [Lisboa, E.](http://www.ericolisboa.eng.br/cursos/apostilas/po/cap9.pdf)

> A Análise / Teoria da Decisão representa uma abordagem geral a problemas decisórios, oferecendo um conjunto de conceitos e técnicas para apoiar o decisor a enfrentar problemas de decisão, mais ou menos complexos. Visa a tomada de decisões racionais e consistentes, nomeadamente em condições de aleatoriedade ou incerteza.

> Modelos do processo de decisão que disponibilizem informação podem ser de grande utilidade. Dois modelos comuns são as matrizes de decisão e as árvores de decisão. [Referência aqui](https://web.fe.up.pt/~mac/ensino/docs/IO19992000/IO19992000T_decisao.pdf)

# Tipos de análises

Podem ser encontrados os exemplos, [aqui](https://drive.google.com/drive/u/0/folders/0B_GxpPdQDj4pbXRVRUVlYXlnSUk)

## Maximax (otimista)

Como o próprio nome já diz, é quando quero maximizar os maior resultado. Trata-se do otimista, pois considera o melhor cenário sem se preocupar muito com o risco.

## Maximin (pessimista)

Trata-se de avaliar o pior resultado possível para cada alternativa e depois tentar maximizar o resultado, mesmo considerando os piores resultados.

## Minimax regret 

Também conhecido como critério de Savage visa escolher o o menor dos maiores arrependimentos possíveis. 

## EV (Valor Esperado)

Além de considerar as alternativas e as saídas *outcomes*, também considera e balanceia as alternativas pela probabilidade de a saída acontecer. Além do valor esperado, há o valor esperado da informação perfeita, ou seja, comparar os possíveis melhores resultados em cada saída - balanceado pela probablidade da saída acontecer - e deste valor esperado com informação perfeita se subtrai o valor esperado. Isso ocorre para se fazer o cálculo de se vale gastar mais recursos para comprar mas informações - que não serão perfeitas, mas que são informações que reduzem os riscos (por um custo).

# Referências

\[1\] [Risco e Incerteza](http://www.ericolisboa.eng.br/cursos/apostilas/po/cap9.pdf)

\[2\] [Tradução automática do Kaplan](https://translate.google.com.br/translate?sl=auto&tl=pt&js=y&prev=_t&hl=en&ie=UTF-8&u=http%3A%2F%2Fkfknowledgebank.kaplan.co.uk%2FKFKB%2FWiki%2520Pages%2FMaximax%2C%2520maximin%2520and%2520minimax%2520regret.aspx&edit-text=)

\[3\] [Tradução automática do Kaplan para valor esperado](https://translate.google.com.br/translate?sl=auto&tl=pt&js=y&prev=_t&hl=en&ie=UTF-8&u=http%3A%2F%2Fkfknowledgebank.kaplan.co.uk%2FKFKB%2FWiki%2520Pages%2FMaximax%2C%2520maximin%2520and%2520minimax%2520regret.aspx&edit-text=)

\[4\] [Resumo com valor esperado e com valor esperado com informação perfeita](https://web.fe.up.pt/~mac/ensino/docs/IO19992000/IO19992000T_decisao.pdf)