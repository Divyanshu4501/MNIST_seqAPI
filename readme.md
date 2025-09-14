# MNIST Digit Classifier (TensorFlow + Keras Sequential API)

This project demonstrates how to build a **deep learning model** using TensorFlow & Keras Sequential API to classify handwritten digits from the **MNIST dataset**.  

It covers the complete workflow:
- Data loading & preprocessing  
- Model building with multiple Dense layers  
- Training & evaluation  
- Making predictions and visualizing results  

---

## 📊 Dataset
The **MNIST dataset** consists of **70,000 grayscale images** of handwritten digits (0–9), each of size **28x28 pixels**.  
- Training set: 60,000 images  
- Test set: 10,000 images  

---

## 🏗️ Model Architecture
- The model is built using the **Sequential API**:  
- Input Layer: 784 neurons (flattened 28x28 image)
- Dense Layer: 784 neurons, ReLU activation
- Dense Layer: 512 neurons, ReLU activation
- Dense Layer: 256 neurons, ReLU activation
- Output Layer: 10 neurons, Softmax activation

---

## ⚙️ Training Configuration
- **Optimizer**: RMSprop (learning rate = 1e-4)  
- **Loss Function**: Sparse Categorical Crossentropy  
- **Metric**: Sparse Categorical Accuracy  
- **Batch Size**: 128  
- **Epochs**: 10  

---

## 📈 Results
- Train accuracy: ~99%
- Test accuracy: ~97%  

### Example prediction:
```text
True Label:      4
Predicted Label: 4
