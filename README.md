# LLM Evaluator – AI Resume Analyzer

## 1. Project Overview

LLM Evaluator is an AI-powered Resume Analyzer that evaluates candidates' resumes against a given Job Description (JD).

It uses Large Language Models (LLMs) to extract structured information from job descriptions and resumes, compare candidate profiles, and generate matching scores.

The project helps recruiters identify suitable candidates based on skills, education, experience, and job requirements.

## 2. Technologies Used

- Python
- Groq API
- LLM (openai/gpt-oss-120b)
- Pydantic
- JSON
- PyPDF
- Python-DOCX
- python-dotenv

## 3. Project Features

- Extract structured information from Job Descriptions.
- Convert unstructured text into structured JSON.
- Validate extracted data using Pydantic models.
- Read resumes in PDF and DOCX formats.
- Extract candidate details such as name, email, phone, skills, education, and experience.
- Compare resumes with Job Descriptions using an LLM.
- Generate candidate matching scores (0–100).
- Identify matching and missing skills.
- Rank candidates based on matching scores.
- Display Top 2 and Lowest 2 candidates.

## 4. Project Structure

```text
06_MiniProject/
│
├── main.py
├── README.md
│
└── resumes/
    ├── resume1.pdf
    ├── resume2.pdf
    └── resume3.docx
```

## 5. How It Works

1. A Job Description is provided to the LLM.
2. The LLM extracts job requirements into structured JSON.
3. Pydantic validates the extracted job information.
4. PDF/DOCX resumes are read and converted into text.
5. The LLM extracts structured candidate information.
6. Candidate information is compared with job requirements.
7. The LLM generates a matching score and evaluation details.
8. Candidates are ranked according to their scores.

## 6. Installation

Install the required libraries:

```bash
uv pip install groq python-dotenv pydantic pypdf python-docx
```

## 7. Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your API key to GitHub.

## 8. Run the Project

```bash
uv run python 01_AI_LEARNING/06_MiniProject/main.py
```

## 9. Learning Outcomes

Through this project, I learned:

- Working with LLM APIs.
