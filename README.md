# Applied AI – Customer Dispute Analyzer

An AI-powered customer complaint classification and dispute analysis system built with Python, Google's Gemini API, Pydantic, and FastAPI.

The system processes unstructured customer complaints, extracts relevant information, classifies the nature of each complaint, and converts the results into structured, validated data that can be consumed by other applications.

## Overview

Customer complaints are often submitted as unstructured messages, making them difficult to organize, analyze, and process consistently.

This project explores how Large Language Models (LLMs) can be integrated into backend applications to automate complaint classification and information extraction.

Instead of relying entirely on manually written classification rules, the system uses an AI model to interpret customer messages and generate structured information. Pydantic validates the generated data, while FastAPI exposes the functionality through an API endpoint.

## Key Features

- **AI-powered complaint classification:** Uses Google's Gemini API to interpret customer messages and identify the nature of a dispute.
- **Structured information extraction:** Extracts relevant information, including customer details, issue descriptions, disputed amounts, and supporting evidence.
- **Structured output validation:** Uses Pydantic to validate AI-generated data against a predefined schema.
- **Risk assessment:** Classifies disputes into risk levels: Low, Medium, and High.
- **REST API:** Uses FastAPI to expose the analysis functionality to external applications.
- **Asynchronous processing:** Uses Python's asynchronous programming capabilities when communicating with the AI service.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini API | AI-powered complaint analysis |
| Pydantic | Data validation and structured outputs |
| FastAPI | Backend API development |
| Uvicorn | ASGI server |
| python-dotenv | Environment variable management |

## How It Works

The application follows this general processing flow:

1. **Customer Input:** A customer submits a complaint through the API.
2. **AI Processing:** The complaint is sent to the Gemini API for interpretation and analysis.
3. **Information Extraction:** The AI identifies the relevant dispute information and returns structured data.
4. **Data Validation:** Pydantic validates the generated response against the application's predefined schema.
5. **API Response:** FastAPI returns the validated information as structured JSON.

## Extracted Information

The system is designed to identify information such as:

- Customer name
- Issue type
- Issue description
- Disputed amount
- Available evidence
- Missing information
- Risk level

## Getting Started

### Prerequisites

- Python 3.10 or later
- A Google Gemini API key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/akinosho-oluwatimilehin/applied-ai-phase1.git
```

### 2. Navigate to the Project Directory

```bash
cd applied-ai-phase1
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Replace `your_gemini_api_key` with your actual API key.

Do not commit your `.env` file or expose your API key publicly.

### 6. Start the API Server

```bash
uvicorn main:app --reload
```

The API should be available at:

```text
http://127.0.0.1:8000
```

FastAPI's interactive documentation is available at:

```text
http://127.0.0.1:8000/docs
```

## API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| POST | `/Document` | Analyzes a customer complaint and returns structured dispute information. |

## Project Objective

This project is part of my journey into Applied AI, focusing on integrating Large Language Models into practical software applications.

It demonstrates how AI capabilities can be combined with backend engineering, structured outputs, data validation, and API development to solve real-world business problems.

## Future Improvements

- Integrate persistent database storage for validated dispute records.
- Introduce authentication and authorization.
- Improve classification accuracy through evaluation and testing.
- Add monitoring and logging for AI-generated responses.
- Build a frontend interface for submitting and reviewing customer complaints.

## Author

**Oluwatimilehin Kazeem**

Computer Science Undergraduate | Software Developer | Applied AI Learner

- GitHub: [akinosho-oluwatimilehin](https://github.com/akinosho-oluwatimilehin)

---

*This project is part of my Applied AI learning journey.*
