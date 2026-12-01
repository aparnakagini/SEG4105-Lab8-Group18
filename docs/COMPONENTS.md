# Software Components

## 1. Component Inventory

| Component / Module | Directory / File Path | Primary Responsibility | Key Dependencies |
|---|---|---|---|
| Web Application | app.py | Initializes the Flask application and handles HTTP requests | Python, Flask |
| Home Route | app.py | Processes requests to the root endpoint and returns a welcome message | Flask routing |
| Dependency Manifest | requirements.txt | Specifies the required Python dependencies | pip, Flask |

## 2. External Interfaces & APIs

- **Input Interfaces:** HTTP GET requests to the root endpoint (/).
- **Output Interfaces:** HTTP responses containing the Group 18 welcome message.
- **Runtime Interface:** The application listens on port 5000 by default.
- **Data Storage:** No database or persistent storage is required.
