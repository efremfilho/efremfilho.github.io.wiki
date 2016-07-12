# Premissas para jogos

Entender o conceito e a aplicação da Teoria dos jogos é simples, por exemplo, aplicado ao [contexto que vivemos](http://super.abril.com.br/blogs/crash/oasodebrecht/). Como todos os modelos matemáticos para soluções de problemas, parte-se de um conjunto de premissas que determinam se abstração se faz útil ou não.

* Situação de interação estratégica - Os participantes reconhecem que há interdependência mútua das decisões das partes (interdependência recíproca). 

* Quantidade de iterações de escolhas - Alguns jogos há apenas uma interação (entre os agentes e que precisam tomar uma decisão). Em outros casos há mais de uma no tempo, como também há decisões estruturadas e que ocorrem em fases bem definidas e até mesmo onde um agente detem mais informações sobre as decisões dos outro agentes.

* Modelo formal - É necessário seguir um modelo formal com etapas e técnicas bem defindas para se usar a Teoria dos Jogos.

* Interações - Que dizer que a ação de um agente, impacta no(s) outro(s) agente(s).

* Agentes - Indivíduos, Organizações e qualquer entidade com capacidade de decisão a qual afetará os demais agentes no sistema. É importante conhecer as heurísticas  apresentadas por [Herbert Gintis](https://en.wikipedia.org/wiki/Herbert_Gintis) para um **agente racional**:
    - Aplica lógica e as premissão dadas para chegar as conclusões;
    - Considera apenas premissas justificadas por argumentos racionais; e
    - Usa evidências empíricas com imparcialidade ao julgar afirmações sobre os fatos concretos.

* Racionalidade - Supõe-se que os agentes se comportaram racionalmente, o que quer dizer que aplicarão as melhores decisões para os seus objetivos, ou seja, sem decisões impulsivas e imprevisíveis (pelo menos para o próprio agente). Outra forma de ver é os agentes são coerentes entre os seus meios e os fins (para alcançar o seu objetivo). [Ken Binmore](https://en.wikipedia.org/wiki/Kenneth_Binmore) apresenta algumas heurísticas para racionalidade:
    - O jogo é relativamente simples (ou a representação da realidade modelada como jogo);
    - Os jogadores já são acostumados com o jogo (jogaram outras vezes) e tiveram a possibilidade aprender aspossbilidades por tentativa e erro;
    - Os incentivos para jogar bem (racionalmente) são adequados.


* Comportamento estratégico - comportamento definido e seguido anteriormente a sequência de ações (e decisões).

* Tipo de jogos - universo de jogos - (jogos de azar + jogos de habilidades). Exemplos: Montadora de automóveis decidindo sobre preço de um novo carro; Um país membro da OPEP decidindo se aceita ou não o direcionamento dado pela OPEP; e uma empresa petroquímica decidindo se abre ou não uma fábrica em um local onde há competidores e ela ainda não possui presença.

* Dados sobre o jogo - Os jogadores (agentes) e as estratégias de interação são conhecidos.

* Relação de preferência - Há a necessidade de se ter uma relação entre as opções e estas **não precisam estar na mesma dimensão**. Diferentemente de uma relação matemática com números reais, aqui se tem uma preferência, ≿ (ao menos tão bom quanto), ≻ (preferência estrita), ~ (relação de indiferença). Além disso, a racionalidade (**preferências ordinais**) exige que:
    - As relações dentro de um conjuto de escolhas possíveis seja **completa**, ou seja, sabe-se a relação de preferência entre qualquer um das opções; e
    - As relações são **transitivas**, ou seja, *x*≿*y* e *y*≿*z*, logo *x*≿*z*, pois não se permite irracionalidade.

* Contexto social e cultural - É necessário pressupor que o contexto sociocultural é adequado asuposição de racionalidade. Se o contexto inserido não for adequado, a analogia da Teoria dos Jogos se torna menos atraente. Além disso, o ambiente é relativamente **estavel**, ou seja, as possibilidades não mudam com frequência.

# O que é teoria dos jogos?

Definas as premissas, temos que a Teoria dos Jogos auxlia a compreende *teoricamente* o processo de decisão de agentes que interagem, a partir de uma lógica da situação na qual se tem a percepção de uma interação. Outra forma de ver, é que a Teoria dos Jogos permite, através da exploração da interação dos agentes, a análise do raciocínio estratégico, o qual pode contrariar à intuição. Sendo mais objetivo (e usando das premissas):

> A Teoria dos Jogos se aplica a situações envolvendo interações entre agentes racionais, os quais se comportam estrategicamente e podem ser analisadas formalmente com os modelos e algoritmos da teoria.

# Tipos de jogos

## Simétricos e assimétricos

> Um jogo simétrico é aquele no qual os pagamentos para os jogadores em uma estratégia particular dependem somente da estratégia escolhida, e não de quem está jogando. Se as identidades dos jogadores puderem ser trocadas sem alterar os pagamentos obtidos pela aplicação das suas estratégias, então este é um jogo simétrico. Muitos dos jogos 2×2 comumente estudados são simétricos. As representações padrões do Jogo da Galinha, do Dilema do prisioneiro, e da caça ao veado são todos jogos simétricos. Certos acadêmicos estudam variações assimétricas destes jogos, contudo, a maioria dos pagamentos deste jogos são simétricos.

> Os jogos assimétricos mais comuns são jogos onde existem grupos de estratégias diferentes para cada jogador. Por exemplo, o jogo do ultimato e seu similar, o jogo do ditador tem estratégias diferentes para ambos os jogadores. É possível, contudo, para jogos que tenham estratégicas idênticas para ambos os jogadores, que ainda assim sejam assimétricos. [Wikipedia](https://pt.wikipedia.org/wiki/Teoria_dos_jogos#Sim.C3.A9tricos_e_assim.C3.A9tricos) 

## Soma zero e soma diferente zero

> No jogo de soma-zero o benefício total para todos os jogadores, para cada combinação de estratégias, sempre somam zero (ou falando mais informalmente, um jogador só lucra com base no prejuízo de outro). O Poker exemplifica um jogo de soma zero (ignorando possíveis vantagens da mesa), porque o vencedor recebe exatamente a soma das perdas de seus oponentes. A maioria dos jogos clássicos de tabuleiro é de soma zero, incluindo o Go e o Xadrez.

> Muitos dos jogos estudados pelos pesquisadores da teoria dos jogos (incluindo o famoso Dilema do prisioneiro) são jogos de soma diferente de zero, porque algumas saídas têm resultados combinados maior ou menor que zero. Informalmente, em jogos de soma diferente de zero, o ganho de um dos jogadores não necessariamente corresponde à perda dos outros.

> É possível transformar qualquer jogo em um jogo de soma zero pela adição de jogadores espúrios (frequentemente chamados de o tabuleiro), para o qual as perdas compensam o total alcançado pelos vencedores. [Wikipedia](https://pt.wikipedia.org/wiki/Teoria_dos_jogos#Soma_zero_e_soma_diferente_zero)

## Simultâneos e sequencial

> 	Jogos simultâneos são jogos onde ambos os jogadores movem-se simultaneamente, ou se eles não se movem simultaneamente, ao menos os jogadores desconhecem previamente as ações de seus adversários (tornando-os efetivamente simultâneos). Jogos sequenciais (ou dinâmicos) são jogos onde o próximo jogador tem conhecimento da jogada de seu antecessor. Isto não necessita ser conhecimento perfeito a cerca de cada ação do jogador antecessor; ele necessita de muito pouca informação. Por exemplo, um jogador deve saber que o jogador anterior não pode realizar uma ação em particular, enquanto ele não sabe quais das outras ações disponíveis o primeiro jogador ira realmente realizar.

> A diferença entre jogos simultâneos e sequenciais é capturada nas diferentes representações discutidas acima. Forma normal é usada para representar jogos simultâneos, e a forma extensiva é usada para representar jogos sequenciais. [Wikipedia](https://pt.wikipedia.org/wiki/Teoria_dos_jogos#Simult.C3.A2neos_e_sequencial)

## Informação perfeita e informação imperfeita

> Um importante subconjunto dos jogos sequenciais consiste dos jogos de informação perfeita. Um jogo é de informação perfeita se todos os jogadores conhecem os movimentos prévios feitos por todos os outros jogadores. Portanto, somente jogos sequenciais podem ser jogos de informação perfeita, uma vez que nos jogos simultâneos nenhum jogador conhece a ação do outro. A maioria dos jogos estudados na teoria dos jogos são de informação imperfeita, embora alguns jogos interessantes sejam de informação perfeita, incluindo o jogo centipede. Muitos dos jogos populares são jogos de informação perfeita incluindo xadrez, go e mancala.

> Informação perfeita é frequentemente confundida com informação completa, que é um conceito similar. Informação completa requer que cada jogador conheça as estratégias e pagamentos dos outros jogadores, mas não necessariamente suas ações. [Wikipedia](https://pt.wikipedia.org/wiki/Teoria_dos_jogos#Informa.C3.A7.C3.A3o_perfeita_e_informa.C3.A7.C3.A3o_imperfeita)

## Jogos infinitamente longos

> Por razões óbvias, jogos como estudados por economista e jogadores no mundo real geralmente terminam em um número finito de movimentos. Matemáticos puros não estão restritos a isto, e na teoria de conjuntos em particular estudam jogos que se prolongam por um número infinito de movimentos, com os vencedores (ou prêmios) não são conhecidos até após todos estes movimentos tenham sido completados.

> O foco da atenção é usualmente não tanto qual o melhor caminho para o jogador em tal jogo, mas simplesmente se um ou outro jogador tem uma estratégia vencedora. (Isto pode ser provado, usando o axioma da escolha, que há jogos— mesmo com informação perfeita, e onde as únicas saídas são vencedor ou perdedor— para o qual nenhum jogador tem uma estratégia vencedora.) A existências de tais estratégias, para jogos projetados especificamente para este fim, tem consequências importantes na teoria descritiva dos conjuntos. [Wikipedia](https://pt.wikipedia.org/wiki/Teoria_dos_jogos#Jogos_infinitamente_longos)

# (Alguns) Jogos

## O Ultimato

> O jogo do ultimato (em inglês: Ultimatum game) é uma das aplicações práticas para se estudar a teoria dos jogos.

> Em resumo, o jogo do ultimato ocorre da seguinte maneira: A banca concede um prêmio a uma pessoa, o líder, que deverá dividi-lo com uma segunda pessoa, o receptor, oferecendo-lhe uma oferta. Porém se o receptor recusar essa oferta, a banca não pagará nada a nenhum dos dois.

> O jogo do ditador é uma variação do jogo do ultimato.[Wikipedia](https://pt.wikipedia.org/wiki/Jogo_do_ultimato)

[Exemplo](https://www.youtube.com/watch?v=YXfEv-xEWtE)

## Dilema do prisioneiro

> O dilema do prisioneiro é um problema da teoria dos jogos e um exemplo claro, mas atípico, de um problema de soma não nula. Neste problema, como em outros muitos, supõe-se que cada jogador, de modo independente, quer aumentar ao máximo a sua própria vantagem sem lhe importar o resultado do outro jogador.

> As técnicas de análise da teoria de jogos padrão - como, por exemplo, determinar o equilíbrio de Nash - podem levar cada jogador a escolher trair o outro, mas curiosamente ambos os jogadores obteriam um resultado melhor se colaborassem. Infelizmente (para os prisioneiros), cada jogador é incentivado individualmente para defraudar o outro, mesmo após lhe ter prometido colaborar. Este é o ponto-chave do dilema.[Wikipedia](https://pt.wikipedia.org/wiki/Dilema_do_prisioneiro)

[Exemplo](https://www.youtube.com/watch?v=4ByCjdOJwvw)

## Equilibrio de Nash (Estratégia)

> O equilíbrio de Nash representa uma situação em que, em um jogo envolvendo dois ou mais jogadores, nenhum jogador tem a ganhar mudando sua estratégia unilateralmente.

> Para melhor compreender esta definição, suponha que há um jogo com n participantes. No decorrer deste jogo, cada um dos n participantes seleciona sua melhor estratégia, ou seja, aquela que lhe traz o maior benefício. Então, se cada jogador chegar à conclusão que ele não tem como melhorar sua estratégia dadas as estratégias escolhidas pelos seus n-1 adversários (estratégias dos adversários não podem ser alteradas), então as estratégias escolhidas pelos participantes deste jogo definem um "equilíbrio de Nash". [Wikipedia](https://pt.wikipedia.org/wiki/Equil%C3%ADbrio_de_Nash)

[Exemplo](https://www.youtube.com/watch?v=IC7I2rWaLqk)


***

# Vamos Jogar