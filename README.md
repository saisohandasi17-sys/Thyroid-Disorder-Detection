# Thyroid Disease Detection Using Machine Learning

A friendly, interactive desktop application built with **Python** and **Tkinter** to help detect thyroid disorders from patient clinical records and hormone lab results. Instead of running scripts from a terminal, you can load a dataset, preprocess and balance the data, train and compare three machine learning models (Naive Bayes, SVM, and Random Forest), and run predictions on new patient records—all through a simple point-and-click interface.

---

## Why This Project?

Diagnosing thyroid conditions (such as hypothyroidism) typically requires physical examinations alongside blood tests measuring hormones like **TSH**, **T3**, **TT4**, **T4U**, and **FTI**. Detecting thyroid disorders early makes treatment much more effective and helps avoid unnecessary follow-up procedures.

This project brings the end-to-end machine learning workflow into one desktop tool so students, researchers, and developers can:
- Visually inspect class imbalance in clinical thyroid data
- See how preprocessing, feature scaling, and **SMOTE** oversampling affect model training
- Compare how different classifiers perform on the same dataset
- Test predictions on unseen patient records

---

## How It Works (Architecture & ML Pipeline)

The application follows a straightforward pipeline from raw clinical CSV data to trained classifiers and patient predictions:

```mermaid
flowchart TD
    A["Raw Dataset<br/>(hypothyroid.csv - 3,772 records)"] --> B["Data Cleaning<br/>Fill missing values & cast hormone labs to float"]
    B --> C["Feature Encoding<br/>LabelEncoder for categorical columns"]
    C --> D["Normalization<br/>StandardScaler"]
    D --> E["Class Balancing<br/>SMOTE oversampling (6,962 balanced records)"]
    E --> F["Train / Test Split<br/>80% Train (5,569) | 20% Test (1,393)"]
    F --> G1["Gaussian Naive Bayes"]
    F --> G2["Support Vector Machine (SVC)"]
    F --> G3["Random Forest Classifier"]
    G1 --> H["Evaluation & Comparison<br/>Accuracy, Precision, Recall, F1 & Confusion Matrices"]
    G2 --> H
    G3 --> H
    G3 --> I["Predict on New Data<br/>(testData.csv)"]
```

---

## Interactive GUI Workflow

Inside the Tkinter app, each button guides you step-by-step through the workflow:

```mermaid
flowchart LR
    S1["1. Upload Thyroid Dataset<br/>(Plots P vs N distribution)"] --> S2["2. Preprocess Dataset<br/>(Encode, Scale, SMOTE, Split)"]
    S2 --> S3["3. Run Naive Bayes<br/>(Shows Confusion Matrix)"]
    S3 --> S4["4. Run SVM<br/>(Shows Confusion Matrix)"]
    S4 --> S5["5. Run Random Forest<br/>(Shows Confusion Matrix)"]
    S5 --> S6["6. Comparison Graph<br/>(Side-by-side Bar Chart)"]
    S6 --> S7["7. Predict from Test Data<br/>(Normal vs Thyroid Detected)"]
```

> **Tip:** Close each Matplotlib chart window before clicking the next button in the GUI so the app stays responsive.

---

## Features

- **Dataset Inspection:** Load `hypothyroid.csv`, preview records in the app window, and view a bar chart of the class distribution (`N` for Normal vs. `P` for Thyroid Presence).
- **Automated Preprocessing:** Fills missing values, converts hormone lab measurements (`age`, `TSH`, `T3`, `TT4`, `T4U`, `FTI`) to floats, label-encodes categorical attributes, standardizes features with `StandardScaler`, and balances classes using **SMOTE** before an 80/20 split.
- **Model Training & Confusion Matrices:** Trains and evaluates **Gaussian Naive Bayes**, **Support Vector Machine (SVM)**, and **Random Forest** classifiers, reporting Accuracy, Precision, Recall, macro F1 Score, and Seaborn confusion matrix heatmaps.
- **Model Comparison Chart:** Displays a side-by-side grouped bar chart comparing all three models across all four evaluation metrics.
- **Test Data Prediction:** Upload an unlabeled CSV (such as `ThyroidDisease/Dataset/testData.csv`) to classify each patient record using the trained Random Forest model.

---

## Dataset Overview

The main dataset (`ThyroidDisease/Dataset/hypothyroid.csv`) contains **3,772 patient records** across **29 input attributes** and 1 target column (`binaryClass`):

| Category | Columns |
| --- | --- |
| **Demographics & History** | `age`, `sex`, `on thyroxine`, `query on thyroxine`, `on antithyroid medication`, `sick`, `pregnant`, `thyroid surgery`, `I131 treatment`, `query hypothyroid`, `query hyperthyroid`, `lithium`, `goitre`, `tumor`, `hypopituitary`, `psych` |
| **Lab Measurements & Flags** | `TSH`, `T3`, `TT4`, `T4U`, `FTI`, `TBG` (plus their `*_measured` boolean flags) |
| **Metadata** | `referral source` |
| **Target (`binaryClass`)** | `P` (Thyroid disorder present) or `N` (Normal) |

Because the original clinical dataset has far more Normal (`N`) cases than Thyroid (`P`) cases, **SMOTE** (Synthetic Minority Over-sampling Technique) is applied after scaling, bringing the dataset to **6,962 balanced records** (**5,569** for training and **1,393** for testing).

---

## Model Performance

On the 80/20 balanced split (as documented in `ThyroidDisease/SCREENS.docx`):

| Algorithm | Approx. Accuracy | Takeaways |
| --- | --- | --- |
| **Gaussian Naive Bayes** | ~57% | Fast baseline, but assumes feature independence which limits accuracy on correlated hormone levels |
| **Support Vector Machine (SVC)** | ~98% | Strong class separation once features are normalized with `StandardScaler` |
| **Random Forest** | ~99% | Best overall performance across all metrics; used for predicting new test records |

*(Exact numbers vary slightly between runs because the dataset is shuffled before resampling and splitting.)*

---

## Repository Structure

```text
├── ThyroidDisease/
│   ├── ThyroidDiseaseDetection.py   # Main Tkinter GUI & ML pipeline
│   ├── run.bat                      # Windows launcher script
│   ├── SCREENS.docx                 # Application screenshots & walkthrough
│   └── Dataset/
│       ├── hypothyroid.csv          # Main labeled training dataset
│       └── testData.csv             # Sample unlabeled records for prediction
├── Dataset/
│   └── hypothyroid.csv              # Original raw dataset (with '?' placeholders)
├── DETECTION OF THYROID DISORDERS USING MACHINE LEARNING APPOARCH.docx
├── Main.py                          # Early prototype script
├── run.bat                          # Root launcher script
├── requirements.txt                 # Python dependencies
└── LICENSE                          # MIT License
```

---

## Getting Started

### Prerequisites

- **Python 3.8+** with `tkinter` included (bundled by default on Windows and macOS; on Ubuntu/Debian run `sudo apt-get install python3-tk`).

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/saisohandasi17-sys/Thyroid-Disorder-Detection.git
   cd Thyroid-Disorder-Detection
   ```

2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

Navigate into the `ThyroidDisease` folder and run the GUI script:

```bash
cd ThyroidDisease
python ThyroidDiseaseDetection.py
```

On Windows, you can also double-click `ThyroidDisease/run.bat`.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
