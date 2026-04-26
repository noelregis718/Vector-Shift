# Vector Shift

A powerful tool for managing and shifting vectors in complex pipelines.

## Author
**Noel Regis**
- Email: [noelregis718@gmail.com](mailto:noelregis718@gmail.com)
- GitHub: [noelregis718](https://github.com/noelregis718)

## Project Overview
This project consists of a React-based frontend and a FastAPI-based backend designed to handle pipeline parsing and DAG validation.

### Features
- **Frontend**: Interactive pipeline builder using ReactFlow.
- **Backend**: FastAPI server for processing pipeline structures and ensuring they are Directed Acyclic Graphs (DAGs).

## Getting Started

### Prerequisites
- Node.js (v16+)
- Python 3.8+

### Installation

#### Backend
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
3. Activate the virtual environment:
   - **Windows**: `venv\Scripts\activate`
   - **Mac/Linux**: `source venv/bin/activate`
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Start the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```

#### Frontend
1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install packages:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm start
   ```

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
