# StudySocial+: A Real-time Social Study Platform

StudySocial+ turns studying into a social experience by connecting classmates, forming instant study groups, and using AI for personalized study plans.

## Core Modules
- **Dashboard**: Real-time forecast of assignment risks and burnout detection.
- **Groups**: Intelligent student matchmaking and collaborative chat rooms.
- **AI Copilot**: Concept explanation, quiz generation, and summarizing notes using Gemini 1.5 Flash.
- **Focus Rooms**: Shared Pomodoro sessions with campus-wide presence indicators.
- **Leaderboard**: Gamified XP points, levels, and streaks.
- **Marketplace**: P2P resource sharing for notes and study guides.

## Tech Stack
- **Frontend**: React 19, Tailwind CSS 4.0, Framer Motion, Lucide Icons.
- **Backend**: Node.js, Express, Socket.io (for real-time events).
- **Database**: Firebase Firestore (optimized for real-time syncing).
- **AI**: Google Gemini API via `@google/genai`.
- **Infrastructure**: Fully integrated development and deployment via AI Studio.

## Setup Instructions
1. **Secrets**: Ensure `GEMINI_API_KEY` is set in the Secrets panel.
2. **Installation**: Running `npm install` (handled automatically in AI Studio).
3. **Execution**: `npm run dev` starts both the Express server and Vite frontend.

## Hackathon Winning Features
- **Assignment Risk Predictor**: Uses AI to analyze current progress vs deadlines to flag high-risk tasks.
- **Campus Heatmap**: Real-time crowd density data for campus study spots.
- **Social Pomodoro**: Synchronized timers with video/audio collaboration.

## Architecture
- **Full-stack SPA**: React handles the UI, while the Express server manages API routes and Socket.io connections.
- **Serverless Database**: Firebase provides secure, scalable data storage with built-in auth.
- **AI Microservice Integration**: Gemini API is called from the frontend/backend to provide intelligent features.
