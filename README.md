# Fruit Classification using Transfer Learning

This project was developed to test the performance of Transfer Learning using the **ResNet18** architecture, specifically to distinguish between fruit classes that are visually similar or not dominant in ImageNet (Pineapple, Mango, Orange, Avocado).

## 1. What are we classifying?
Our model has been trained to classify the following 4 fruits:
- Pineapple
- Mango
- Orange
- Avocado

## 2. Model Performance and Data Quantity
To observe how effective Transfer Learning is on limited datasets, we gradually increased the number of images in the training set (the validation set was kept constant at 20 images).

| Training Image Count | Validation Accuracy |
| :--- | :--- |
| 5 | 40% |
| 20 | 85% |
| 50 | 95% |
| 80 | 90% |

**Summary:** Our model achieved over 90% accuracy with between 50 and 80 images.

## 3. Hyperparameters
Configuration applied to achieve the highest accuracy:
- **Model:** ResNet18 (Pre-trained)
- **Number of Epochs:** 125
- **Optimizer:** SGD (lr=0.01, momentum=0.9)
- **Scheduler:** ReduceLROnPlateau (Dynamically reduces the learning rate when performance plateaus).

## 4. Error Analysis
The main reasons for images being misclassified by the model are:
- **Color Dominance:** When the model sees orange/yellow tones, it may shift to the "Orange" label without examining the texture.
- **Texture Similarity:** Avocado and Mango surfaces mimicking each other under similar lighting angles.
- **Scale Issue:** The photographic shooting distance causing the pineapple texture to be perceived as noise.

## 5. Conclusion
The project has proven that a fast and effective model can be built with even a very small dataset thanks to transfer learning. Although the model is not perfect, it has laid the foundation for fruit differentiation in the grocery aisle using deep learning.

---
*Dataset: [Kaggle - Fruit Classification](https://www.kaggle.com/datasets/karimabdulnabi/fruit-classification10-class)*
