# Affikit

> Suite otomasi konten AI untuk affiliate marketer & content creator — 6 modul AI, dibangun 100% di atas API tier gratis (multi-provider, no vendor lock-in).

🔗 **Live Demo:** [affikit.netlify.app](https://affikit.netlify.app/)
👤 **Author:** [Daffa Novendra Aditama](https://linkedin.com/in/daffanovendraaditama)
💻 **GitHub:** [github.com/Tama260](https://github.com/Tama260)
🌐 **Portfolio:** [s.id/Portofolio-Daffa_Novendra_Aditama](https://s.id/Portofolio-Daffa_Novendra_Aditama)

---

## 🎯 Tentang Project

Affikit adalah single-page web app (vanilla HTML/CSS/JS, tanpa framework, tanpa build step, tanpa backend) yang membantu affiliate marketer dan content creator membuat aset konten — prompt video sinematik, swap produk di foto, avatar AI yang bicara, face swap, generate foto, dan generate video — semuanya lewat orkestrasi beberapa AI engine sekaligus dengan strategi **BYOK (Bring Your Own Key)** dan **smart fallback** ke layanan gratis kalau API key tidak diisi.

Highlight teknis:
- **Multi-provider AI engine per modul** — tiap modul bisa pilih antara Gemini, Groq, atau OpenRouter (dengan model gratis terkini), tidak terkunci ke satu vendor.
- **Graceful degradation** — kalau AI gagal merespons format yang benar, app otomatis fallback ke template lokal dan memberi peringatan jelas ke user.
- **Zero backend** — semua proses berjalan langsung dari browser via `fetch`, cocok untuk hosting statis gratis seperti Netlify/GitHub Pages.
- **Dark/Light mode** dengan CSS custom properties, tanpa library eksternal.

---

## ✨ Modul

| # | Modul | Fungsi | Engine Utama | Status Biaya |
|---|-------|--------|---------------|---------------|
| 1 | Prompt Generator | Analisis foto produk → prompt video sinematik per platform + script Indonesia | Gemini / Groq / OpenRouter | Gratis |
| 2 | Product Swap | Ganti produk dalam foto scene via instruksi teks | FLUX Kontext (Fal.ai) | Gratis (fallback Pollinations) |
| 3 | AI Avatar | Foto + script → video avatar bicara, lipsync otomatis | D-ID + ElevenLabs (opsional) | Gratis (trial credit) |
| 4 | Face Swap | Swap wajah antar 2 foto | RapidAPI (AI Engine) | 100% Gratis (100 req/bulan) |
| 5 | Generate Foto | Thumbnail/banner/foto produk dari deskripsi teks | Pollinations / FLUX Dev | Gratis |
| 6 | Generate Video | 10 variasi prompt sinematik + direktori situs video AI gratis | Gemini / Groq / OpenRouter | 100% Gratis (mode manual) |

---

## 🛠 Tech Stack

```
Frontend     : Vanilla HTML5, CSS3 (custom properties), JavaScript (ES6+)
AI / LLM     : Google Gemini, Groq (Llama 3.3), OpenRouter (multi-model)
Image Gen    : FLUX Kontext & FLUX Dev (Fal.ai), Pollinations.ai
Avatar/Voice : D-ID (Microsoft Neural TTS), ElevenLabs
Face Swap    : RapidAPI (Deepfake Face Swap AI)
Image Host   : imgbb (untuk hosting foto sebelum dikirim ke D-ID)
Hosting      : Netlify / GitHub Pages (static, no build step)
```

---

## 🚀 Tutorial Deploy

### Prerequisites
- Akun [GitHub](https://github.com) (gratis)
- Akun [Netlify](https://netlify.com) (gratis)

---

### Step 1 — Fork atau Clone Repo

**Option A — Fork (paling cepat):**
1. Buka repo ini di GitHub
2. Klik tombol **Fork** di pojok kanan atas
3. Pilih akun GitHub kamu → klik **Create fork**

**Option B — Upload manual:**
1. Buat repo baru di [github.com/new](https://github.com/new)
   - Repository name: `affikit`
   - Visibility: **Public**
   - Jangan centang "Add a README file"
   - Klik **Create repository**
2. Di halaman repo yang baru (masih kosong), klik **"uploading an existing file"**
3. Drag & drop file `index.html` dan `README.md`
4. Scroll ke bawah → isi commit message → klik **Commit changes**

---

### Step 2 — Deploy ke Netlify via GitHub (Disarankan)

Cara ini membuat Netlify otomatis re-deploy setiap kali kamu push/update file di GitHub — tidak perlu drag-drop manual lagi.

1. Buka [app.netlify.com](https://app.netlify.com) → login
2. Klik **"Add new site"** → **"Import an existing project"**
3. Pilih **"Deploy with GitHub"** → authorize akses kalau diminta
4. Cari dan pilih repo `affikit`
5. Pada halaman Build settings:
   - **Branch to deploy:** `main`
   - **Base directory:** _(kosongkan)_
   - **Build command:** _(kosongkan)_
   - **Publish directory:** _(kosongkan)_
6. Klik **"Deploy affikit"**
7. Tunggu 10–30 detik → site langsung live

Netlify akan memberikan URL gratis seperti `affikit-xxx.netlify.app`. Kamu bisa ubah nama situsnya di **Site configuration → Site details → Change site name**.

---

### Step 3 — (Opsional) Custom Domain

Kalau kamu punya domain sendiri (misal dari Niagahoster, Domainesia, dll):
1. Di Netlify → **Domain management → Add a domain**
2. Masukkan domain kamu → ikuti instruksi verifikasi DNS
3. Netlify otomatis kasih SSL certificate gratis (HTTPS)

---

### Step 4 — Update App ke Depannya

Karena sudah terhubung ke GitHub, cara update sangat mudah:
1. Edit file `index.html` langsung di GitHub (klik file → klik ikon pensil)
2. Commit perubahan
3. Netlify otomatis detect perubahan dan re-deploy dalam 10–30 detik

---

### Deploy Alternatif: GitHub Pages

Kalau tidak mau pakai Netlify:
1. Di repo GitHub → **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` → folder: `/ (root)`
4. Klik **Save**
5. Site live di `https://<username>.github.io/affikit/` dalam 1–2 menit

---

## 🔑 Sumber API Key Gratis

| Provider | Link Daftar | Free Tier |
|---|---|---|
| Google Gemini | [aistudio.google.com](https://aistudio.google.com) | 1.500 request/hari |
| Groq | [console.groq.com](https://console.groq.com) | Gratis, rate limit longgar |
| OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) | Beberapa model gratis (`:free`) — cek [openrouter.ai/models](https://openrouter.ai/models?max_price=0) |
| Fal.ai | [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) | Trial credit awal, lalu berbayar |
| D-ID | [studio.d-id.com](https://studio.d-id.com) | 20 kredit trial |
| ElevenLabs | [elevenlabs.io](https://elevenlabs.io) | 10.000 karakter/bulan |
| RapidAPI (Face Swap) | [rapidapi.com](https://rapidapi.com/ai-engine-ai-engine-default/api/deepfake-face-swap-ai) | 100 request/bulan, tanpa kartu kredit |
| imgbb | [api.imgbb.com](https://api.imgbb.com/) | Gratis tanpa batas |

---

## 📦 Deployment

Static site, zero build step, zero server dependency — bisa dideploy di static host manapun.

| Platform | Konfigurasi |
|---|---|
| **Netlify** | Import from Git → Build command: _(empty)_ → Publish directory: _(empty)_ |
| **GitHub Pages** | Settings → Pages → Source: `main` branch, root |
| **Lokal** | Buka `index.html` langsung di browser |

---

## ⚠️ Batasan yang Diketahui

| Modul | Batasan |
|---|---|
| Modul 1 | Model OpenRouter gratis kadang deprecated tanpa pemberitahuan |
| Modul 2 | Fallback Pollinations menghasilkan foto baru (bukan edit foto asli) |
| Modul 3 | Avatar preset D-ID menggunakan foto sample resmi dengan watermark; untuk hasil bersih gunakan "Foto Sendiri" + imgbb |
| Modul 3 | Suara Indonesia terbatas pada 2 pilihan resmi Microsoft Azure (Gadis/Ardi) |
| Modul 3 | ElevenLabs free tier tidak bisa mengakses Voice Library lewat API; gunakan voice ID dari "My Voices" akun sendiri |
| Modul 6 | Video tidak digenerate langsung di aplikasi; pengguna perlu menyalin prompt dan menggunakannya di platform eksternal |

---

## 🔒 Keamanan & Privasi

- Tidak ada API key yang disimpan di server manapun — semua key hanya hidup di memori browser selama sesi aktif.
- Tidak ada backend, database, atau logging dari sisi aplikasi.
- Semua komunikasi API berjalan langsung dari browser pengguna ke provider masing-masing.

---

## 📄 Lisensi

MIT License — bebas dipakai, dimodifikasi, dan didistribusikan ulang.

---

## 👤 Author

**Daffa Novendra Aditama**
AI Automation Engineer
[GitHub](https://github.com/Tama260) · [LinkedIn](https://linkedin.com/in/daffanovendraaditama) · [Portfolio](https://s.id/Portofolio-Daffa_Novendra_Aditama)
