# Local LLM Chatbot

A locally running AI chatbot built using **Python, Streamlit, Ollama, and Llama 3.2 (1B)**. This project allows users to interact with an AI language model through a simple web-based chat interface without depending on cloud-based AI services.

## Features

- Interactive chatbot interface built with Streamlit.
- Powered by the Llama 3.2 (1B) language model.
- Runs locally using Ollama.
- Generates responses to user questions.
- Simple and beginner-friendly interface.
- Keeps AI processing on the local machine.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Streamlit | Frontend and web interface |
| Ollama | Runs the local AI model |
| Llama 3.2 (1B) | Language model |

## Project Structure

```text
LLM-ChatBot-clean/
│
├── app.py
├── requirements.txt
├── README.md
├── response_time_results.md
├── screenshots/
│   ├── chatbot_homepage.png
│   ├── chatbot_answer.png
│   ├── ram_usage.png
│   └── workflow_diagram.png
│
└── .venv/
```

**Note:** The `.venv` folder is created locally and should not be uploaded to GitHub.

## Prerequisites

Before running the project, install:

1. Python
2. Ollama
3. Visual Studio Code (recommended)

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd LLM-ChatBot-clean
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 5: Install Dependencies

```bash
python -m pip
