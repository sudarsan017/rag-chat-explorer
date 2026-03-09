# Rag Chat explorer

Full-stack AI application with a React frontend and Next.js backend.
The application uses a vector database to store and retrieve semantic data and integrates with an AI API to generate intelligent responses.

## Tech Stack

**Frontend**

* React.js

**Backend**

* Next.js

**Database**

* Pinecone (Vector Database)

**AI Integration**

* Google Gemini API

## Architecture Overview

Frontend (React.js) communicates with the backend (Next.js API routes).
The backend processes requests, generates embeddings, retrieves relevant vectors from Pinecone, and uses the Gemini API to generate responses.

```
React Frontend
      |
      v
Next.js Backend (API)
      |
      v
Pinecone Vector Database
      |
      v
Gemini AI API
```

## Setup Instructions

### 1. Clone the Repository

```
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Backend Setup

```
cd backend
npm install
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```
cd frontend
npm install
npm start
```

## Environment Variables

Create a `.env` file in the backend folder.

```
PINECONE_API_KEY=your_pinecone_key
PINECONE_INDEX_NAME=your_index_name
GEMINI_API_KEY=your_gemini_api_key
```

## Features

* AI-powered responses using Gemini
* Semantic search using Pinecone vector database
* Full-stack architecture with React and Next.js
* Modular API design for scalable AI workflows

## Future Improvements

* Authentication and user sessions
* Conversation history storage
* Advanced RAG pipeline improvements
* UI enhancements

## License

This project is for learning and experimentation purposes.
