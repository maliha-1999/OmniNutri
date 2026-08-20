# 🥗 OmniNutri – AI Nutrition & Lifestyle Tracker

OmniNutri is a personalized AI-powered nutrition and lifestyle platform designed with **South Asian food culture** in mind. It helps users track meals, calories, water, and macronutrients while using AI to analyze food from text or images and provide personalized nutrition insights.

## 🌐 Live Preview

👉 [OmniNutri – AI Nutrition & Lifestyle Tracker](https://omninutrihealth.netlify.app/)

---

## 👤 How to Use

1. Open the [OmniNutri Live Preview](https://omninutrihealth.netlify.app/).
2. Create an account using your **email address and password**.
3. Check your email for the **account verification email**.
4. Click the verification link to verify your account.
5. Return to OmniNutri and sign in using the **same verified email and password**.
6. Complete the onboarding process by providing your health, lifestyle, dietary, and food preferences.
7. Explore your personalized dashboard and use the AI assistant to log meals using text or food images.

> **Note:** Email verification is required before using the application. Please use an email address that you can access during registration.

---

## 📌 Project Overview

OmniNutri is an **MVP-ready full-stack nutrition application** that creates a personalized health dashboard based on a user's profile, goals, dietary preferences, and daily intake.

The platform focuses on three main areas:

- **AI-powered food analysis**
- **Personalized nutrition and lifestyle tracking**
- **South Asian dietary preferences**

Users can manually log meals or upload food images for AI-powered analysis. The application then converts the input into structured nutrition information that can be used for daily calorie, water, and macro tracking.

OmniNutri also supports dietary preferences such as **halal food, avoiding pork or beef, and allergy-related restrictions**, making the platform more relevant to users with specific dietary needs.

---

## ✨ Key Features

### 🔐 Authentication

- Email and password registration
- Email verification before account access
- Secure user authentication through Supabase
- Per-user data protection using Row-Level Security (RLS)

### 🧑‍💻 Personalized Onboarding

- Health and lifestyle information
- Dietary and food preferences
- Personalized nutrition goals
- Flexible onboarding data stored using PostgreSQL JSONB

### 📊 Personalized Dashboard

- BMI calculation
- TDEE calculation
- Daily calorie targets
- Daily water targets
- Macronutrient tracking
- Weekly calorie overview

### 🍱 AI Meal Logging

- Manual meal logging
- Text-based meal analysis
- Food image analysis
- AI-generated structured nutrition information
- Unified `/chat` API for text and image inputs

### 🧠 AI Architecture

- Multi-agent architecture using:
  - **Watcher** for food image analysis
  - **Finder** for nutrition and food-related information
  - **Brain** for personalization, calculations, and recommendations
- Gemini Vision for image-based food analysis
- Groq / local LLM support for text-based meal analysis
- Designed for future RAG integration

---

## 🛠️ Tech Stack

### Frontend

- React (Vite)
- Tailwind CSS
- Supabase JavaScript SDK

### Backend

- Python
- FastAPI
- Uvicorn

### Database & Authentication

- Supabase
- PostgreSQL
- Supabase Authentication
- Row-Level Security (RLS)
- JSONB

### AI / Machine Learning

- Gemini Vision API
- Groq
- Local LLM support
- ChromaDB
- Sentence Transformers

---

## 🧠 Development Highlights

### Multi-Agent AI Architecture

OmniNutri uses a modular multi-agent architecture designed to separate different AI responsibilities:

```text
User Input
    │
    ├── Text ──────────────► Finder
    │
    └── Food Image ────────► Watcher
                              │
                              ▼
                            Brain
                              │
                              ▼
                    Personalized Response
