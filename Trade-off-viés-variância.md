Quando se trata de modelos estatísticos de previsão e modelos supervisionados (para cada observação de uma preditora, há uma resposta y associada, assim como uma tag ou label), um conceito fundamental a ser sempre considerado é o de trade-off entre viés e variância do erro quadrado médio, dada pela equação: 

E[(Y−^g(X))2]=∫(Viés2[^g(x)] + Var[^g(x)])dFX(x)+σ2

Erro do modelo = Viés do modelo + Variância do modelo + Variância do erro

O viés é a diferença entre o valor médio predito pelo modelo estatístico e os valores observados de uma base de dados. Os modelos lineares tendem a possuírem bastante viés, porém, são pouco flexíveis, e acabam possuindo baixo desempenho preditivo para problemas complexos. Assim, em problemas não-lineares, tende a ser pouco recomendado.

Modelos preditivos com baixo viés indicam poucas premissas acerca a função-alvo (target function). Dentro deste modelos, encontram-se os algoritmos como árvores de decisão, KNN (K Nearest Neighors) e Support Vector Machines (SVM).Já modelos como o Linear e o Logístico possuem maior viés.
Se um modelo estatístico de previsão possui poucos preditores, pode ser por demais simplificado e levar a um maior viés do modelo. Por outro lado, se houver muitos preditores ou parâmetros, há maior variância e menor viés. 

A variância é o quanto o estimativa da função-alvo muda ao se utilizar de uma diferente amostra de treino. Idealmente, uma estimativa não deve sofrer grandes mudanças quando aplicamos o modelo a uma nova amostra.

Portanto, o que se deseja é ter um balanço entre viés e variância, sem incorrer em overfitting ou underfitting. O objetivo maior de qualquer algoritmo de machine learning supervisionado é o de minimizar o viés e a variância ao mesmo tempo.

Uma metodologia para avaliar esse balanço entre viés e variância é minimizando o erro quadrado médio de um modelo.
