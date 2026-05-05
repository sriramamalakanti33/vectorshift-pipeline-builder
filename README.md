# vectorshift-pipeline-builder

# Pipeline Builder (VectorShift Assignment)

## What it does
A drag-and-drop pipeline builder where users can:
- Add nodes (Input, Text, LLM, Output)
- Connect nodes visually
- Submit pipeline to backend
- Validate if pipeline is a DAG

## Key Features
- Reusable BaseNode abstraction
- Dynamic Text Node (auto-resize + {{variable}} handles)
- Zustand state management
- React Flow for graph UI
- FastAPI backend for DAG validation

## How to run

### Frontend
cd frontend
npm install
npm start

### Backend
cd backend
python -m uvicorn main:app --reload

## Example
Input → Text → Output → Submit → Shows:
Nodes, Edges, DAG validation
