# BelajarAI Learning Platform

Platform pembelajaran berbasis AI yang membantu pengguna belajar lebih efektif.

## 🚀 Fitur Utama

- **AI Tutor** – Tutor AI interaktif untuk sesi belajar personal
- **Summarizer** – Rangkum dokumen & teks secara otomatis
- **Flashcards** – Buat dan pelajari flashcard dengan AI
- **Quiz** – Kuis adaptif bertenaga AI
- **Planner** – Rencanakan jadwal belajar
- **Documents** – Kelola & analisis dokumen
- **Analytics** – Pantau progress belajar
- **Authentication** – Login/Register dengan Firebase Auth
- **Subscription** – Sistem langganan Pro dengan Checkout

## 🛠️ Tech Stack

- **React** + **TypeScript**
- **Vite** (build tool)
- **Firebase** (Auth & Database)
- **Mistral AI** (AI services)
- **Tailwind CSS** (styling)

## 📦 Instalasi

```bash
# Clone repo ini
git clone https://github.com/username/belajarai-learning-platform.git
cd belajarai-learning-platform

# Install dependencies
npm install

# Buat file .env dan isi konfigurasi Firebase & Mistral
cp .env.example .env

# Jalankan dev server
npm run dev
```

## ⚙️ Environment Variables

Buat file `.env` di root project dan isi:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_MISTRAL_API_KEY=your_mistral_api_key
```

## 📁 Struktur Folder

```
belajarai-learning-platform/
├── src/
│   ├── components/       # Komponen reusable (Navbar, Sidebar, dll)
│   ├── context/          # React Context (Auth, Subscription)
│   ├── lib/              # Konfigurasi library (Firebase)
│   ├── pages/            # Halaman aplikasi
│   ├── services/         # API service (Mistral AI)
│   └── utils/            # Utility functions
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## 📜 Scripts

```bash
npm run dev       # Jalankan development server
npm run build     # Build untuk production
npm run preview   # Preview build production
```
