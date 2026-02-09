# Recomenda - Book Recommender System

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.0+-red.svg)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Latest-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A production-ready machine learning application that delivers personalized book recommendations using collaborative filtering. Built with a modular architecture following industry best practices for ML pipelines.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Project Architecture](#project-architecture)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Recomenda is a collaborative filtering-based recommendation system that suggests books to users based on their preferences and the preferences of similar users. The system utilizes the K-Nearest Neighbors (KNN) algorithm to identify books similar to a user's selection and provides an interactive web interface built with Streamlit.

### What Makes This Project Stand Out

- **Production-Grade Architecture**: Modular design with separate components for data ingestion, validation, transformation, and model training
- **End-to-End ML Pipeline**: Automated pipeline from raw data to deployment
- **Interactive User Interface**: Streamlit-based interface with book posters and recommendations
- **Docker Support**: Containerized application for seamless deployment
- **Cloud-Ready**: Pre-configured for AWS EC2 deployment
- **Comprehensive Logging**: Custom logging and exception handling throughout the application

---

## Key Features

### Core Functionality

- **Personalized Recommendations**: Provides 5 book suggestions based on user's selected book
- **Visual Interface**: Displays book covers alongside recommendations
- **Trainable Model**: Retrain the recommendation model directly from the UI
- **Collaborative Filtering**: Leverages user ratings and interactions for accurate predictions
- **Real-Time Inference**: Fast recommendation generation using pre-trained models

### Technical Features

- **Modular ML Pipeline**: 
  - Data Ingestion: Automated data loading and preprocessing
  - Data Validation: Schema validation and data quality checks
  - Data Transformation: Feature engineering and data preparation
  - Model Training: KNN-based collaborative filtering model
  
- **Configuration Management**: YAML-based configuration for easy customization
- **Exception Handling**: Robust error handling with custom exception classes
- **Logging System**: Comprehensive logging for debugging and monitoring
- **Serialization**: Efficient model and data serialization using pickle

---

## Project Architecture

The project follows a modular architecture pattern with clear separation of concerns:

```
books_recommender/
├── components/          # Individual pipeline stages
│   ├── stage_00_data_ingestion.py
│   ├── stage_01_data_validation.py
│   ├── stage_02_data_transformation.py
│   └── stage_03_model_trainer.py
├── config/             # Configuration management
├── entity/             # Data classes and entities
├── pipeline/           # Training and prediction pipelines
├── logger/             # Custom logging
├── exception/          # Custom exception handling
└── utils/              # Utility functions
```

### Pipeline Workflow

1. **Configuration Loading** (`config.yaml`) - Defines all parameters and settings
2. **Entity Classes** - Define data structures and models
3. **Configuration Management** (`config/configuration.py`) - Manages application settings
4. **Components** - Execute individual pipeline stages sequentially
5. **Pipeline Orchestration** - Coordinates the complete training workflow
6. **Main Application** (`app.py`) - Streamlit UI for user interaction and inference

---

## Technology Stack

| Category | Technologies |
|----------|-------------|
| **Language** | Python 3.7+ |
| **ML/Data Science** | scikit-learn, pandas, numpy |
| **Web Framework** | Streamlit |
| **Configuration** | PyYAML |
| **Deployment** | Docker, AWS EC2 |
| **Model Serialization** | Pickle |

---

## Getting Started

### Prerequisites

- Python 3.7 or higher
- Conda or virtualenv (recommended)
- Git

### Local Development Setup

#### Step 1: Clone the Repository

```bash
git clone https://github.com/entbappy/End-to-End-Book-Recommender-System.git
cd Recomenda
```

#### Step 2: Create a Virtual Environment

**Using Conda:**
```bash
conda create -n books python=3.7.10 -y
conda activate books
```

**Using venv:**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

#### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

#### Step 4: Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

### Using the Application

1. **Initial Setup - Train the Model**:
   - Click the "Train Recommender System" button
   - Wait for the training process to complete
   - The system will process the data and train the KNN model

2. **Getting Recommendations**:
   - Select a book from the dropdown menu
   - Click "Show Recommendation"
   - View 5 recommended books with their cover images

---

## Deployment

### Docker Deployment

#### Build Docker Image

```bash
docker build -t recomenda:latest .
```

#### Run Container Locally

```bash
docker run -d -p 8501:8501 recomenda:latest
```

### AWS EC2 Deployment

#### Step 1: Launch an EC2 Instance

- Use Ubuntu 20.04 LTS or later
- Configure security group to allow inbound traffic on port 8501
- Ensure you have SSH access configured

#### Step 2: SSH into Instance and Install Docker

```bash
# Update system packages
sudo apt-get update -y
sudo apt-get upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
```

#### Step 3: Deploy the Application

```bash
# Clone the repository
git clone <your-repository-url>
cd Recomenda

# Build Docker image
docker build -t recomenda:latest .

# Run the container
docker run -d -p 8501:8501 recomenda:latest
```

#### Step 4: Access the Application

Navigate to `http://<your-ec2-public-ip>:8501` in your web browser.

### Docker Hub Deployment (Optional)

```bash
# Login to Docker Hub
docker login

# Tag the image
docker tag recomenda:latest <your-dockerhub-username>/recomenda:latest

# Push to Docker Hub
docker push <your-dockerhub-username>/recomenda:latest

# Pull and run on any machine
docker pull <your-dockerhub-username>/recomenda:latest
docker run -d -p 8501:8501 <your-dockerhub-username>/recomenda:latest
```

---

## Project Structure

```
Recomenda/
│
├── app.py                      # Main Streamlit application
├── main.py                     # Training pipeline runner
├── setup.py                    # Package setup configuration
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Docker configuration
├── .dockerignore              # Docker ignore patterns
├── config.yaml                # Application configuration
│
├── books_recommender/         # Main package
│   ├── components/            # Pipeline components
│   │   ├── stage_00_data_ingestion.py
│   │   ├── stage_01_data_validation.py
│   │   ├── stage_02_data_transformation.py
│   │   └── stage_03_model_trainer.py
│   ├── config/                # Configuration management
│   ├── entity/                # Data entities
│   ├── pipeline/              # Pipeline orchestration
│   ├── logger/                # Custom logging
│   ├── exception/             # Exception handling
│   └── utils/                 # Utility functions
│
├── artifacts/                 # Generated artifacts (models, processed data)
├── notebook/                  # Jupyter notebooks for experimentation
└── templates/                 # Template files and serialized objects
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Author

**Boktiar Ahmed Bappy**
- Email: entbappy73@gmail.com
- GitHub: [@entbappy](https://github.com/entbappy)



**If you find this project useful, please consider giving it a star on GitHub!**







