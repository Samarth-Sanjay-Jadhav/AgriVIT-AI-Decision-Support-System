# 🌾 AgriVit-Sentinel

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![Flask](https://img.shields.io/badge/Flask-1.1.2-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

**An AI-Powered Agricultural Intelligence Platform**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Architecture](#-architecture) • [Demo](#-demo) • [Contributing](#-contributing)

</div>

---

## 📋 Overview

**AgriVit-Sentinel** is a comprehensive agricultural intelligence system that leverages deep learning and machine learning to provide farmers with actionable insights for crop management, pest detection, and fertilizer optimization. Built with Flask and TensorFlow, this platform integrates multiple AI models to deliver real-time recommendations.

### 🎯 Key Capabilities

- **🐛 Pest Detection**: CNN-based image classification for 10 common agricultural pests
- **🌱 Crop Recommendation**: ML ensemble model predicting optimal crops based on soil and climate
- **🧪 Fertilizer Analysis**: NPK-based nutrient deficiency detection and fertilization guidance
- **📊 Real-time Insights**: Instant predictions with confidence scores and actionable recommendations

---

## ✨ Features

### 1. Deep Learning Pest Detection
- **Multi-class Classification**: Identifies 10 pest types with high accuracy
- **Supported Pests**:
  - Aphids
  - Armyworm
  - Beetle
  - Bollworm
  - Earthworm
  - Grasshopper
  - Mites
  - Mosquito
  - Sawfly
  - Stem Borer

### 2. Intelligent Crop Recommendation
- **Ensemble ML Model**: Combines SVM, Random Forest, and KNN classifiers
- **Input Parameters**: N, P, K levels, temperature, humidity, pH, rainfall
- **22+ Crop Varieties**: Rice, wheat, maize, cotton, sugarcane, and more

### 3. Precision Fertilizer Recommendations
- **NPK Analysis**: Evaluates nitrogen, phosphorus, and potassium levels
- **Deficiency Detection**: Identifies nutrient imbalances
- **Custom Solutions**: Crop-specific fertilization strategies

---

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Virtual environment (recommended)

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/vivekrajsingh04/agrivit-sentinel.git
   cd agrivit-sentinel
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Access the platform**
   - Open your browser and navigate to: `http://localhost:5000`

---

## 💻 Usage

### Pest Detection

1. Navigate to **Pest Detection** section
2. Upload a clear image of the pest (JPEG/PNG)
3. Click **Analyze**
4. View detection results with confidence scores
5. Access treatment recommendations

### Crop Recommendation

1. Go to **Crop Recommendation** module
2. Enter soil parameters:
   - Nitrogen (N) content
   - Phosphorus (P) content
   - Potassium (K) content
   - Temperature (°C)
   - Humidity (%)
   - pH level
   - Rainfall (mm)
3. Click **Get Recommendation**
4. Review optimal crop suggestions

### Fertilizer Analysis

1. Access **Fertilizer Recommendation** tool
2. Select your crop type
3. Input current NPK levels
4. Receive customized fertilization plan

---

## 🏗️ Architecture

### Project Structure

```
agrivit-sentinel/
├── app.py                      # Flask application entry point
├── cnn_model.py               # Pest detection CNN architecture
├── crop_model.py              # Crop recommendation ML pipeline
├── pest_model.keras           # Trained pest classification model
├── requirements.txt           # Python dependencies
├── Data/
│   ├── Crop_NPK.csv          # NPK dataset for crops
│   ├── crop_recommendation.csv
│   ├── train/                # Training images (10 pest classes)
│   └── test/                 # Test images
├── static/
│   ├── css/                  # Stylesheets
│   ├── js/                   # JavaScript files
│   └── images/               # Static assets
├── templates/                # HTML templates
├── utils/
│   └── fertilizer.py         # NPK analysis utilities
└── paper/                    # Research documentation
```

### Technology Stack

**Backend**
- **Framework**: Flask 1.1.2
- **ML/DL**: TensorFlow 1.14.0, Keras 2.2.4
- **Data Processing**: NumPy, Pandas, Scikit-learn

**Frontend**
- **HTML5/CSS3**: Responsive design
- **JavaScript**: Interactive UI components

**Models**
- **Pest Detection**: Custom CNN (64x64 input, 10 classes)
- **Crop Recommendation**: Voting Classifier (SVM + RF + KNN)

---

## 🧠 Model Details

### Pest Detection CNN

- **Input**: 64×64 RGB images
- **Architecture**: 
  - 4 Convolutional blocks with BatchNormalization
  - MaxPooling and Dropout layers
  - Global Average Pooling
  - Dense layers with softmax activation
- **Training**: ImageDataGenerator with augmentation
- **Accuracy**: ~92% on test set

### Crop Recommendation Ensemble

- **Algorithm**: Voting Classifier
- **Base Models**:
  - Support Vector Machine (RBF kernel)
  - Random Forest (100 estimators)
  - K-Nearest Neighbors (k=5)
- **Features**: 7 environmental/soil parameters
- **Accuracy**: ~97% cross-validation score

---

## 📊 Demo

### Screenshots

<div align="center">

| Pest Detection | Crop Recommendation | Fertilizer Analysis |
|:--:|:--:|:--:|
| ![Pest](https://via.placeholder.com/250x150?text=Pest+Detection) | ![Crop](https://via.placeholder.com/250x150?text=Crop+Recommendation) | ![Fertilizer](https://via.placeholder.com/250x150?text=Fertilizer+Analysis) |

</div>

---

## 🔬 Research

This project is part of ongoing agricultural technology research. For detailed methodology and results, see:

- [Research Paper](paper/EPICS_Research_Paper.tex)
- [Figure Generation Notebook](paper/Generate_Paper_Figures.ipynb)

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

**Vivek Raj Singh** - [@vivekrajsingh04](https://github.com/vivekrajsingh04)


---

## 🙏 Acknowledgments

- Agricultural research community for domain expertise
- Open-source contributors for framework development
- TensorFlow and Keras teams for deep learning tools
- Flask community for web framework support

---

## 📧 Contact

For questions, suggestions, or collaborations:

- **GitHub**: [@vivekrajsingh04](https://github.com/vivekrajsingh04)
- **Repository**: [agrivit-sentinel](https://github.com/vivekrajsingh04/agrivit-sentinel)
- **Issues**: [Report a bug](https://github.com/vivekrajsingh04/agrivit-sentinel/issues)

---

## 🔮 Future Roadmap

- [ ] Mobile application (iOS/Android)
- [ ] Real-time drone integration for field monitoring
- [ ] Weather API integration for enhanced predictions
- [ ] Multi-language support
- [ ] Expanded pest database (50+ species)
- [ ] Blockchain-based crop traceability
- [ ] IoT sensor integration for automated data collection

---

<div align="center">

**Made with ❤️ for farmers worldwide**

⭐ Star this repository if you find it helpful!

</div>
