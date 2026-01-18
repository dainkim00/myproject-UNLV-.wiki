<html>
<body>
<!--StartFragment--><h1><strong>Motion Classification Based on IMU Sensor Data</strong></h1>
<h2><strong>1. Project Overview and Data Description</strong></h2>
<p>The objective of this project is to identify the optimal machine learning model for classifying five distinct physical actions (Pendulum, Side-to-side, Up&amp;down, Circle, Square). The dataset consists of 45-dimensional features extracted from IMU sensor data, including accelerometer and gyroscope readings.</p>
<h2><strong>2. Model Performance Comparison</strong></h2>
<p>The following table summarizes the performance of each model based on the test dataset after hyperparameter optimization.</p>

Model | Best Hyperparameters | Accuracy | Key Findings
-- | -- | -- | --
Decision Tree | max_depth=4 | ~89.8% | Significant overfitting occurred beyond depth 4.
Random Forest | n_estimators=200, depth=8 | ~96.7% | Effectively overcame the limitations of a single tree via ensemble learning.
MLP (Basic) | hidden_layer=(64, 32) | ~98.3% | Excellent at learning non-linear data patterns.
SVM (RBF) | C=100, gamma=0.01 | 100.0% | Formed the most optimal decision boundary through grid search.
MLP2 / MLP-BP | hidden_layer=(64, 32) | 100.0% | Achieved perfect scores across all evaluation metrics.


<h2><strong>3. Key Analytical Insights</strong></h2>
<p>• <strong>Overfitting Management</strong>
In the Decision Tree experiments, a classic overfitting pattern was observed: while the training loss continued to decrease toward zero, the validation loss spiked sharply after a certain depth. To ensure generalization, the model was pruned by setting a <code>max_depth=4</code>.
• <strong>Feature Importance Analysis</strong>
According to the Random Forest analysis, the most influential features for motion classification were <code>pitch_max</code>, <code>ax_max</code>, and <code>ax_mean</code>. This indicates that the maximum range of acceleration is a critical factor in distinguishing different types of movement.
• <strong>Classification Challenges</strong>
Models with lower performance often struggled to distinguish between the <code>Circle</code> and <code>Square</code> motions. This is due to the inherent similarity in sensor patterns for these two actions. High-dimensional mapping models like <strong>SVM</strong> and deep neural networks (<strong>MLP</strong>) were required to achieve perfect separation.
<strong>

<h2><strong>4. Conclusion</strong><h2>
The experimental results demonstrate that for complex time-series feature data like IMU readings, advanced models such as <strong>SVM (with RBF Kernel)</strong> and <strong>MLP</strong> significantly outperform simple rule-based models like Decision Trees. Specifically, the optimized SVM and MLP-BP models achieved <strong>100% accuracy</strong> on the test set, proving their reliability for real-world motion recognition applications.</p>
<!-- notionvc: 95579fab-39d3-41f1-9412-ec2d2d235f59 --><!--EndFragment-->
</body>
</html>

# MLPBP
<img width="801" height="368" alt="image (4)" src="https://github.com/user-attachments/assets/2ee681d3-1b0f-402c-9286-82ac1b830aff" />
<img width="640" height="480" alt="image (5)" src="https://github.com/user-attachments/assets/427a7593-480d-4bce-9ed6-853f6074bd3d" />
<img width="640" height="480" alt="image (6)" src="https://github.com/user-attachments/assets/77f9cc03-f091-448d-a717-ed4b9343078d" />
<img width="900" height="400" alt="image (7)" src="https://github.com/user-attachments/assets/bfffb869-0577-46d7-b093-777ae4caecc0" />
<img width="1000" height="400" alt="image (8)" src="https://github.com/user-attachments/assets/76128723-e61f-42ed-9180-d4eb22b8a7c8" />

# MLP2
<img width="313" height="159" alt="image (4)" src="https://github.com/user-attachments/assets/e48cab68-49c1-4221-b10e-066b6901b347" />
<img width="1000" height="600" alt="image (5)" src="https://github.com/user-attachments/assets/e4a571e2-b737-4280-8c19-06537dd04c68" />
<img width="1000" height="800" alt="image (6)" src="https://github.com/user-attachments/assets/40916109-454a-4584-8896-76020821db57" />
<img width="1000" height="800" alt="image (7)" src="https://github.com/user-attachments/assets/e2d0011a-67d3-4584-acd7-6b79f9f9dc5f" />

