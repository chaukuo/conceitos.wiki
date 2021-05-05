Deve-se salientar que a diferença em comparação à Floresta Aleatória é de que o AdaBoost ou Boosting: 

(i)	contempla árvores de somente um nó em duas folhas (cada árvore esta chamadas de stump, ou weak learners)
(ii)	cada árvore pode utilizar somente uma variável para fazer a decisão
(iii)	cada stump tem mais a dizer do que no caso da Floresta Aleatória, além de controlar a complexidade
(iv)	é um modelo que aprende lentamente, evitando, deste modo, que haja overfit (mas não que sempre evite)
(v)	não envolve boostrap, i.e, a reposição dos valores de volta na amostra treino
(vi)	enquanto cada árvore na Floresta Aleatória é independente uma da outra, isto não acontece com AdaBoost
(vii)	são utilizados os resíduos para chegar ao resultado, e não a variável dependente. Em outras palavras, o erro que se incorre em uma árvore vai influenciar o resultado da próxima árvore
(viii)	possui um parâmetro de encolhimento lâmbda que controla a taxa com a qual método aprende. Como via de regra, escolhem-se os valores 0.01 ou 0.01, e a escolha depende do problema

Para se calcular o erro quadrado médio via AdaBoost, o primeiro passo é atribuir um peso para cada dado da amostra treino, que será construída via validação cruzada. O AdaBoost estipula que, neste início, todas as informações possuem um mesmo peso. Ou seja, a divisão do número de observações pelo total.

O segundo passo é escolher uma variável independente para iniciar a primeira árvore, separar em duas folhas, uma de não ocorreu a variável e outra em que ocorreu a variável. Em seguida, para cada folha, somam-se a quantidade de dados que foram corretas para aquela folha e quantas foram classificadas como certas. Realiza-se o mesmo procedimento para a outra folha e, finalmente, soma-se a quantidade de erros, ou, em notação matemática, 

(1) errm = ∑15i=1wiI(yi≠G1(x)).

A soma dos erros vai ser utilizada para calcular o parâmetro alfa (αm), mediante a seguinte equação:

(2)  αm=log((1−errm)/errm)

Por fim, o alfa obtido será utilizado para calcular um peso. Este peso será a penalização por erra e, portanto, deve ser um valor maior do que o peso das observações corretas. 

Para se encontrar o peso, a fórmula a ser utilizada é:

(3)wi←wi⋅exp{αm⋅I(yi≠Gm(x))}

isto é, o peso inicial daquela observação, multiplicada pelo exponencial do alfa obtido em (2).
Para os casos em que as respostas foram corretas, a fórmula (3) se altera para:

(4) w2←w1⋅exp{0}=w1

Ao fim do processo , obtém-se  previsão mediante os erros ponderados das árvores e acordo com o peso alfa.

