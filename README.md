# AI Experts Assignment (Python)

This repository contains the implementation and automated tests for the **AI Experts Python Assignment**. The project can be executed locally using a Python virtual environment or within a Docker container.

---

## Project Structure

```
.
├── app/               # Application source code
├── tests/             # Test suite
├── Dockerfile         # Docker configuration
├── requirements.txt   # Python dependencies
├── README.md
└── EXPLANATION.md     # Implementation explanation
```

---

## Running Tests Locally

Follow the steps below to set up a Python virtual environment and run the tests.

### 1. Create a Virtual Environment

From the repository root directory:

```bash
python -m venv .venv
```

### 2. Activate the Virtual Environment

**Windows (CMD):**

```cmd
.venv\Scripts\activate
```

**macOS / Linux / Git Bash:**

```bash
source .venv/bin/activate
```

### 3. Upgrade pip

```bash
pip install --upgrade pip
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run Tests

```bash
python -m pytest -v
```

---

## Running Tests with Docker

You can also run the project inside a Docker container to ensure a consistent execution environment.

### 1. Build the Docker Image

From the repository root directory:

```bash
docker build -t ai-experts-assignment-3 .
```

### 2. Run the Container

```bash
docker run --rm ai-experts-assignment-3
```

The container will automatically execute the test suite.

---

## Requirements

- Python 3.9 or later
- Docker (optional, for containerized execution)