# Student Services AI

## 📌 Project Description

Student Services AI is a Python-based project that uses AI agents, LangGraph, and FastAPI to support student services and college-related tasks.

The project demonstrates college policy question answering, refund approval workflows, secure and vulnerable AI agents, and student service API endpoints.

## 🚀 Features

- FastAPI application for student services.
- College Policy RAG for retrieving information from college policy documents.
- Refund Approval using LangGraph human-in-the-loop functionality.
- Secure AI Agent demonstration.
- Vulnerable AI Agent demonstration.
- Triage Agent for student ticket classification.
- Docker support for application deployment.

## 🛠️ Technologies Used

- Python
- FastAPI
- LangGraph
- MCP (Model Context Protocol)
- Docker
- Git
- GitHub

## 📂 Project Structure

```text
SP/
│
├── data/
│   └── college_policy.txt
│
├── docs/
│
├── src/
│   ├── app.py
│   ├── college_rag.py
│   ├── refund_approval.py
│   ├── secure_agent.py
│   ├── triage.py
│   └── vulnerable_agent.py
│
├── tests/
│
├── .gitignore
├── Dockerfile
├── requirements.txt
└── test_ai.py
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to Project Folder

```bash
cd SP
```

### Step 3: Check Python Version

```bash
python --version
```

### Step 4: Create Virtual Environment

```bash
python -m venv venv
```

### Step 5: Activate Virtual Environment

For Linux / Google Cloud Shell:

```bash
source venv/bin/activate
```

For Windows:

```bash
venv\Scripts\activate
```

### Step 6: Upgrade pip

```bash
python -m pip install --upgrade pip
```

### Step 7: Install Required Dependencies

```bash
pip install -r requirements.txt
```

### Step 8: Configure Environment Variables

Create a `.env` file if your application requires API keys.

```bash
nano .env
```

Add the environment variables required by your application, for example:

```text
GEMINI_API_KEY=your_api_key_here
```

Do not upload `.env` to GitHub.

## ▶️ Run the FastAPI Application

From the project root directory:

```bash
uvicorn src.app:app --host 0.0.0.0 --port 8000
```

Open API documentation:

```text
http://localhost:8000/docs
```

### Available API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check application status |
| GET | `/courses` | Display available courses |

## 🤖 Run Individual Python Agents

Run these commands from the project root:

```bash
python src/college_rag.py
```

```bash
python src/refund_approval.py
```

```bash
python src/secure_agent.py
```

```bash
python src/vulnerable_agent.py
```

```bash
python src/triage.py
```

These scripts may require additional configuration or input depending on their implementation.

## 🧪 Run Tests

If your project uses pytest:

Install pytest:

```bash
pip install pytest
```

Run tests:

```bash
pytest
```

Run a specific test file:

```bash
pytest test_ai.py
```

## 🐳 Docker Setup

### Step 1: Build Docker Image

```bash
docker build -t student-services-ai .
```

### Step 2: Run Docker Container

```bash
docker run -d -p 8000:8000 --name student-services-container student-services-ai
```

### Step 3: Check Running Containers

```bash
docker ps
```

### Step 4: View Container Logs

```bash
docker logs student-services-container
```

### Step 5: Stop Container

```bash
docker stop student-services-container
```

### Step 6: Remove Container

```bash
docker rm student-services-container
```

## 📤 GitHub Commands

Check Git status:

```bash
git status
```

Add project files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Update Student Services AI project"
```

Push changes:

```bash
git push origin main
```

## 📌 Important Notes

- Python and pip must be installed.
- Install dependencies using requirements.txt.
- Configure required API keys in the `.env` file.
- Keep API keys and sensitive information private.
- Docker must be installed to run Docker commands.
- Keep college policy documents inside the data folder.

## 👩‍💻 Project Information

**Project Name:** Student Services AI

**Project Type:** Python, AI Agents and API Development

**Purpose:** Educational and learning project.

## 📄 License

This project is created for educational and learning purposes.
