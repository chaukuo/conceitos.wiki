Há casos em que os a relação entre variáveis não pode ser explicada por uma reta de regressão linear, pois os dados estão bastante dispersos. Então, queremos delimitar a área onde iremos realizar a regressão, de modo a reduzir a variância, mas com algum aumento do viés. Ou seja, reduzimos a flexibilidade em troca de um maior viés, porém, no final, se resultar em um erro quadrado médio menor do que um modelo linear, por exemplo, é válido dentro do objetivo de se querem minimizar o erro.

Uma outra situação de aplicabilidade do Ridge e Lasso é quando o número de preditores é maior do que o número de dados. Em geral, em casos onde há grande variância, os modelos Ridge e Lasso tendem a desempenhar melhor (i.e, menor erro) do que o modelo linear. 

Uma outra vantagem do Ridge é computacional, na medida em que, em geral, a partir de um número p de preditoras, há 2p possibilidades, e o alfa permite reduzir o número de possibilidades.

No modelo linear, o que queremos minimizar é a soma do quadrado dos resíduos (RSS). No modelo Ridge, também se quer minimizar o RSS, porém, a diferença em comparação ao modelo linear é que, ao RSS, é adicionado um fator de penalização alfa λ (shrinkage penalty) a cada coeficiente do modelo (exceto o intercepto), conforme a equação abaixo. Por definição, quando o alfa é igual a zero, então não há penalização, e o RSS Ridge é igual ao do modelo linear.

Um problema do Ridge é que ele utiliza todas as preditoras p existentes em uma base de dados. Se raramente o método vai trazer alfa igual a zero, isto é, eliminar preditoras que podem não ser úteis na interpretação da variável independente, então pode haver uma certa complexidade no modelo final, dado que todas as variáveis terão alguma explanação, sendo que, na realidade, poderia ser o caso de que somente algumas poucas fossem necessárias.
Sob esta ótica, o modelo Lasso é mais recomendado, em que a única diferença em comparação ao Ridge é que o alfa é multiplicado pelo módulo do coeficiente beta.

Ao se utilizar deste artifício, isto é, de utilizar o módulo, o método Lasso acaba forçando alguns betas a serem igual a zero, contribuindo desta forma para a seleção de variáveis ou preditoras.
