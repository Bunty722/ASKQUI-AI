# 🧠 AI Document Learning App

> An AI-powered web application that transforms any document into an interactive learning experience.

**Upload a document → Summarize → Ask doubts → Take quizzes → Learn effectively.**

---

## 🚀 Features

### 📄 Document Upload & Processing
- Supports **PDF, DOCX, TXT**
- Text extraction via **PyPDF** and **Tesseract OCR** (for scanned PDFs)
- Stores processed content for downstream tasks

### 📝 AI Summarization
- Powered by **BART (facebook/bart-large-cnn)**
- Displays original word count, summary word count, and compression ratio

### ❓ Doubt Resolver (RAG-based)
- Vector search with **FAISS** + **Gemini Embeddings**
- Grounded answers from document chunks; falls back to general AI if not found

### 🧠 AI Quiz Generator

| Mode | Description |
|------|-------------|
| **Answer Key Mode** | Generates up to 50 questions with options and correct answers |
| **Interactive Mode** | One question at a time with instant feedback, explanations, and score tracking |

---

## 🎨 UI Design
- Dark bluish-purple gradient theme
- Glassmorphism cards with blur effect
- Sidebar navigation: Upload / Summarize / Doubt / Quiz

---

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| **Backend** | Flask, Flask-Login, SQLAlchemy |
| **AI / ML** | HuggingFace BART, Google Gemini API, FAISS |
| **Frontend** | HTML + Jinja2, Bootstrap 5, Custom CSS |

---

## 📂 Project Structure

```
ai_doc_app/
├── app.py
├── config.py
├── models.py
├── auth/
├── docs/
├── rag/
├── quiz/
├── templates/
├── static/
├── uploads/
├── instance/
│   └── indexes/        # FAISS indexes
└── requirements.txt
```

---

## ⚙️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/ai-document-app.git
cd ai-document-app
```

### 2. Create a Virtual Environment
```bash
conda create -n ai-doc-app python=3.11
conda activate ai-doc-app
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

Create a `.env` file in the root directory:
```env
GEMINI_API_KEY=your_api_key_here
```

### 5. Run the App
```bash
python app.py
```

Open in browser: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## 🧪 How It Works

```
Upload Document
      ↓
Text Extraction + Chunking
      ↓
FAISS Index Creation
      ↓
 ┌────────────────────────────────┐
 │  Summarization (BART)          │
 │  Doubt Resolver (RAG + Gemini) │
 │  Quiz Generation (Gemini)      │
 └────────────────────────────────┘
```

---

## 📊 Example Workflow

1. Upload a PDF
2. Click **Summarize** to get a concise overview
3. Use **Doubt Resolver** to ask questions about the document
4. **Generate** a quiz or take one interactively

---

## ⚠️ Prerequisites

- **Tesseract OCR** must be installed at:
  ```
  C:\Program Files\Tesseract-OCR\tesseract.exe
  ```
- **Poppler** is required for PDF image conversion
- Large documents may take additional processing time

---

## 🔮 Future Improvements

- [ ] Quiz performance analytics
- [ ] Adaptive difficulty levels
- [ ] Learning progress tracking
- [ ] UI animations
- [ ] Timed quizzes

---

## 🤝 Contributing

Feel free to fork and improve the project. PRs are welcome!

---

## 📜 License

This project is for educational purposes.

---

## 👨‍💻 Author

Built by **Kalyan Ram**

---

⭐ **If you find this project useful, give it a star on GitHub!**
