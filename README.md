# Document AI Assistant

**Author:** Whitney Story  
**Course:** MSIS 5193 - Programming for Data Science  
**Assignment:** Project 2

## Project Overview

A web-based LLM application that allows users to ask general questions, analyze uploaded documents, and generate alphabetical abbreviation indexes from research articles.

## Live Application

[Launch Document AI Assistant](https://whitney-document-ai.streamlit.app)

## Groq API Key Setup

A Groq API key is required to generate AI responses. Free API access is available subject to usage limits.

1. Visit https://console.groq.com/.
2. Sign in or create a free account.
3. Navigate to https://console.groq.com/keys.
4. Click **Create API Key**.
5. Name the key "Document AI Assistant."
6. Create and copy the API key.
7. Open the live application.
8. Paste the API key into the password-protected field under **AI Configuration** in the left sidebar.

## How to Use the Application

### General Question Answering

1. Select General Question Answering.
2. Enter a question.
3. Optionally upload a document.
4. Click Generate Response.
5. View or download the generated response.

### Abbreviation Extraction

1. Select Abbreviation Extraction.
2. Upload a research article.
3. Click Generate Response.
4. View or download the alphabetical abbreviation index.

## Supported File Types

- PDF
- TXT
- DOCX
- HTML
- HTM

## Technologies Used

- Python
- Streamlit
- GroqCloud API
- GPT-OSS-20B
- PyPDF
- Python-docx
- BeautifulSoup
- Requests
- Regular expressions

## Application Features

- General question answering
- Document-based question answering
- Large document chunking
- Automated abbreviation extraction
- Duplicate removal and alphabetical sorting
- Downloadable AI responses
- Password-protected API key input

## Limitations

- Free-tier API rate limits may increase processing time.
- Large documents may take several minutes to analyze.
- AI-generated responses may contain inaccuracies or incomplete information.
- Scanned PDFs without readable text are not supported.

## Deployment

The application is hosted on Streamlit Community Cloud. No local software installation is required.

For security purposes, users must supply their own Groq API key.

