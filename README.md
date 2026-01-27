# 🧠 Automated CNN Architecture Optimization (CIFAR-10)

## 📌 Project Overview
This project implements an **automated Neural Architecture Search (NAS)** pipeline to optimize a Convolutional Neural Network (CNN) for image classification on the CIFAR-10 dataset. 

Moving beyond manual "trial-and-error" tuning, this project utilizes **Keras Tuner** and the **Hyperband algorithm** to dynamically search for the optimal combination of network depth, filter sizes, regularization techniques, and learning rates. The final model achieves a **78.2% validation accuracy**, outperforming the manual baseline by **~1.7%**.

## 🚀 Key Features
* **Dynamic Search Space:** Automatically tunes the number of convolutional blocks (1-3), filter counts (32-128), and kernel sizes.
* **Hyperparameter Optimization:** Optimizes critical training parameters including Dropout rates (0.0 - 0.5) and Learning Rates (log-scale search).
* **Efficient Search:** Uses the **Hyperband** algorithm to perform aggressive early stopping, evaluating over 30 model configurations in under 20 minutes.
* **Batch Normalization:** conditionally included based on tuner performance to stabilize learning.

## 🛠️ Technologies Used
* **Python**
* **TensorFlow / Keras**
* **Keras Tuner**
* **NumPy & Matplotlib**

## 📊 Results & Performance

The automated search evaluated **30 different architectures**. The winning configuration significantly improved upon the manual baseline.

| Metric | Manual Baseline | **Automated Optimization** | Improvement |
| :--- | :--- | :--- | :--- |
| **Validation Accuracy** | 76.50% | **78.24%** | **+1.74%** |
| **Network Depth** | 2 Blocks | **3 Blocks** | Deeper features |
| **Dense Units** | 512 | **256** | Reduced Overfitting |
| **Learning Rate** | 0.001 | **~0.0006** | Precise Convergence |

### Optimal Architecture Found:

* **Conv Blocks:** 3 (Deepest option in search space)
  

* **Filters:** Varied (32 -> 64 -> 128)

* **Dense Layer:** 256 Units

* **Dropout:** Moderate (0.2 - 0.3 range)


## 💻 How to Run

1.  **Install Dependencies:**
    
    pip install tensorflow keras-tuner matplotlib
    
2.  **Run the Notebook:**
   
    Open `CNN_Architecture_Optimization.ipynb` in Google Colab or Jupyter Lab.
    
3.  **Start Search:**
4.  
    Execute the tuner cell to begin the Hyperband search (approx. 20 mins on GPU).

## 📈 Visuals

<img width="1808" height="1121" alt="image" src="https://github.com/user-attachments/assets/d9bc20d5-b5fa-4a39-a65f-3c9941e13845" />

