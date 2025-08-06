During my internship, I worked on a project where the goal was to detect fraudulent credit card transactions using machine learning. The idea was to build a model that could tell the difference between a normal and a fraudulent transaction based on past data.

I used a dataset from Kaggle that had over 280,000 transactions, but only a very small number of them were actually frauds. This made the dataset quite imbalanced, which was a challenge because the model could easily just learn to predict everything as "not fraud" and still be mostly right.

To get started, I cleaned the data and scaled the features so the model could perform better. I chose Logistic Regression for the model because it’s easy to implement and works well for binary classification problems like this.

I split the data into training and testing sets, trained the model, and then checked how well it did using metrics like accuracy, precision, recall, and the confusion matrix. The model was good at predicting non-fraud cases, but like most models trained on imbalanced data, it missed a few frauds — which is expected.

Overall, this project helped me understand the practical challenges of working with real-world data. I also learned how important it is to use the right evaluation metrics, especially when working with imbalanced datasets like this one.

In the future, I’d like to improve this project by using more advanced algorithms and techniques to handle the imbalance better.
Tools and Libraries used:
Python
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn
