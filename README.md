🧠 Brain Tumor Diagnosis Using Convolutional Neural Networks (CNN)
 
A deep-learning-based approach for binary classification of brain MRI scans into Tumor and Non-Tumor categories using a custom Convolutional Neural Network (CNN).
This project demonstrates end-to-end data preprocessing, model development, training, evaluation, and visualization of results.


![Brain Tumor Diagnosis Poster](./assets/image.png)


🚀 Project Overview
Brain tumors are among the most life-threatening medical conditions, and early detection significantly improves prognosis.
This project uses MRI scan images and a CNN model to automatically detect the presence of a brain tumor.
The solution is lightweight, interpretable, and can be deployed for real-time diagnostic support systems.

📂 Dataset
Source:
https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection

🧠 Model Architecture Summary
The model is based on a multi-layer Convolutional Neural Network, including:
•	Convolution layers
•	MaxPooling layers
•	Flatten layer
•	Dense fully connected layers
•	Sigmoid output neuron for binary classification

 
⚙️ Training Configuration
•	Optimizer: Adam
•	Loss Function: Binary Cross-Entropy
•	Evaluation Metric: Accuracy
•	Batch Size: (as defined in your implementation)
•	Epochs: 22
•	Validation Data: Used during training to prevent overfitting



🏁 How to Run the Project
1. Clone Repository
git clone https://github.com/<your-username>/Brain-Tumor-Diagnosis.git
cd Brain-Tumor-Diagnosis
2. Install Dependencies
pip install -r requirements.txt
3. Train Model
python train.py
4. Test / Predict
python predict.py --image path_to_image.jpg

📦 Project Structure
├── data/
│   ├── yes/         # Tumor images
│   ├── no/          # Non-tumor images
├── models/
├── src/
│   ├── train.py
│   ├── preprocess.py
│   ├── model.py
│   └── predict.py
├── README.md

🛠️ Technologies Used
•	Python
•	TensorFlow / Keras
•	NumPy
•	Matplotlib
•	OpenCV
•	Scikit-Learn

✨ Future Improvements
•	Deploy as a web app using Streamlit or Flask
•	Add Grad-CAM heatmaps for explainability
•	Experiment with transfer learning (ResNet, VGG16, MobileNet)
•	Increase dataset size for better performance

🤝 Contributions
Pull requests are welcome!
Please open an issue first to discuss proposed changes.
📜 License
This project is released under the MIT License.
