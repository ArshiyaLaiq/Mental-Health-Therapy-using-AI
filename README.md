# Mental Health Therapy using AI
## Project Overview
Mental Health Therapy using AI is a Final Year Academic Project developed using Python, Flask, Machine Learning, and Deep Learning.
The project explores the use of artificial intelligence techniques for mental health-related analysis through a web-based application. It includes text-based emotion analysis, facial emotion classification, mental health screening, and chatbot functionality.
## Key Features
- **Text Analysis:** Analyzes user-entered text using a trained machine learning model.
- **Facial Emotion Analysis:** Accepts an uploaded facial image and predicts an emotion class.
- **Mental Health Screening:** Uses a trained screening model to generate predictions and associated probabilities.
- **Chatbot:** Includes chatbot functionality with risk-level and severity-related logic.
- **Web Interface:** Provides a Flask-based interface for accessing the application's features.
## Technologies Used
- Python
- Flask
- PyTorch
- Torchvision
- Scikit-learn
- NumPy
- Pandas
- Joblib
- Pillow
- Matplotlib
- IPython
- HTML and CSS
## Project Structure
```text
Mental_Health/
|
|-- data/
|   |-- depression_anxiety_data.csv
|   |-- tweet_emotions.csv
|
|-- images/
|   |-- train/
|   |-- val/
|
|-- models/
|   |-- deep_ann_model.pth
|   |-- screen_classes.json
|   |-- screen_model.joblib
|   |-- text_model.joblib
|
|-- static/
|   |-- imml.jpg
|   |-- style.css
|
|-- templates/
|   |-- Compliance.html
|   |-- Facial.html
|   |-- Overview.html
|   |-- Screen.html
|   |-- Text_voice.html
|
|-- app.py
|-- classification_model.py
|-- cnnmodel.py
|-- cnn_model.pth
|-- deppann.py
|-- preprocessing.py
|-- train_screen_model.py
|-- train_text_model.py
|-- requirements.txt
|-- .gitignore
|-- README.md
```
## Installation and Setup
### 1. Clone the repository
```bash
git clone https://github.com/ArshiyaLaiq/Mental-Health-Therapy-using-AI.git
```
### 2. Navigate to the project directory
```bash
cd Mental-Health-Therapy-using-AI
```
### 3. Create a virtual environment
```bash
python -m venv .venv
```
### 4. Activate the virtual environment (Windows)
```bash
.venv\Scripts\activate
```
### 5. Install dependencies
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```
### 6. Run the application
```bash
python app.py
```
Open the local address displayed in the terminal in your web browser.
## Models and Datasets
The project includes trained machine learning and deep learning models, along with datasets used for model development and application functionality.
## Project Type
Final Year Academic Project
## Author
Arshiya Laiq
## GitHub Repository
https://github.com/ArshiyaLaiq/Mental-Health-Therapy-using-AI
## Disclaimer
This project is developed for academic and educational purposes only. Its predictions are not clinical diagnoses and should not be used as a substitute for professional mental health care.
