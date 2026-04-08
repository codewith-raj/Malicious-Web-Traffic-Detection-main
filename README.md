# Malicious Web Traffic Detection
Deployed link : https://malicious-traffic-detection.streamlit.app/
## Overview
This project provides tools for detecting malicious web traffic by analyzing proxy logs and identifying suspicious patterns using LSTM. It consists of two main components:

1. **Kibana Automation Tool**: Automates the process of extracting CSV reports from Kibana dashboards
2. **Network Anomaly Detection System**: A Streamlit web application that analyzes proxy logs to detect anomalous traffic patterns and connections to known malicious domains

## Features

### Kibana Automation
- Automated navigation through Kibana interface
- CSV report generation and download
- Detailed logging for troubleshooting

### Network Anomaly Detection
- Upload and process proxy logs and malicious domain lists
- Machine learning-based anomaly detection using LSTM neural networks
- Visual representation of traffic patterns and anomalies
- Downloadable reports of detected suspicious IPs

## Requirements
All dependencies are listed in the `requirements.txt` file. Install them using:

```
pip install -r requirements.txt
```

## Usage

### Kibana Automation
Run the Kibana automation script to download proxy logs:

```
python kibana_automation.py
```

Make sure to update the `BASE_URL` and `DOWNLOAD_DIR` variables in the script to match your environment.

### Network Anomaly Detection
Launch the Streamlit web application:

```
streamlit run test2.py
```

Then follow these steps in the web interface:
1. Upload your proxy logs (CSV format)
2. Upload a list of known malicious domains (TXT format)
3. Adjust the anomaly threshold as needed
4. Click "Start Detection" to begin the analysis

## Data Files
- `PROXY_Jan_to_May 2025_Malicious_Domain.txt`: List of known malicious domains
- `cleaned_proxy_logs - Copy.csv`: Sample proxy log data

## Project Structure
- `kibana_automation.py`: Script for automating Kibana report extraction
- `test2.py`: Streamlit web application for anomaly detection
- `requirements.txt`: List of required Python packages

