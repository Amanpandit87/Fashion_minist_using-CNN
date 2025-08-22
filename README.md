# 🧥 Fashion-MNIST Classification

This project demonstrates how to build and evaluate machine learning models on the **Fashion-MNIST dataset**. The dataset is a collection of 70,000 grayscale images of 10 fashion categories, such as shoes, t-shirts, and bags. Each image is **28x28 pixels** in size.

---

## 📂 Dataset

* **Train set:** 60,000 images
* **Test set:** 10,000 images
* **Classes (10 total):**
  0\. T-shirt/top

  1. Trouser
  2. Pullover
  3. Dress
  4. Coat
  5. Sandal
  6. Shirt
  7. Sneaker
  8. Bag
  9. Ankle boot

---

## ⚙️ Requirements

Make sure you have the following installed:

```bash
python >= 3.8
numpy
matplotlib
scikit-learn
tensorflow (or keras)
xgboost
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🚀 Project Workflow

1. **Load Dataset**

   * Using `tensorflow.keras.datasets.fashion_mnist`
   * Split into train and test sets

2. **Preprocessing**

   * Normalize pixel values (0–255 → 0–1)
   * Reshape data for CNN or flatten for ML models

3. **Modeling Approaches**

   * Logistic Regression (scikit-learn)
   * XGBoost Classifier
   * Convolutional Neural Networks (TensorFlow/Keras)

4. **Evaluation**

   * Accuracy score
   * Confusion matrix
   * Visualization of predictions

---

## 📊 Results (Example)

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | \~84%    |
| XGBoost Classifier  | \~88%    |
| CNN (2 conv layers) | \~91-93% |

---

## 📷 Visualization Example

```python
import matplotlib.pyplot as plt

plt.imshow(X_train[0].reshape(28,28), cmap="gray")
plt.title(f"Label: {y_train[0]}")
plt.show()
```

---

## 📌 Key Learnings

* Normalization improves model performance.
* CNNs outperform classical ML models for image classification.
* Fashion-MNIST is a great benchmark dataset for beginners.

---

## 🙌 Contribution

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📜 License

This project is licensed under the MIT License.
