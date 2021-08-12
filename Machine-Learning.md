This page contains definitions and tips in the materials I referred to that I thought were interesting.<br>
I tried to sort it alphabetically for easier referencing.

## Definitions

**Data mining**: Applying ML techniques to dig into large amounts of data can help discover patterns that were not immediately apparent. <br><br>

**Dimensionality reduction**: A task where the goal is to simplify the data without losing too much information. <br><br>

**Feature Engineering**: The process of coming up with a good set of features to train on. It involves the following steps-<br>
• _Feature selection_: selecting the most useful features to train on among existing features.<br>
• _Feature extraction_: combining existing features to produce a more useful one.<br>
• Creating new features by gathering new data.<br><br>

**feature extraction**: One way to do dimensionality reduction is to merge several correlated features into one. For example, a car’s mileage may be very correlated with its age, so the dimensionality reduction algorithm will merge them into one feature that represents the car’s wear and tear. This is called _feature extraction_ <br><br>



**Learning rate:** How fast should learning systems adapt to changing data.<br><br>

**Machine Learning**: The science (and art) of programming computers so they can learn from data.<br><br>

**Overfitting**: Overfitting means that the model performs well on the training data, but it does not generalize well.<br><br>

**regularization:** Constraining a model to make it simpler and reduce the risk of overfitting is called regularization.

**hyperparameter:** hyperparameter is a parameter of a learning algorithm (not of the
model)

**t-distributed stochastic neighbor embedding (t-SNE)**: A statistical method for visualizing high-dimensional data by giving each datapoint a location in a two or three-dimensional map.<br><br>


**Underfitting**: Underfitting occurs when your model is too simple to learn the underlying structure of the data. The predictions are bound to be inacurate, even on training examples. <br>
The main options to fix this problem are:<br>
• Selecting a more powerful model, with more parameters<br>
• Feeding better features to the learning algorithm (feature engineering)<br>
• Reducing the constraints on the model (e.g., reducing the regularization hyperparameter)<br><br>


## Tips
* The training dataset must have thousands of examples to train a model<br><br>
* The training data must be a representative of the real world data. Only then would the predictions make sense.<br><br>
* The data must be free of errors, noise and outliers. One must decide whether to ignore the attribute, instance, or fill-in missing values, or train one model with the feature and one model without it.<br><br>
* Irrelavant features must be removed from the training data via feature engineering.<br><br>
* The risk of overfitting has to be reduced via regularization and the risk of underfitting has to be handled by choosing better models or hyperparameter tuning.<br><br>
* The only way to know how well a model will generalize to new cases is to actually try it out on new cases. Train-test split and cross validation will help assess the model performance on new datasets.<br><br>



## References
* Hands-On Machine Learning with Scikit-Learn & TensorFlow by Aurélien Géron
* [t-SNE](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding)
