# InterSync

## 📌 Overview
InterSync is a modern, full-stack interview platform designed for **technical interviews** between interviewers and candidates.  

It features:
- Real-time **video calls**
- Collaborative **code editing**
- A digital **whiteboard**
- **Screen sharing**
- **Interview scheduling**
- **Question management**
- An advanced **AI-powered resume scorer**

The platform is built entirely with **Next.js (TypeScript)** and leverages best-in-class third-party services for video, authentication, and AI.

---

## ✨ Main Features
- **Live Video Calls**: Real-time, high-quality video calls between interviewer and candidate using **Stream**.  
- **Collaborative Code Editor**: In-browser code editor for live coding interviews with real-time collaboration.  
- **Whiteboard**: Digital whiteboard for diagrams and visual explanations.  
- **Screen Sharing**: Candidates can share their screen for demonstrations.  
- **Question Management**: Add, edit, and select questions before/during the interview.  
- **Interview Scheduling**: Calendar integration and notifications.  
- **AI-Powered Resume Scorer**: Upload a resume + job description → get AI-generated score and feedback using **Google Gemini**.  
- **Recordings**: Save interviews for later review.  
- **Comments & Feedback**: Interviewers can leave notes and feedback.  
- **Admin Dashboard**: Manage users, interviews, and platform settings.  
- **Authentication**: Secure role-based auth via **Clerk**.  

---

## 🧠 Resume Scoring Logic (In-Depth)
The AI Resume Scorer uses a **multi-step process**:

1. **Semantic Similarity (Resume vs. Job Description)**  
   - Uses **Google Gemini embeddings** + cosine similarity.  
   - Rewards resumes that align with job requirements.  

2. **Named Entity Recognition (NER)**  
   - Extracts roles, organizations, and degrees from resume.  
   - Rewards relevant experience and education.  

3. **Gemini LLM Feedback**  
   - Strengths, weaknesses, and recommendations parsed as JSON.  

4. **Scoring Formula**  

| Component              | Calculation                              | Max Points |
|------------------------|------------------------------------------|------------|
| Semantic Similarity    | normalizedSimilarity * 50                | 50         |
| Category Match         | categoryMatch * 10                       | 10 per match |
| Degrees                | min(degrees.length * 5, 15)              | 15         |
| Organizations          | min(orgs.length * 2, 10)                 | 10         |
| Gemini Feedback        | strengths.length * 5 - weaknesses.length * 3 | variable   |

👉 Final score is **clamped between 0–100**.  

---

## 🛠️ Technologies Used
- **Frontend & Backend**: Next.js (App Router, TypeScript)  
- **Video & Real-Time**: Stream (video, audio, chat, screen share)  
- **Authentication**: Clerk  
- **AI & NLP**: Google Gemini (semantic similarity, NER, LLM feedback)  
- **Resume Parsing**: `@bingsjs/pdf-parse`, `mammoth`  
- **UI & Styling**: Tailwind CSS, Shadcn UI  
- **State Management**: React Context + hooks  
- **Other Tools**: Convex, Lucide Icons, Mermaid  

---

## 🏗️ Architecture
- **Monorepo**: Single Next.js project for frontend + backend.  
- **API Routes**: Implemented under `/src/app/api/`.  
- **Third-Party Services**:  
  - Stream → Video, chat, screen sharing  
  - Clerk → Authentication & user roles  
  - Google Gemini → AI features  

---

## 🚀 Feature Details
1. **Live Video Interview Room** – Low-latency, secure video powered by Stream.  
2. **Collaborative Code Editor** – Real-time updates, syntax highlighting for Python, Java, C++, JS.  
3. **Whiteboard** – For diagrams and system design.  
4. **Screen Sharing** – Candidate can share screen.  
5. **Question Management** – Categorized, editable questions.  
6. **Interview Scheduling** – Calendar UI + notifications.  
7. **AI-Powered Resume Scorer** – Semantic match + feedback from Gemini.  
8. **Recordings** – Store interviews.  
9. **Comments & Feedback** – Post-interview notes.  
10. **Admin Dashboard** – Manage everything.  
11. **Authentication** – Role-based secure auth with Clerk.  

---

## 📁 Project Structure
