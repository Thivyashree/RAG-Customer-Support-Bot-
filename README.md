<div align="center">

# 🤖 Enterprise AI Customer Support Bot

### **Full-Stack AI Solution with RAG Architecture & Real-Time Chat**

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Groq](https://img.shields.io/badge/Groq-000000?style=for-the-badge&logo=groq&logoColor=white)](https://groq.com/)
[![RAG](https://img.shields.io/badge/RAG-Architecture-blue?style=for-the-badge)](https://arxiv.org/abs/2005.11401)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)

*A sophisticated customer support automation platform leveraging cutting-edge AI technologies for intelligent, context-aware responses.*

</div>

## 🎖️ **Full-Stack Excellence**

This project demonstrates comprehensive full-stack development capabilities, seamlessly integrating modern frontend technologies with robust backend systems and AI/ML infrastructure.

### **🚀 What Makes This Project Stand Out:**

- **🧠 AI-Powered Intelligence**: GROQ integration for ultra-fast LLM inference
- **📚 Smart Document Retrieval**: FAISS-powered RAG system for context-aware responses  
- **🎯 Production-Ready Architecture**: Scalable FastAPI backend with React frontend
- **🔧 End-to-End Implementation**: From database design to UI/UX and deployment

### **💼 Professional Features Delivered:**

| Frontend Excellence | Backend Robustness | AI/ML Integration |
|---------------------|-------------------|------------------|
| • Modern React/Next.js UI | • FastAPI with async/await | • GROQ LLM Inference |
| • Real-time Chat Interface | • SQLite Database Design | • FAISS Vector Search |
| • Admin Dashboard | • RESTful API Design | • SentenceTransformers |
| • Responsive Design | • JWT Authentication | • RAG Architecture |
| • State Management | • File Upload Handling | • Semantic Search |

---


## 🛠️ **Full-Stack Tech Stack Mastery**

### **Frontend Development**
- **Framework**: React 18 with Next.js App Router
- **State Management**: Custom hooks & Context API
- **Styling**: CSS-in-JS with responsive design
- **Real-time Features**: WebSocket-ready architecture

### **Backend Engineering**  
- **API Framework**: FastAPI with automatic docs
- **Database**: SQLite with custom ORM-like layer
- **Authentication**: JWT-based secure admin access
- **File Processing**: Multi-format support (PDF, TXT, DOCX)

### **AI/ML Implementation**
- **LLM Integration**: GROQ API for high-speed inference
- **Vector Search**: FAISS for efficient similarity matching
- **NLP Processing**: SentenceTransformers for embeddings
- **RAG Pipeline**: Document chunking & retrieval augmentation

## 🎯 **Business Impact**

This system demonstrates how AI can transform customer support by:
- ✅ **Reducing response time** from minutes to seconds
- ✅ **Improving accuracy** with document-grounded responses  
- ✅ **Scaling support** operations without linear cost growth
- ✅ **Providing 24/7 availability** with consistent quality

## 🌟 **Why This Project Matters**

As a **full-stack developer**, this project showcases:
- **Architecture Design**: End-to-end system planning and implementation
- **AI Integration**: Practical application of cutting-edge ML technologies
- **Production Thinking**: Error handling, logging, and user experience
- **Technical Versatility**: Spanning frontend, backend, database, and AI domains

---

## 🎯 Features

### 🤖 Smart Chat Interface
- **AI-Powered Responses** - GROQ integration for ultra-fast LLM inference
- **Context-Aware** - RAG system retrieves relevant information from company documents
- **Session Management** - Persistent chat history across sessions
- **Real-time Streaming** - Smooth chat experience with typing indicators

### 📚 Knowledge Management  
- **Document Upload** - Support for PDF, TXT, DOCX files
- **FAISS Vector Search** - Semantic search across document library
- **FAQ Management** - Dynamic FAQ system with CRUD operations
- **Automatic Chunking** - Intelligent document splitting for better retrieval

### 👨‍💼 Admin Dashboard
- **Analytics** - Chat statistics and user engagement metrics
- **Content Management** - Manage documents and FAQs through intuitive UI
- **Chat Logs** - Review customer interactions and AI responses
- **Export Capabilities** - Download chat logs in JSON/CSV format

### 🔒 Security & Authentication
- **JWT Authentication** - Secure admin access
- **CORS Protection** - Cross-origin request security
- **Input Validation** - Pydantic models for data integrity

---


## 🏗️ Tech Stack
- **Backend**: FastAPI, Python, Uvicorn
- **Frontend**: React, Next.js, Tailwind CSS
- **AI/ML**: GROQ API, FAISS, SentenceTransformers
- **Database**: SQLite with SQLAlchemy-like interface
- **Vector Store**: FAISS for efficient similarity search

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Node.js 16+
- GROQ API Key

### Backend Setup
```bash
# Clone repository
git clone <your-repo-url>
cd backend

# Create virtual environment
python -m venv myvenv
source myvenv/bin/activate  # Windows: myvenv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
echo "GROQ_API_KEY=your_groq_api_key_here" > .env

# Start server
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### Default Admin Credentials
Username: admin

Password: admin123

---

## 📸 Screenshots
<div align="center">

### Chat Bot
<img src="./screenshots/chat.png" alt="Chat Bot" width="800"/>

### Admin Dashboard
<img src="./screenshots/admin_dashboard.png" alt="Admin Dashboard" width="800"/>

### Upload Doc into RAG
<img src="./screenshots/dco_to_rag.png" alt="Upload Doc" width="800"/>

### Login
<img src="./screenshots/login.png" alt="Login" width="800"/>


</div>

---
## 🔌 API Documentation
Once running, access interactive API docs at:

Swagger UI: http://127.0.0.1:8000/docs

ReDoc: http://127.0.0.1:8000/redoc

### Key Endpoints
POST /chat - Send message to AI assistant

POST /auth/login - Admin authentication

GET /admin/analytics - Get chat statistics

POST /upload - Upload documents to RAG system

GET /rag/stats - RAG system performance metrics

---
## 🛠️ Configuration

### Environment Variables
```bash
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=sqlite:///support_bot.db
UPLOAD_DIR=uploads
```

### RAG Configuration
Embedding Model: all-MiniLM-L6-v2

Vector Store: FAISS (with Python fallback)

Chunk Size: 500 tokens

Retrieval Top-K: 3 documents

---

## 📊 Performance

Response Time: < 3 seconds average

Vector Search: FAISS-accelerated similarity search

Concurrent Users: Support for multiple simultaneous chats

Document Processing: Automatic chunking and embedding

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments
GROQ for ultra-fast LLM inference

FAISS for efficient vector search

FastAPI for modern Python web framework

SentenceTransformers for embeddings

---

<div align="center">
Built with ❤️ for modern customer support solutions
</div>


