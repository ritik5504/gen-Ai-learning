# 🚀 First GenAI Experiment – Node.js + LangChain + Groq

A beginner-friendly Generative AI project that integrates a Large Language Model (LLM) into a Node.js application using **LangChain** and the **Groq API**.

This project demonstrates how to connect an LLM with a Node.js backend, send prompts, and generate AI-powered responses.

Currently, this is a backend-only implementation without a frontend.

## ✨ Features

- Integration with Groq API.
- Uses OpenAI GPT-OSS 120B model through Groq.
- LangChain integration with `ChatGroq`.
- Dynamic prompt input.
- Environment variable configuration using dotenv.
- AI-generated responses directly in the terminal.
- Basic error handling.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| JavaScript (ES Modules) | Programming language |
| LangChain | LLM integration framework |
| Groq API | AI inference provider |
| GPT-OSS 120B | Large Language Model |
| dotenv | Environment variable management |

## 📂 Project Structure

```text
GenAI-Experiment/
│
├── node_modules/
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── index.js
```

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project

```bash
cd GenAI-Experiment
```

### 3. Install dependencies

```bash
npm install
```

If dependencies are not already listed in your package.json:

```bash
npm install dotenv @langchain/groq
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from the [Groq Console](https://console.groq.com/).

**Important:** Never share or commit your API key to GitHub.

### 5. Run the application

```bash
node index.js
```

The application will send a prompt to the configured LLM and display its generated response in the terminal.

## 💻 Code Example

```javascript
import dotenv from "dotenv";
import { ChatGroq } from "@langchain/groq";

dotenv.config();

const llm = new ChatGroq({
    model: "openai/gpt-oss-120b",
    apiKey: process.env.GROQ_API_KEY,
});

const aiMsg = await llm.invoke(
    "Give me some project ideas in MERN stack with AI"
);

console.log(aiMsg);
```

## 🧠 What I Learned

Through this project, I started exploring:

- What Large Language Models (LLMs) are.
- How to integrate an LLM into a Node.js application.
- How LangChain simplifies communication with LLMs.
- How to use Groq for LLM inference.
- How to securely manage API keys using environment variables.
- How prompts generate AI-powered responses.

## 🔮 Future Improvements

- [ ] Build a REST API using Express.js.
- [ ] Create a React-based chatbot interface.
- [ ] Implement conversation history.
- [ ] Explore system prompts and prompt templates.
- [ ] Add streaming AI responses.
- [ ] Explore Retrieval-Augmented Generation (RAG).
- [ ] Integrate vector databases.

## 🎯 Project Goal

This project is part of my journey into Generative AI. My goal is to understand LLM integration, explore modern AI frameworks, and gradually build full-stack AI-powered applications.

## 👨‍💻 Author

**Ritik Raj**

- GitHub: [@ritik5504](https://github.com/ritik5504)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/ritik5504/)

---

⭐ If you find this project interesting, feel free to explore the repository!