# RandomForest2
<img width="804" height="591" alt="image (4)" src="https://github.com/user-attachments/assets/ca5bc9bd-3762-4d7f-88bd-2e5ab7972bf3" />
<img width="640" height="480" alt="image (5)" src="https://github.com/user-attachments/assets/3cbd4627-f3d9-43e7-bf85-e7789533e123" />
<img width="640" height="480" alt="image (6)" src="https://github.com/user-attachments/assets/15a5f73d-d11e-435c-9934-fc717551e346" />
<img width="1000" height="500" alt="image (7)" src="https://github.com/user-attachments/assets/76445985-d81f-42e2-b0b5-dc0d98d16cbf" />
<img width="2200" height="1000" alt="image (8)" src="https://github.com/user-attachments/assets/02591a1f-1edf-412f-b022-30303463b90f" />

# SVM
<img width="776" height="406" alt="image (4)" src="https://github.com/user-attachments/assets/141eed31-6e27-4704-99ba-07663c6954e4" />
<img width="640" height="480" alt="image (5)" src="https://github.com/user-attachments/assets/fb4c61ff-5059-4c6e-a441-69940094102d" />
<img width="700" height="400" alt="image (6)" src="https://github.com/user-attachments/assets/37b1c1f1-d784-4450-9ac8-50c62f232444" />
<img width="800" height="600" alt="image (7)" src="https://github.com/user-attachments/assets/353ca6f9-8ade-4788-8d38-9ebc0bd9ab21" />

# DecisionTree
<img width="784" height="336" alt="image (4)" src="https://github.com/user-attachments/assets/1de02508-b488-47e1-a477-55fac7399dc5" />
<img width="640" height="480" alt="image (5)" src="https://github.com/user-attachments/assets/e82d8f6c-ab1b-4c1b-bbf0-1367fdb7733c" />
<img width="640" height="480" alt="image (6)" src="https://github.com/user-attachments/assets/72354caf-a3b6-459a-970b-e15e38f21e00" />
<img width="1600" height="700" alt="image (7)" src="https://github.com/user-attachments/assets/76971941-5356-4189-90e7-4039e83f9dee" />

# MLP
<img width="796" height="255" alt="image (4)" src="https://github.com/user-attachments/assets/ef19bbb9-d522-44a4-ac1e-9ca9b21bf977" />
<img width="640" height="480" alt="image (5)" src="https://github.com/user-attachments/assets/b57a0ca0-0883-4a61-bfbf-fc4a83cd67f3" />
<img width="640" height="480" alt="image (6)" src="https://github.com/user-attachments/assets/192cfef2-c4d0-4f1f-b8f0-66414518bcab" />
<img width="1600" height="700" alt="image (7)" src="https://github.com/user-attachments/assets/5b4c087f-496e-438c-ba84-31cb1f671242" />
<img width="800" height="600" alt="image (8)" src="https://github.com/user-attachments/assets/2f02bdb3-043b-4d31-b70f-ee5685fcfd53" />
<img width="800" height="600" alt="image (9)" src="https://github.com/user-attachments/assets/26eb5daa-93cc-449b-b904-01c9851f3f1e" />

# DecisionTree2
<img width="787" height="372" alt="image (4)" src="https://github.com/user-attachments/assets/8ae57efd-f39c-43c9-9ba6-3e2fe90776ce" />
<img width="640" height="480" alt="image (5)" src="https://github.com/user-attachments/assets/7eb35982-0f60-4518-a309-07d0b24ad5a5" />
<img width="640" height="480" alt="image (6)" src="https://github.com/user-attachments/assets/f7f5f685-6271-4274-95e1-d3744a20e2c3" />
<img width="2200" height="1000" alt="image (7)" src="https://github.com/user-attachments/assets/e000c8a6-5107-4fc5-8115-9f119e6ee586" />
