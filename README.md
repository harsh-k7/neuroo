# neuroo
the next level stuff 
# Neuroo - Starter (Hackathon)

## Prereqs
- Node.js >= 18
- Python 3.9+
- MongoDB Atlas (or local MongoDB)
- (Optional) Cloudinary account for media

## Setup

### 1) NLP service
cd nlp_service
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python main.py

### 2) Backend
cd backend
npm install
# create .env matching .env.example
node src/index.js
# seed demo data (optional)
node src/seed/seed.js

### 3) Frontend
cd frontend
npm install
# ensure tailwind dependencies installed (postcss + autoprefixer)
npm run dev

## URLs
- Frontend: http://localhost:5173
- Backend API: http://localhost:4000
- NLP Service: http://localhost:8001

## Notes
- The backend calls NLP service after idea submission. Seed script creates basic users and ideas.
- Auth is JWT-based. Use /auth/signup and /auth/login endpoints to get token stored in localStorage (frontend handles this).
- Cloudinary integration is optional; if you set credentials, backend will be ready to upload media.
