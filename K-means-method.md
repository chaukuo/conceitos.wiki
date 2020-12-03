Welcome to the conceitos wiki!

In clustering method, a dissimilarity (difference) measure, e.g, euclidean distantce, to find similarities.  

Clustering is an unsupervised learning technique. It is the task of grouping together a set of objects in a way that objects in the same cluster are more similar to each other than to objects in other clusters. Clustering is mainly used for exploratory data mining. It is used in many fields such as machine learning, pattern recognition, image analysis, information retrieval, bio-informatics, data compression, and computer graphics

K-means is a cluster method analysis that does groups observations by minimizing Euclidean distances between them. "_Euclidean distances are analagous to measuring the hypotenuse of a triangle, where the differences between two observations on two variables (x and y) are plugged into the Pythagorean equation to solve for the shortest distance between the two points (length of the hypotenuse)_".  (Public Health, Columbia University). K-means by default aims to minimize within-group sum of squared error as measured by Euclidean distances. The basic idea behind k-means clustering consists of defining clusters so that the total intra-cluster variation (known as total within-cluster variation) is minimized

K-means clustering is the most commonly used unsupervised machine learning algorithm for dividing a given dataset into k clusters. Here, k represents the number of clusters and must be provided by the user

"_K-means clustering requires all variables to be continuous. K-means clustering also requires a priori specification of the number of clusters, k. Though this can be done empirically with the data (using a screeplot to graph within-group SSE against each cluster solution), the decision should be driven by theory, and improper choices can lead to erroneous clusters_"

"_At the minimum, all cluster centres are at the mean of their Voronoi sets (the set of data points which are nearest to the cluster centre)_"

According to Tiago Mendonça, K-means cluster method can be used to: (i) customer segmentation, (ii) outlier detection, (iii) search engine and (iv) image segmentation.

How K means is calculated

The first step is to assign a number for a center, called k. Thus, if a k = 2 is choosen, then the next step is to group data points in a manner that, in the end, we will end up with 2 clusters, i.e, red and green, balls and triangles or papers and scissors. But how the data is aggregated as to become a group, using K-means method?

For each datapoint an average is calculated 

Many techniques exist for validating results from cluster analysis, including internally with cross-validation or bootstrapping, validating on conceptual groups theorized a priori or with expert opinion, or external validation with separate datasets

Specify the number of clusters (K) to be created (by the analyst)
Select randomly k objects from the dataset as the initial cluster centers or means
Assigns each observation to their closest centroid, based on the Euclidean distance between the object and the centroid
For each of the k clusters update the cluster centroid by calculating the new mean values of all the data points in the cluster. The centoid of a Kth cluster is a vector of length p containing the means of all variables for the observations in the kth cluster; p is the number of variables.
Iteratively minimize the total within sum of square. That is, iterate steps 3 and 4 until the cluster assignments stop changing or the maximum number of iterations is reached. By default, the R software uses 10 as the default value for the maximum number of iterations.

Bibliography

https://www.publichealth.columbia.edu/research/population-health-methods/k-means-cluster-analysis
https://tiagomendonca.github.io/mpa05/#8
Shirkhorshidi, Ali Seyed, Aghabozorgi, Saeed, Wah, Teh Ying: "A Comparison Study on Similarity and Dissimilarity Measures in Clustering Continuous Data", 2015 (https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0144059)
https://www.rdocumentation.org/packages/stats/versions/3.6.2/topics/kmeans
https://www.datacamp.com/community/tutorials/k-means-clustering-r#kmeans
https://www.datanovia.com/en/lessons/k-means-clustering-in-r-algorith-and-practical-examples/
https://towardsdatascience.com/unsupervised-learning-and-data-clustering-eeecb78b422a