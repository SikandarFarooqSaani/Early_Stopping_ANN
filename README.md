# Early_Stopping_ANN
# 🧠 Early Stopping in ANN — Preventing Overfitting  
**AI-Generated README.md**

---

## 📘 Overview  
This README explains how **Early Stopping** helps avoid overfitting in an Artificial Neural Network (ANN).  
You used a circular dataset, trained a deep model, observed overfitting, and then fixed it using EarlyStopping callbacks in Keras.

---

## 📂 1. Dataset Creation & Visualization

- Used `make_circles` from sklearn with **100 samples**.  
- Scatter plot (Image 1 attached) shows two circular classes — a classic non-linear dataset.  
<img width="559" height="413" alt="es1" src="https://github.com/user-attachments/assets/fc0a59e9-cb8e-448f-933c-207c06ee0de6" />

---

## 📂 2. Train/Test Split  
- Dataset split into training and testing sets.  

---

## 📂 3. Model 1 — ANN *Without Early Stopping* (Overfitting)

### **Architecture**
- Dense(256, ReLU)  
- Dense(256, ReLU)  
- Dense(1, Sigmoid)  
- Loss: Binary Crossentropy  
- Optimizer: Adam  
- Epochs: **3500**  

### **Observations**
- **Training error** keeps decreasing  
- **Test error** starts increasing after some point → overfitting

### **Plots**
- **Train & Test Error Curve (Image 2):**
- <img width="547" height="413" alt="es2" src="https://github.com/user-attachments/assets/86fcec02-a33f-4e4d-adcd-d450ffb65e83" />

  - Test loss spikes after some epochs → overfit  
- **Decision Boundary (<img width="559" height="413" alt="es3" src="https://github.com/user-attachments/assets/18d535f4-d3d0-434f-bb8b-fcf706cc4f44" />
):**  
  - Highly irregular and complex  
  - Model learned noise instead of pattern  

**Conclusion:**  
Long training without regulation causes the model to memorize instead of generalize.

---

## 📂 4. Model 2 — ANN *With Early Stopping*

### **Early Stopping Configuration**
- `monitor='val_loss'`  
- `patience=20`  
- `min_delta=0.0001`  
- Restores best model automatically  

### **Training Behavior**
- Model stops training automatically when no improvement is seen  
- Prevents the network from moving into overfit region  

### **Plots**
- **Loss vs Val Loss (<img width="556" height="413" alt="es4" src="https://github.com/user-attachments/assets/c79bcbda-21af-42a2-84b0-065d3c867089" />
):**  
  - Curves stay close  
  - No divergence → stable learning  
- **Decision Boundary (<img width="559" height="413" alt="es5" src="https://github.com/user-attachments/assets/27990425-5b9b-443c-8e9c-c3758f11bec6" />
):**  
  - Smooth, generalized, better shaped  
  - No noisy irregular patterns  

---

## 🎯 Key Takeaways  

| Model | Train Loss | Val Loss | Decision Boundary | Overfitting |
|-------|------------|----------|-------------------|-------------|
| Without Early Stopping | ↓ | ↑ after some time | Noisy, complex | Yes |
| With Early Stopping | Smooth | Smooth & stable | Clean, generalized | No |

- Early Stopping **monitors validation performance**  
- Stops training **before** overfitting happens  
- Ensures **better generalization**  
- Saves time by avoiding unnecessary epochs  

---

## 📎 Attached Images Reference  
1. Dataset scatter plot  
2. Train vs Test error (overfitting)  
3. Decision boundary (overfit model)  
4. Loss vs Val Loss (early stopping)  
5. Decision boundary (improved model)

---

## ✔️ Final Conclusion  
**Early Stopping is one of the most effective and simple regularization techniques in ANN.**  
It prevents overfitting by stopping training at the optimal point and restoring the best-performing model.

---

> ⚠️ *This README.md file is fully AI-generated based on your experiment description.*
