# Machine Learning and AI with Python Projects

Projects completed during the "AI and Machine Learning with Python" training
(IT Business Incubator, Chittagong University of Engineering and Technology, Nov 2024 – Feb 2025).

## 1. Leukemia type classification from blood smear images
**Notebook:** `Image_classification_using_deep_learning_models_for_leukemia_type_detection.ipynb`
- **Task:** classify images into 6 classes (ALL, AML, CLL, CML, MM, Healthy)
- **Data:** 2,400 images (400 per class), split 70/15/15 into train, validation and test
- **Methods:** custom CNN, transfer learning with VGG16 and MobileNetV2, dropout,
  data augmentation, early stopping, and hyperparameter tuning with Keras Tuner
- **Result:** best test accuracy ___% (___ model)
- **Tools:** TensorFlow/Keras, scikit-learn, Matplotlib, Seaborn

## 2. Laptop price prediction and type classification
**Notebook:** `Laptop_Price_Prediction_and_Feature_Analysis_Using_Machine_Learning.ipynb`
- **Data:** 1,275 laptops with specifications and prices
- **Analysis:** brand comparison, price correlations and feature engineering
- **Regression:** Linear, Ridge, Lasso, Random Forest and Gradient Boosting,
  compared with 5-fold cross-validation (best: ___, test RMSE ___ euros)
- **Classification:** laptop type predicted with Logistic Regression, Random Forest,
  Gradient Boosting and SVM (best: ___, test accuracy ___)
- **Tools:** pandas, scikit-learn, Matplotlib, Seaborn
