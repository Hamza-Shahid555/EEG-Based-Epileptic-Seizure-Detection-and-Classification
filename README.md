This project applies machine learning and deep learning techniques to detect and classify epileptic seizures from EEG (electroencephalogram) signals. Raw EDF 
(European Data Format) EEG recordings from 6 patients (p10–p15) are preprocessed, segmented, and labeled into seizure types. Three models are trained and evaluated:

ConvLSTM – Convolutional LSTM for temporal-spatial EEG pattern learning
LightGBM – Gradient boosting for fast, efficient classification
XGBoost – Extreme gradient boosting with high accuracy

The pipeline includes feature engineering (before vs. after comparison), model training on .npy/.mat data files, and performance evaluation using Accuracy and 
Macro F1-Score metrics.

📂 Dataset Structure
epilepsy_dataset/
├── Raw_EDF_Files/        # Raw EEG recordings (p10–p15)
├── Preprocessing_Scripts/ # Preprocess.py, Seizure_times.py
├── Documentation/         # Documentation.docx, Seizures_Information.xlsx
├── Mat_files/             # x_train.mat, y_train.mat, x_test.mat, y_test.mat
└── Npy_files/             # x_train.npy, y_train.npy, x_test.npy, y_test.npy

📊 Results Summary
ModelPhaseAccuracyF1 Score (Macro)ConvLSTMBefore0.370.14LightGBMBefore0.910.75XGBoostBefore0.920.84ConvLSTMAfter0.250.10LightGBMAfter0.910.75XGBoostAfter0.95910.9589

XGBoost after feature engineering achieved the best performance with ~95.9% accuracy and ~95.9% Macro F1-Score.


🛠️ Libraries Used

mne – EEG/EDF file reading
numpy, scipy – Data handling
scikit-learn – Preprocessing & evaluation
xgboost, lightgbm – Gradient boosting models
tensorflow/keras – ConvLSTM model
matplotlib, seaborn – Visualization


🚀 How to Run

Open the notebook in Google Colab (GPU recommended — T4)
Run the dataset download cell to fetch the EEG data (~3.1 GB)
Execute cells sequentially: preprocessing → feature engineering → model training → evaluation
