# T5 Text Summarizer

An AI-powered abstractive text summarization web application built using **FastAPI**, **Hugging Face Transformers**, and **PyTorch**. The application leverages a fine-tuned **T5 Transformer** model to generate concise summaries from long-form text through an intuitive web interface.

## Demo

**Live Demo:** # T5 Text Summarizer

An AI-powered abstractive text summarization web application built using **FastAPI**, **Hugging Face Transformers**, and **PyTorch**. The application leverages a fine-tuned **T5 Transformer** model to generate concise summaries from long-form text through an intuitive web interface.

## Demo

**Live Demo:** https://t5-text-summariser-production.up.railway.app/

---

## Features

- AI-powered abstractive text summarization
- Fine-tuned T5 Transformer model
- FastAPI REST API backend
- Clean and responsive web interface
- Real-time inference
- Model hosted on Hugging Face
- Cloud deployment using Railway
- Cross-platform support (CPU, CUDA, Apple MPS)

---

## Project Architecture

```
                 User
                   │
                   ▼
          HTML / CSS Frontend
                   │
                   ▼
             FastAPI Backend
                   │
                   ▼
      Hugging Face Model Hub
                   │
                   ▼
        Fine-Tuned T5 Transformer
```

---

## Tech Stack

### Backend
- FastAPI
- Python
- Jinja2

### Machine Learning
- Hugging Face Transformers
- T5 Transformer
- PyTorch

### Deployment
- Railway
- Hugging Face Model Hub

### Other Libraries
- SentencePiece
- Accelerate
- SafeTensors

---

## Folder Structure

```
Text_Summarizer_App/
│
├── app.py
├── requirements.txt
├── Procfile
├── README.md
├── .gitignore
│
├── templates/
│   └── index.html
│
└── saved_summary_model/
```

> **Note:** During deployment, the model is loaded directly from Hugging Face instead of the local folder.

---

## Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

cd YOUR_REPOSITORY
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
uvicorn app:app --reload
```

Open your browser

```
http://127.0.0.1:8000
```

---

## API Endpoint

### Summarize Text

**POST**

```
/summarize/
```

### Request

```json
{
    "dialogue": "Enter your text here..."
}
```

### Response

```json
{
    "summary": "Generated summary..."
}
```

---

## Model

The summarization model is hosted on Hugging Face.

Model Repository:

https://huggingface.co/SubodhKumarSahu2826/t5-text-summarizer

---

## Deployment

The application is deployed using:

- Railway (Backend Hosting)
- Hugging Face Model Hub (Model Hosting)

This approach avoids GitHub's file size limitations by downloading the model during application startup.

---

## Future Improvements

- Batch summarization
- PDF document summarization
- Upload text files
- Adjustable summary length
- Copy-to-clipboard functionality
- Download summary as PDF
- User authentication
- Docker support
- CI/CD pipeline

---

## Features

- AI-powered abstractive text summarization
- Fine-tuned T5 Transformer model
- FastAPI REST API backend
- Clean and responsive web interface
- Real-time inference
- Model hosted on Hugging Face
- Cloud deployment using Railway
- Cross-platform support (CPU, CUDA, Apple MPS)

---

## Project Architecture

```
                 User
                   │
                   ▼
          HTML / CSS Frontend
                   │
                   ▼
             FastAPI Backend
                   │
                   ▼
      Hugging Face Model Hub
                   │
                   ▼
        Fine-Tuned T5 Transformer
```

---

## Tech Stack

### Backend
- FastAPI
- Python
- Jinja2

### Machine Learning
- Hugging Face Transformers
- T5 Transformer
- PyTorch

### Deployment
- Railway
- Hugging Face Model Hub

### Other Libraries
- SentencePiece
- Accelerate
- SafeTensors

---

## Folder Structure

```
Text_Summarizer_App/
│
├── app.py
├── requirements.txt
├── Procfile
├── README.md
├── .gitignore
│
├── templates/
│   └── index.html
│
└── saved_summary_model/
```

> **Note:** During deployment, the model is loaded directly from Hugging Face instead of the local folder.

---

## Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

cd YOUR_REPOSITORY
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
uvicorn app:app --reload
```

Open your browser

```
http://127.0.0.1:8000
```

---

## API Endpoint

### Summarize Text

**POST**

```
/summarize/
```

### Request

```json
{
    "dialogue": "Enter your text here..."
}
```

### Response

```json
{
    "summary": "Generated summary..."
}
```

---

## Model

The summarization model is hosted on Hugging Face.

Model Repository:

https://huggingface.co/SubodhKumarSahu2826/t5-text-summarizer

---

## Deployment

The application is deployed using:

- Railway (Backend Hosting)
- Hugging Face Model Hub (Model Hosting)

This approach avoids GitHub's file size limitations by downloading the model during application startup.

---

## Future Improvements

- Batch summarization
- PDF document summarization
- Upload text files
- Adjustable summary length
- Copy-to-clipboard functionality
- Download summary as PDF
- User authentication
- Docker support
- CI/CD pipeline

