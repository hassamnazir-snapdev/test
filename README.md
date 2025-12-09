# AI Contract Review Service

This project is an AI-powered service to automate the initial contract review and redlining process.

## Technology Stack

- **Frontend:** Next.js, TypeScript, Tailwind CSS, shadcn/ui
- **Backend:** Python, FastAPI
- **Database:** MongoDB

## Setup Instructions

### Backend

1.  Navigate to the `backend` directory:
    ```bash
    cd backend
    ```
2.  Create and activate a Python virtual environment:
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
3.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
4.  Create a `.env` file and add the `DATABASE_URL`:
    ```
    DATABASE_URL="your_mongodb_connection_string"
    ```
5.  Run the backend server:
    ```bash
    uvicorn app.main:app --reload
    ```

### Frontend

1.  Navigate to the `frontend` directory:
    ```bash
    cd frontend
    ```
2.  Install the required dependencies:
    ```bash
    npm install
    ```
3.  Run the frontend server:
    ```bash
    npm run dev
    ```


<!-- This is a test comment to check push permissions. -->
