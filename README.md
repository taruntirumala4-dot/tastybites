# 🍲 SavoryShare — Recipe Sharing Platform

A full-stack recipe sharing web app with AI assistant, nutritional tracking, ratings, favorites, and YouTube video integration.

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** v18+ ([download](https://nodejs.org))
- **MongoDB** running locally on port 27017 ([download](https://www.mongodb.com/try/download/community))

---

## 📦 Setup & Run

### 1. Backend

```bash
cd backend
npm install
```

Edit `.env` and fill in your API keys (optional — app works without them using mock data):
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/savoryshare
JWT_SECRET=savoryshare_super_secret_jwt_key_2024
OPENAI_API_KEY=your_openai_api_key_here       # optional
SPOONACULAR_API_KEY=your_spoonacular_key_here  # optional
```

**Seed demo data** (optional but recommended):
```bash
node seed.js
```
This creates 8 sample recipes and 3 demo users.

**Start the backend:**
```bash
npm run dev     # with hot-reload (requires nodemon)
# or
npm start       # production
```
Backend runs at → `http://localhost:5000`

---

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```
Frontend runs at → `http://localhost:5173`

---

## 🔑 Demo Credentials (after seeding)

| Email | Password |
|---|---|
| mario@savoryshare.com | password123 |
| fitness@savoryshare.com | password123 |
| spice@savoryshare.com | password123 |

---

## 🏗️ Project Structure

```
savoryshare/
├── backend/
│   ├── config/
│   │   └── db.js              # MongoDB connection
│   ├── middleware/
│   │   └── auth.js            # JWT middleware
│   ├── models/
│   │   ├── User.js            # User schema
│   │   └── Recipe.js          # Recipe schema
│   ├── routes/
│   │   ├── auth.js            # /api/auth/*
│   │   ├── recipes.js         # /api/recipes/*
│   │   └── chat.js            # /api/chat
│   ├── seed.js                # Demo data seeder
│   ├── server.js              # Express entry point
│   ├── .env                   # Environment variables
│   └── package.json
│
└── frontend/
    ├── public/
    │   └── favicon.svg
    ├── src/
    │   ├── api/
    │   │   └── axios.js       # Axios instance + interceptors
    │   ├── components/
    │   │   ├── Navbar.jsx     # Top navigation bar
    │   │   ├── RecipeCard.jsx # Recipe grid card
    │   │   └── ChatBot.jsx    # AI chat widget
    │   ├── context/
    │   │   └── AuthContext.jsx # Global auth state
    │   ├── pages/
    │   │   ├── Home.jsx       # Feed + filters
    │   │   ├── Login.jsx      # Authentication
    │   │   ├── Register.jsx   # Registration
    │   │   ├── RecipeDetail.jsx # Full recipe view
    │   │   ├── AddRecipe.jsx  # Create/edit recipe
    │   │   ├── Profile.jsx    # User profile
    │   │   └── Favorites.jsx  # Saved recipes
    │   ├── App.jsx            # Router + layout
    │   ├── index.css          # Global design system
    │   └── main.jsx           # React entry point
    ├── index.html
    └── vite.config.js
```

---

## 🔌 API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | — | Register new user |
| POST | `/api/auth/login` | — | Login |
| GET | `/api/auth/me` | ✅ | Get current user |
| GET | `/api/recipes` | — | Get all recipes (search/filter/paginate) |
| POST | `/api/recipes` | ✅ | Create recipe |
| GET | `/api/recipes/:id` | — | Get single recipe |
| PUT | `/api/recipes/:id` | ✅ | Update recipe (owner only) |
| DELETE | `/api/recipes/:id` | ✅ | Delete recipe (owner only) |
| POST | `/api/recipes/:id/rate` | ✅ | Rate recipe (1–5 stars) |
| POST | `/api/recipes/:id/favorite` | ✅ | Toggle favorite |
| GET | `/api/recipes/user/:userId` | — | Recipes by user |
| POST | `/api/chat` | ✅ | AI chatbot message |

### Query Parameters (GET /api/recipes)

| Param | Type | Description |
|-------|------|-------------|
| `search` | string | Search by title or ingredient |
| `category` | string | Filter by category |
| `minCalories` | number | Minimum calories |
| `maxCalories` | number | Maximum calories |
| `minProtein` | number | Minimum protein (g) |
| `minRating` | number | Minimum average rating |
| `sort` | string | `newest`, `oldest`, `top_rated`, `most_calories` |
| `page` | number | Page number (default: 1) |
| `limit` | number | Results per page (default: 12) |

---

## 🤖 AI Chatbot

The chatbot uses **OpenAI GPT-3.5-turbo** and is given live context from your recipe database.

- **With API key** → Real AI responses via OpenAI
- **Without API key** → Smart mock responses (works offline)

Set `OPENAI_API_KEY` in `backend/.env` to enable real AI.

---

## 🥗 Nutrition API

Nutrition data is fetched automatically from **Spoonacular** when a recipe is created.

- **With API key** → Real nutrition data from Spoonacular
- **Without API key** → Randomized mock values (still functional)

Get a free key at [spoonacular.com/food-api](https://spoonacular.com/food-api).

---

## ✨ Features

| Feature | Status |
|---------|--------|
| JWT Authentication | ✅ |
| Recipe CRUD | ✅ |
| Automatic Nutrition Fetching | ✅ |
| Star Ratings (1-5) | ✅ |
| Favorites / Save | ✅ |
| YouTube Video Embed | ✅ |
| AI Chatbot (SavoryAI) | ✅ |
| Search by title/ingredient | ✅ |
| Filter by calories/protein/rating | ✅ |
| Category filter | ✅ |
| User Profiles | ✅ |
| Pagination | ✅ |
| Dark Theme UI | ✅ |
| Fully Responsive | ✅ |
