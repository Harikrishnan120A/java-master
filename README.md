<<<<<<< HEAD
# JavaMaster — AI-Powered Java Programming Tutor

A full-stack educational platform for learning Java programming, powered by Claude AI.

## Features

- **5-Unit Syllabus** covering Java fundamentals through JDBC
- **AI Chat Tutor** — Ask any Java question and get expert explanations with code examples
- **Progress Tracking** — Mark topics complete and track your learning journey
- **Syntax-Highlighted Code** — Beautiful code blocks with copy-to-clipboard
- **Responsive Design** — Works on desktop, tablet, and mobile

## Prerequisites

- **Node.js 18+** — [Download](https://nodejs.org/)
- **Anthropic API Key** — [Get one here](https://console.anthropic.com/)

## Installation

```bash
# 1. Install root dependencies
npm install

# 2. Install frontend dependencies
cd frontend && npm install

# 3. Install backend dependencies
cd ../backend && npm install
```

## Configuration

Create a `.env` file inside the `backend/` folder:

```
ANTHROPIC_API_KEY=your_key_here
```

## Running the App

From the project root:

```bash
npm run dev
```

This starts both servers:
- **Frontend** → http://localhost:5173
- **Backend** → http://localhost:3001

## Usage

1. Open http://localhost:5173 in your browser
2. Browse the **Course Overview** dashboard to see all 5 units
3. Click a unit card or expand units in the **sidebar** to pick a topic
4. Use **Quick Questions** or type your own Java question in the chat
5. Click **Mark Complete** to track your progress
6. Your progress is saved automatically in your browser

## Tech Stack

| Layer    | Technology                        |
|----------|-----------------------------------|
| Frontend | React 18 + Vite + CSS Modules     |
| Backend  | Node.js + Express                 |
| AI       | Anthropic Claude (claude-sonnet-4-20250514) |
| Storage  | localStorage (client-side)        |
 
 <div align="center">
 
 <img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
 
 <h1>Built with AI Studio</h1>
 
 <p>The fastest path from prompt to production with Gemini.</p>
 
 <a href="https://aistudio.google.com/apps">Start building</a>
 
 </div>
=======
<div align="center">

<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />

  <h1>Built with AI Studio</h2>

  <p>The fastest path from prompt to production with Gemini.</p>

  <a href="https://aistudio.google.com/apps">Start building</a>

</div>
>>>>>>> bb11097a24957beccadd4749b94ef23a39ed1183
