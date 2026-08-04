# Client - React Native Expo App

The frontend for the Poros application, built with React Native and Expo.

## 🚀 Quick Start (Team Onboarding)

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment (`.env`)
Create a `.env` file in this directory. Ask the project lead for the current keys.

**Required Variables:**
```env
EXPO_PUBLIC_ANTHROPIC_API_KEY=sk-ant-...
EXPO_PUBLIC_TAVILY_API_KEY=tvly-...
```

### 3. Critical: Configure Local IP
The app needs to know where your backend running.
1.  Open your `.env` file.
2.  Add or update the `EXPO_PUBLIC_API_URL` variable with **your computer's local LAN IP address**.
    ```env
    EXPO_PUBLIC_API_URL=http://192.168.1.5:3000
    ```
    *   **Do NOT use `localhost`** if testing on a physical device.
3.  **Restart Expo with clear cache:**
    ```bash
    npx expo start --clear
    ```

**How to find your IP:**
*   **Mac:** `Settings > Wi-Fi > Details` or terminal: `ipconfig getifaddr en0`
*   **Windows:** Terminal: `ipconfig` (Look for IPv4)

### 4. Run the App
```bash
npx expo start
```
- Scan the QR code with your phone (Expo Go).
- Or press `i` for iOS Simulator / `a` for Android Emulator.

---

## Features
- **User Authentication**: Login/Signup with persistent session.
- **Resume Management**: Upload, rename, and view resumes (Cloud synced).
- **Tailoring**: Generate custom resumes using AI.
- **Target Companies**: Track potential employers and checklists.
- **Job Applications**: Manage your application pipeline.


## Business Overview

Poros placed 3rd at the MWest Challenge 2026, competing against student teams across the Midwest.

### The Problem
76% of students say job search organization is their #1 pain point during recruiting season — scattered job boards, ATS-rejected resumes, and missed deadlines.

### Market Opportunity
- **TAM:** $3.9B — 56M US adults actively job searching (BLS, 2025)
- **SAM:** $672M — 9.6M college students actively job/internship searching (NCES, 2024)
- **Beachhead:** $1.5M — 21K Calvin University network

### Competitive Positioning
Poros is the only platform combining AI resume tailoring, centralized application tracking, and smart to-do reminders in a single student-focused app — differentiated from LinkedIn, Jobright, and Simplify, each of which covers only one or two of these pieces.

### Business Model
- **Free tier:** application tracking, job bookmarking, weekly goals
- **Premium:** $9.99/mo (or $5.99/mo billed annually) for AI resume tailoring and unlimited tracking
- **Unit economics:** $70 CLV, $15 CAC, 4.7x LTV/CAC — well above the >3x healthy SaaS benchmark
- **Growth strategy:** campus-first go-to-market, starting with a Calvin soft launch and expanding to GVSU and MSU

### Validation
Surveyed 47 students: 89% would use Poros, 62% would pay for it, with 12 beta sign-ups secured pre-launch.

### Team
- **Ose A-Shadrach** — Co-Founder, Product Lead (UI/UX design, business model)
- **Ruhama Getahun** — Co-Founder, Tech Lead (backend & frontend development)
