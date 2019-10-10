

### Classification Validation  

#### ROC Curves  
[How and When to Use ROC Curves and Precision-Recall Curves for Classification in Python](https://machinelearningmastery.com/roc-curves-and-precision-recall-curves-for-classification-in-python/)  
[Receiver Operating Characteristic Curves Demystified (in Python)](https://towardsdatascience.com/receiver-operating-characteristic-curves-demystified-in-python-bd531a4364d0) - Good code examples  
[Receiver Operating Characteristic (ROC) with cross validation](https://scikit-learn.org/stable/auto_examples/model_selection/plot_roc_crossval.html#sphx-glr-auto-examples-model-selection-plot-roc-crossval-py)  

  
#### Confusion Matrices  
[Classification with more than two classes](https://nlp.stanford.edu/IR-book/html/htmledition/classification-with-more-than-two-classes-1.html)  

#### Sample Confusion Matrix code (T. Wiecki)  
With sklearn and seaborn.  
```
y_true, y_pred = y_test, clf.predict(X_test)
ax = sns.heatmap(confusion_matrix(y_true, y_pred))
ax.set(xlabel='true label', ylabel='predicted label');  
```  

#### Probability Calibration  
[Classification Probability Calibration with Sklearn](https://scikit-learn.org/stable/modules/calibration.html)  