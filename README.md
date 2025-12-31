# 🛡️ AI-Based Network Intrusion Detection System (NIDS)

An intelligent cybersecurity solution that leverages Machine Learning to detect network intrusions in real-time using Random Forest classification algorithm.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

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

This project implements an AI-powered Network Intrusion Detection System that analyzes network traffic patterns to identify potential security threats. The system uses a **Random Forest Classifier** trained on network packet features to distinguish between normal traffic and malicious attacks.

The application provides a user-friendly web dashboard built with Streamlit, enabling real-time monitoring, model training, and live traffic analysis with confidence scores.

## ✨ Features

- **🤖 Machine Learning Detection**: Random Forest algorithm with 100 decision trees for high-accuracy intrusion detection
- **📊 Interactive Dashboard**: Real-time visualization of network traffic analysis
- **🔍 Live Traffic Simulator**: Test the model with customizable network packet parameters
- **📈 Performance Metrics**: Comprehensive model evaluation with confusion matrix and feature importance
- **🎭 Simulation Mode**: Built-in synthetic data generator for immediate demonstration
- **💾 Real Dataset Support**: Compatible with CIC-IDS2017 benchmark dataset
- **⚡ Real-Time Predictions**: Instant classification with confidence scores
- **📉 Historical Tracking**: View prediction history and trends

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
│   Data Source (Simulated / CIC-IDS2017)       │
└─────────────────────────────────────────────────┘
```

### Workflow:
1. **Data Collection**: Network packets are captured or simulated
2. **Feature Extraction**: 10 key features are extracted from each packet
3. **ML Classification**: Random Forest model analyzes patterns
4. **Detection Output**: Traffic classified as Normal or Attack with confidence score
5. **Visualization**: Results displayed on interactive dashboard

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

2. **Launch the Application**:
   ```bash
   streamlit run nids_main.py
   ```

3. **Access the Dashboard**:
   - The application will automatically open in your default browser
   - Manual access: Navigate to `http://localhost:8501`

### Using the Application

#### 1️⃣ Train the Model
- Click the **"🚀 Train Model Now"** button in the sidebar
- Wait for training to complete (usually 10-30 seconds)
- Model accuracy will be displayed upon completion

#### 2️⃣ Explore the Dashboard
Navigate through three main tabs:

**📊 Dashboard Tab:**
- View system overview and architecture
- Check model status and statistics
- Understand the detection workflow

**🔍 Live Detection Tab:**
- Adjust network packet parameters using interactive sliders:
  - Packet Length (50-1500 bytes)
  - Protocol Type (TCP/UDP/ICMP)
  - Source/Destination Ports
  - Flow Duration
  - Forward/Backward Packets
  - Flow Bytes/Packets per Second
  - Flag Count
- Click **"🔍 Analyze Traffic"** to get prediction
- View results with confidence scores

**📈 Model Performance Tab:**
- Review overall accuracy metrics
- Examine confusion matrix
- Analyze feature importance
- Check prediction history

### Using Real Dataset (Optional)

To use the CIC-IDS2017 dataset:

1. **Download Dataset**:
   - Visit [CIC-IDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html)
   - Download desired CSV file (e.g., `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`)

2. **Place in Project Directory**:
   ```
   AI-Based-Network-Intrusion-Detection-System/
   ├── nids_main.py
   ├── Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv
   └── ...
   ```

3. **Modify Code** (in `nids_main.py`):
   ```python
   # In load_data() function, change:
   data = load_data(use_real_data=True, file_path='Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv')
   ```

## 📁 Project Structure

```
AI-Based-Network-Intrusion-Detection-System/
├── nids_main.py              # Main application file
├── README.md                  # Project documentation
├── requirements.txt           # Python dependencies (optional)
├── .gitignore                # Git ignore file
├── LICENSE                   # MIT License
└── .venv/                    # Virtual environment (not tracked)
```

## 📊 Dataset Information

### Simulated Dataset (Default)
- **Samples**: 5,000 network packets
- **Features**: 10 key network attributes
- **Labels**: Binary (0 = Normal, 1 = Attack)
- **Attack Ratio**: ~30% (dynamically generated)

### Features Analyzed:
1. **Packet Length**: Size of the packet in bytes
2. **Protocol Type**: TCP (0), UDP (1), or ICMP (2)
3. **Source Port**: Origin port number
4. **Destination Port**: Target port number
5. **Flow Duration**: Total time of the flow
6. **Total Forward Packets**: Packets sent from source to destination
7. **Total Backward Packets**: Packets sent from destination to source
8. **Flow Bytes Per Second**: Rate of bytes transferred
9. **Flow Packets Per Second**: Rate of packets transferred
10. **Flag Count**: Number of TCP flags set

### Attack Detection Heuristics:
- High packet transmission rate (>800 packets/sec)
- Unusually large packets (>1400 bytes)
- Long flow duration with minimal packets (potential reconnaissance)

## 📈 Model Performance

### Random Forest Classifier Configuration:
- **Algorithm**: Random Forest
- **Number of Trees**: 100
- **Max Depth**: 10
- **Training Split**: 80% train, 20% test
- **Stratification**: Yes (balanced classes)

### Expected Performance Metrics:
- **Accuracy**: ~85-95% (on simulated data)
- **Precision**: High precision for both classes
- **Recall**: Balanced detection rate
- **F1-Score**: Optimized for both normal and attack traffic

*Note: Performance varies based on dataset and parameter tuning*

## 🖼️ Screenshots

### Dashboard Overview
![Dashboard](https://via.placeholder.com/800x400/4A90E2/FFFFFF?text=Dashboard+Overview)

### Live Detection
![Live Detection](https://via.placeholder.com/800x400/50C878/FFFFFF?text=Live+Traffic+Detection)

### Model Performance
![Performance Metrics](https://via.placeholder.com/800x400/E2A84A/FFFFFF?text=Performance+Metrics)

*Screenshots will be added after deployment*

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
