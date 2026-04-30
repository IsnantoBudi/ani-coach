# 🌌 AniCoach — Gamifikasi Hidupmu. Dipandu AI. Bergaya Anime.

> **"Menjadi platform gamifikasi diri terbaik di Indonesia, di mana setiap langkah nyata terasa seperti babak baru dalam petualangan epik."**

AniCoach adalah **web application gamifikasi kehidupan nyata** yang mengubah aktivitas harian pengguna (olahraga, belajar, kerja, sosial) menjadi Experience Points (EXP) dan Stats layaknya karakter RPG — dipandu oleh maskot AI bernama **Kaito**, seorang sensei anime bergaya Genshin Impact.

---

## ✨ Fitur Utama

- **🧠 AI-Driven Activity Logger:** Masukkan aktivitas harianmu (teks bebas), dan biarkan AI menganalisis intensitas serta dampaknya terhadap Stats karaktermu.
- **📊 RPG Stats Dashboard:** Pantau perkembangan dirimu melalui radar chart untuk stats **STR** (Strength), **INT** (Intelligence), **VIT** (Vitality), **AGI** (Agility), dan **CHR** (Charisma).
- **⚔️ Daily Quest Generator:** Kaito akan memberikan 3 misi harian yang dipersonalisasi berdasarkan stats terlemahmu.
- **🎭 Kaito Reaction Panel:** Maskot AI yang bereaksi secara dinamis dengan ekspresi dan dialog unik terhadap setiap pencapaian atau kegagalanmu.
- **🏆 EXP & Leveling System:** Kumpulkan EXP untuk naik level dan raih Title baru dari *Awakened Soul* hingga *Legendary*.

---

## 🤖 Mascot: Kaito (海斗)

Kaito bukan sekadar maskot; dia adalah **AI Core** yang mengiringi petualanganmu.
- **Personality:** Percaya diri, humoris, sarkastik ringan, tapi sangat antusias mendukung progresmu.
- **Visual:** Bergaya karakter pria remaja Genshin Impact dengan Anemo vibe dan floating orb AI.
- **Dynamic Expression:** Ekspresinya berubah (`idle`, `excited`, `disappointed`, `happy`, dll.) berdasarkan performamu.

---

## 🛠️ Tech Stack (Zero Cost Infrastructure)

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 14 (App Router), React, TypeScript |
| **Styling** | Tailwind CSS (Dark RPG UI) |
| **Animation** | Framer Motion + CSS Keyframes |
| **State** | Zustand |
| **Charts** | Recharts (Radar Chart) |
| **AI Primary** | **Groq Cloud** (Llama 3.3 70B — 500 tokens/s) |
| **AI Fallback** | Google AI Studio (Gemini 1.5 Flash) |
| **Database/Auth** | Supabase (PostgreSQL) |
| **Deployment** | Vercel |

---

## 🏗️ AI Integration Architecture

AniCoach menggunakan sistem **3-Layer Fallback** untuk memastikan Kaito selalu responsif:
1. **Primary:** Groq (Llama 3.3 70B) — Performa super cepat untuk interaksi real-time.
2. **Fallback:** Google Gemini 1.5 Flash — Backup otomatis jika rate limit tercapai.
3. **Emergency:** Mock Response — Kumpulan dialog pre-written agar pengalaman user tidak terputus.

---

## 🚀 Memulai (Getting Started)

### Prerequisites
- Node.js 18+
- Akun Supabase (Free)
- API Key Groq & Gemini (Free)

### Instalasi

1. Clone repositori ini:
   ```bash
   git clone https://github.com/IsnantoBudi/ani-coach.git
   cd ani-coach
   ```

2. Install dependensi:
   ```bash
   npm install
   ```

3. Konfigurasi Environment Variables:
   Buat file `.env.local` dan tambahkan key berikut (cek `.env.example`):
   ```bash
   GROQ_API_KEY=your_groq_key
   GEMINI_API_KEY=your_gemini_key
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. Jalankan server development:
   ```bash
   npm run dev
   ```

---

## 📁 Struktur Proyek

```text
├── app/              # Routing & Pages (Dashboard, Log, Profile)
├── components/       # UI Components (KaitoPanel, StatsChart, QuestCard)
├── lib/              # Logic (AI Router, Supabase Client, Utils)
├── store/            # State Management (Zustand)
├── types/            # TypeScript Definitions
└── public/           # Assets (Kaito Illustrations, Icons)
```

---

## 📝 Kontribusi

Project ini dikembangkan sebagai bagian dari **Stage 2 WealthyPeople Developer Recruitment**. 

**AniCoach v2.0** — *Build something worth talking about.*
