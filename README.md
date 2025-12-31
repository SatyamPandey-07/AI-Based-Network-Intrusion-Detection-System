<img width="1140" height="596" alt="image" src="https://github.com/user-attachments/assets/f65da4ec-086d-406a-a94f-e15f6d854cac" /># 🛡️ AI-Based Network Intrusion Detection System (NIDS)

An intelligent cybersecurity solution that leverages Machine Learning to detect network intrusions in real-time using Random Forest classification algorithm.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## Demo Video --> https://drive.google.com/file/d/18bZW3E8lWtihZZzZTKtELpFKugJdfYZe/view?usp=drive_link
## PPT --> https://docs.google.com/presentation/d/1ACBGMog5P7b87Akb8-ucif-NnxLojp6C/edit?usp=drive_link&ouid=112011770901139299951&rtpof=true&sd=true

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Dataset Information](#dataset-information)
- [Model Performance](#model-performance)
- [Screenshots](#screenshots)
- [Technology Stack](#technology-stack)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Contact](#contact)

## 🎯 Overview

This project implements an AI-powered Network Intrusion Detection System that analyzes network traffic patterns to identify potential security threats. The system uses a **Random Forest Classifier** trained on the **CIC-IDS2017 real-world dataset** to distinguish between normal traffic and malicious attacks.

The application provides a user-friendly web dashboard built with Streamlit, enabling real-time monitoring, model training, and live traffic analysis with confidence scores. The model is trained on actual network traffic data from the Canadian Institute for Cybersecurity's benchmark dataset.

## ✨ Features

- **🤖 Machine Learning Detection**: Random Forest algorithm with 100 decision trees trained on real-world data
- **📊 Interactive Dashboard**: Real-time visualization of network traffic analysis
- **🔍 Live Traffic Simulator**: Test the model with customizable network packet parameters based on real features
- **📈 Performance Metrics**: Comprehensive model evaluation with confusion matrix and feature importance
- **💾 CIC-IDS2017 Dataset**: Uses real network traffic data (Wednesday Working Hours) from cybersecurity research
- **⚡ Real-Time Predictions**: Instant classification with confidence scores
- **📉 Historical Tracking**: View prediction history and trends
- **🔄 Automatic Data Preprocessing**: Handles missing values, infinite values, and feature extraction

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────┐
│           User Interface (Streamlit)            │
├─────────────────────────────────────────────────┤
│          Visualization Layer                    │
│   (Matplotlib, Seaborn, Plotly Charts)         │
├─────────────────────────────────────────────────┤
│       Machine Learning Engine                   │
│   (Random Forest Classifier - Scikit-Learn)    │
├─────────────────────────────────────────────────┤
│          Data Processing Layer                  │
│        (Pandas, NumPy)                         │
├─────────────────────────────────────────────────┤
│   Data Source (CIC-IDS2017 Real Dataset)      │
└─────────────────────────────────────────────────┘
```

### Workflow:
1. **Data Collection**: Real network traffic from CIC-IDS2017 dataset (Wednesday Working Hours)
2. **Feature Extraction**: 10 key statistical features extracted from flow-based analysis
3. **Data Preprocessing**: Cleaning, normalization, and handling of edge cases
4. **ML Classification**: Random Forest model (100 trees) analyzes patterns
5. **Detection Output**: Traffic classified as BENIGN or ATTACK with confidence score
6. **Visualization**: Results displayed on interactive dashboard with metrics

## 📋 Prerequisites

Before installing, ensure you have:

- **Python 3.8 or higher** ([Download Here](https://www.python.org/downloads/))
- **pip** (Python package manager)
- **Git** (for cloning the repository)
- **Web Browser** (Chrome, Firefox, Edge, or Safari)
- **4GB RAM minimum** (8GB recommended)
- **Internet connection** (for initial package installation)

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/SatyamPandey-07/AI-Based-Network-Intrusion-Detection-System.git
cd AI-Based-Network-Intrusion-Detection-System
```

### Step 2: Create Virtual Environment (Recommended)

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy scikit-learn streamlit seaborn matplotlib
```

Or use the requirements file (if available):
```bash
pip install -r requirements.txt
```

### Step 4: Verify Installation

```bash
streamlit --version
python --version
```

## 💻 Usage

### Quick Start

1. **Navigate to Project Directory**:
   ```bash
   cd AI-Based-Network-Intrusion-Detection-System
   ```

2. **Download the Dataset**:
   - Download `Wednesday-workingHours.pcap_ISCX.csv` from [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)
   - Place it in the project root directory
   - Or use the direct download link in the repository releases

3. **Launch the Application**:
   ```bash
   streamlit run nids_main.py
   ```

4. **Access the Dashboard**:
   - The application will automatically open in your default browser
   - Manual access: Navigate to `http://localhost:8501`

### Using the Application

#### 1️⃣ Train the Model
- Click the **"🚀 Train Model Now"** button in the sidebar
- The system will load the CIC-IDS2017 dataset and display statistics
- Wait for training to complete (usually 30-60 seconds for 50,000 samples)
- Model accuracy and dataset info will be displayed upon completion

#### 2️⃣ Explore the Dashboard
Navigate through three main tabs:

**📊 Dashboard Tab:**
- View system overview and architecture
- Check model status and statistics
- Understand the detection workflow
- See real-time dataset information (Benign vs Attack counts)

**🔍 Live Detection Tab:**
- Adjust network packet parameters using interactive sliders based on CIC-IDS2017 features:
  - Flow Duration (ms)
  - Total Forward/Backward Packets
  - Flow Bytes/Packets per Second
  - Flow IAT (Inter-Arrival Time) Mean
  - Forward/Backward Packet Length Mean
  - Packet Length Mean
  - Average Packet Size
- Click **"🔍 Analyze Traffic"** to get real-time prediction
- View results with confidence scores and probability breakdown

**📈 Model Performance Tab:**
- Review overall accuracy metrics
- Examine confusion matrix
- Analyze feature importance
- Check prediction history

### Download CIC-IDS2017 Dataset 📥

**The dataset file is too large for GitHub (215MB). Please download it separately:**

1. **Option 1 - Official Source**:
   - Visit [CIC-IDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html)
   - Download `Wednesday-workingHours.pcap_ISCX.csv`
   - Place in project root directory

2. **Option 2 - Alternative Mirror** (if available):
   - Check repository releases for direct download link
   - Download and extract to project folder

3. **Verify File Placement**:
   ```
   AI-Based-Network-Intrusion-Detection-System/
   ├── nids_main.py
   ├── Wednesday-workingHours.pcap_ISCX.csv  ← Place here
   └── README.md
   ```

**Note**: The application will automatically use this file when you train the model.

### Using Alternative CIC-IDS2017 Files (Optional)

To use different days from the CIC-IDS2017 dataset:

1. **Download Dataset**:
   - Visit [CIC-IDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html)
   - Download desired CSV file (e.g., `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`)

2. **Place in Project Directory**:
   ```
   AI-Based-Network-Intrusion-Detection-System/
   ├── nids_main.py
   ├── Wednesday-workingHours.pcap_ISCX.csv  # Default
   ├── Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv  # Optional
   └── ...
   ```

3. **Modify Code** (in `nids_main.py`, line 40):
   ```python
   # Change the default file_path parameter:
   def load_data(use_real_data=True, file_path='Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv'):
   ```

## 📁 Project Structure

```
AI-Based-Network-Intrusion-Detection-System/
├── nids_main.py                              # Main application file
├── Wednesday-workingHours.pcap_ISCX.csv     # CIC-IDS2017 Dataset
├── README.md                                 # Project documentation
├── requirements.txt                          # Python dependencies
├── .gitignore                               # Git ignore file
├── LICENSE                                  # MIT License
└── .venv/                                   # Virtual environment (not tracked)
```

## 📊 Dataset Information

### CIC-IDS2017 Dataset (Wednesday Working Hours)
- **Source**: Canadian Institute for Cybersecurity, University of New Brunswick
- **Dataset File**: `Wednesday-workingHours.pcap_ISCX.csv`
- **Total Records**: ~692,703 network flows (sampled to 50,000 for performance)
- **Labels**: Binary classification - BENIGN vs Various Attacks (DoS, DDoS, etc.)
- **Features Used**: 10 critical statistical features from 78 available

### Features Analyzed (from CIC-IDS2017):
1. **Flow Duration**: Total time duration of the network flow (microseconds)
2. **Total Forward Packets**: Number of packets sent from source to destination
3. **Total Backward Packets**: Number of packets sent from destination back to source
4. **Flow Bytes/s**: Rate of bytes transferred per second in the flow
5. **Flow Packets/s**: Rate of packets transferred per second
6. **Flow IAT Mean**: Mean inter-arrival time between packets in the flow
7. **Fwd Packet Length Mean**: Average length of forward direction packets
8. **Bwd Packet Length Mean**: Average length of backward direction packets
9. **Packet Length Mean**: Overall average packet length in the flow
10. **Average Packet Size**: Mean size of all packets in the flow

### Data Preprocessing:
- **Cleaning**: Removal of infinity and NaN values
- **Label Encoding**: BENIGN → 0, Any Attack → 1
- **Sampling**: Large dataset sampled to 50,000 records for optimal performance
- **Feature Selection**: 10 most relevant features selected from 78 original features

### Attack Types in Dataset:
The Wednesday dataset includes various attack types:
- **DoS/DDoS attacks**: Denial of Service attacks
- **Port Scans**: Network reconnaissance
- **Brute Force**: Authentication attacks
- All attacks are labeled as "1" for binary classification

## 📈 Model Performance

### Random Forest Classifier Configuration:
- **Algorithm**: Random Forest
- **Number of Trees**: 100
- **Max Depth**: 10
- **Training Split**: 80% train, 20% test
- **Stratification**: Yes (balanced classes)

### Expected Performance Metrics:
- **Accuracy**: ~90-98% (on CIC-IDS2017 real data)
- **Precision**: High precision for both BENIGN and ATTACK classes
- **Recall**: Excellent detection rate for attacks with minimal false positives
- **F1-Score**: Balanced performance across both classes

*Note: Performance metrics are based on real-world network traffic data, providing realistic evaluation of intrusion detection capabilities*

## 🖼️ Screenshots

### Dashboard Overview
![Dashboard]<img width="730" height="382" alt="image" src="https://github.com/user-attachments/assets/a6616157-ca55-433f-a1c3-40fab3c9f896" />


### Live Detection
![Live Detection]<img width="1124" height="596" alt="image" src="https://github.com/user-attachments/assets/ee21b5d2-a542-4310-b141-068c44419d37" />


### Model Performance
![Performance Metrics]<img width="1112" height="596" alt="image" src="https://github.com/user-attachments/assets/394984f2-e01d-4df8-aed4-47001adee236" />


## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| **Programming Language** | Python 3.8+ |
| **Machine Learning** | Scikit-Learn (Random Forest) |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Web Framework** | Streamlit |
| **Development Tools** | VS Code, Git |
| **Version Control** | GitHub |

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the Repository**
2. **Create Feature Branch**:
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit Changes**:
   ```bash
   git commit -m "Add some AmazingFeature"
   ```
4. **Push to Branch**:
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open Pull Request**

### Areas for Contribution:
- Additional ML algorithms (SVM, Neural Networks, etc.)
- Real-time packet capture integration
- Enhanced visualization features
- Performance optimization
- Documentation improvements
- Unit tests and integration tests

## 🔧 Troubleshooting

### Common Issues and Solutions:

**Issue**: `'streamlit' is not recognized`
- **Solution**: Ensure Python is added to PATH. Reinstall Python with "Add to PATH" checked, or run:
  ```bash
  python -m streamlit run nids_main.py
  ```

**Issue**: `ModuleNotFoundError`
- **Solution**: Install missing packages:
  ```bash
  pip install pandas numpy scikit-learn streamlit seaborn matplotlib
  ```

**Issue**: Browser doesn't open automatically
- **Solution**: Manually open browser and navigate to `http://localhost:8501`

**Issue**: Port 8501 already in use
- **Solution**: Kill existing process or use different port:
  ```bash
  streamlit run nids_main.py --server.port 8502
  ```

**Issue**: Low model accuracy
- **Solution**: 
  - Increase number of samples in simulation
  - Tune Random Forest parameters (n_estimators, max_depth)
  - Use real dataset for better training

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 Satyam Pandey

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 📞 Contact

**Satyam Pandey**

- GitHub: [@SatyamPandey-07](https://github.com/SatyamPandey-07)
- Project Link: [AI-Based Network Intrusion Detection System](https://github.com/SatyamPandey-07/AI-Based-Network-Intrusion-Detection-System)

## 🙏 Acknowledgments

- **CIC-IDS2017 Dataset**: Canadian Institute for Cybersecurity, University of New Brunswick
- **Scikit-Learn**: For providing excellent ML algorithms and documentation
- **Streamlit**: For the amazing web framework
- **Python Community**: For continuous support and resources

## 🔮 Future Enhancements

- [ ] Real-time packet capture using Scapy
- [ ] Deep Learning models (LSTM, CNN)
- [ ] Multi-class attack classification (DDoS, Port Scan, etc.)
- [ ] Alert notification system
- [ ] Export reports to PDF
- [ ] Docker containerization
- [ ] API for programmatic access
- [ ] Database integration for historical data
- [ ] Advanced feature engineering
- [ ] Model versioning and A/B testing

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ for Cybersecurity

</div>
