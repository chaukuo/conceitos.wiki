Receiver Operating Charasteristic (ROC) Analysis is a graphical evaluation method, i.e, it is visual, organized and classifies according to performance. Originally, the methodology was used in signal detection, as to evaluate the signal quality. ROC analysis is used in wide segments, from psichology to economy. Nowadays, ROC is also used in Machine Learning/Data Mining process in classification models. ROC curve is useful when it is necessary to analyze cost / benefit.

ROC analysis is often used in Logistic Regression, as this type of regression usually utilizes two metrics, which are (i) sensitivity and (specificity). Sensitivity can be understood as the probability that a model predicts a positive outcome for an observation when the outcome is positive, while specificity is the probability that a model predicts a negative outcome for an observation when the outcome is negative.

ROC graph is based in the detection probability, rate of true positives or false positives, thus, a bidimensional graph. As to build a ROC graph, in the X axis (specificity) the false positive values are inserted, while in the Y axis (sensitivity) the true positive values. A classification model is represented by a value in the ROC curve, ranging from 0 to 1 in both axis.

As to how to interpret the graph, let's take the extreme cases firts. A point of (0, 100%) means that all the classifications made by the model are correct, i.e, 0 false positive values and bull's eye in the true positive values. On the other hand, point at (100%, 0) means that the model is totally misleading. So, the lower left point (0, 0) represents the strategy of never issuing a positive classification; such a classifier commits no false positive errors but also gains no true positives.



Bibliography

https://www.statology.org/roc-curve-spss/
https://ccrma.stanford.edu/workshops/mir2009/references/ROCintro.pdf
https://sites.icmc.usp.br/gbatista/files/ieee_la2008.pdf