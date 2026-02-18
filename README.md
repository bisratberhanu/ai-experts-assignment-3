# AI Experts Assignment (Python)

This project contains a simple HTTP client implementation with OAuth2 token handling.

## Requirements

- Python 3.9+
- Docker

## Setup & Running Tests Locally

1.  **Install dependencies:**
    It is recommended to use a virtual environment.

    ```bash
    pip install -r requirements.txt
    ```

2.  **Run tests:**
    ```bash
    pytest -v
    ```

## Setup & Running Tests with Docker

The project includes a `Dockerfile` that sets up a clean environment and runs the tests.

1.  **Build the Docker image:**

    ```bash
    docker build -t app-test .
    ```

2.  **Run the tests in the container:**
    ```bash
    docker run --rm app-test
    ```

## Project Structure

- `app/`: Application source code (`http_client.py`, `tokens.py`).
- `tests/`: Test suite (`test_http_client.py`, `conftest.py`).
- `Dockerfile`: Configuration for building the Docker image.
- `requirements.txt`: Python dependencies.
- `Explanation.md`: Explanation of the bug fix.
