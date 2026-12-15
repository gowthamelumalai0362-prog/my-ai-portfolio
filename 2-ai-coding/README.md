
# 🤖 AI-Powered Invoice and Email Data Extraction

## 📌 Project Overview

An AI-powered data extraction application developed using Python,
Streamlit, and Groq API. It converts unstructured invoice and email
content into structured JSON data using a Large Language Model (LLM).

## 🎯 Objectives

- Extract important information from unstructured text.
- Convert invoice and email content into valid JSON.
- Automate manual data extraction.
- Improve data processing efficiency.
- Validate AI-generated JSON responses.

## 🛠️ Technologies Used

- Python
- Streamlit
- Groq API
- GPT-OSS 120B
- JSON
- GitHub

## ✨ Features

- User-friendly Streamlit interface.
- AI-powered information extraction.
- Automatic JSON validation.
- Retry mechanism with up to 3 attempts.
- Structured JSON output.
- Extraction result logging in day3.md.

## 📊 Extracted Fields

| Field | Description |
|-------|-------------|
| Vendor | Name of the vendor |
| Date | Invoice or transaction date |
| Total Amount | Total invoice amount |
| Currency | Currency used |
| Line Items | List of products or services |

## ⚙️ Application Workflow

```mermaid
flowchart TD
    A[User Input] --> B[Streamlit Interface]
    B --> C[Groq API]
    C --> D[GPT-OSS 120B Model]
    D --> E[JSON Validation]
    E --> F{Valid JSON?}
    F -->|Yes| G[Display JSON Output]
    F -->|No| H[Retry up to 3 Attempts]
    H --> C
    G --> I[Save Result in day3.md]
```

## 📸 Project Screenshots

### Screenshot 1

![Screenshot 1](WhatsApp%20Image%202026-12-05%20at%201.02.54%20PM.jpeg)

### Screenshot 2

![Screenshot 2](WhatsApp%20Image%202026-12-05%20at%2012.58.02%20PM.jpeg)

### Screenshot 3

![Screenshot 3](WhatsApp%20Image%202026-12-05%20at%2012.59.26%20PM.jpeg)

## 🚀 How to Run the Project

### Step 1: Install Dependencies

```bash
pip install streamlit groq
```

### Step 2: Configure API Key

Set your GROQ_API_KEY using an environment variable
or Streamlit secrets.

### Step 3: Run the Application

```bash
streamlit run "file extractions.py"
```

## 📚 Learning Outcomes

- Integration of Large Language Models with Python.
- Prompt engineering techniques.
- API integration using Groq.
- JSON parsing and validation.
- Error handling and retry mechanisms.
- Streamlit application development.

## 📝 Conclusion

This project demonstrates how artificial intelligence can automate
data extraction from unstructured invoices and emails, reducing
manual effort and improving productivity.

## 👨‍💻 Developer

**Gowtham E**

AI Coding | Python | Generative AI
