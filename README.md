This project implements a machine learning model to predict diabetes based on medical diagnostic features using the PIMA Indians Diabetes Dataset. The goal is to build a reliable classification system that can assist in early detection of diabetes.

The workflow begins with data collection and analysis, where the dataset is explored using statistical measures and visual inspection. The features include important health indicators such as glucose level, blood pressure, BMI, insulin, age, and more.

Next, the data is preprocessed and standardized using StandardScaler to ensure all features contribute equally to the model. The dataset is then split into training and testing sets using stratified sampling to maintain class balance.

A Support Vector Machine (SVM) classifier with a linear kernel is trained on the processed data. The model achieves approximately 78.6% accuracy on training data and 77.3% accuracy on test data, demonstrating reasonable predictive performance.

Finally, the model is used to make predictions on new input data, allowing users to determine whether a person is likely diabetic or not based on their medical attributes.
