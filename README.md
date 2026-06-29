# AffiliateMotion Pro

> Suite otomasi konten AI untuk affiliate marketer & content creator — 6 modul AI, dibangun 100% di atas API tier gratis (multi-provider, no vendor lock-in).

🔗 **Live Demo:** _(isi setelah deploy ke Netlify)_
👤 **Author:** [Daffa Novendra Aditama](https://linkedin.com/in/daffanovendraaditama)

---

## 🎯 Tentang Project

AffiliateMotion Pro adalah single-page web app (vanilla HTML/CSS/JS, tanpa framework, tanpa build step, tanpa backend) yang membantu affiliate marketer dan content creator membuat aset konten — prompt video sinematik, swap produk di foto, avatar AI yang bicara, face swap, generate foto, dan generate video — semuanya lewat orkestrasi beberapa AI engine sekaligus dengan strategi **BYOK (Bring Your Own Key)** dan **smart fallback** ke layanan gratis kalau API key tidak diisi.

Highlight teknis:
- **Multi-provider AI engine per modul** — tiap modul bisa pilih antara Gemini, Groq, atau OpenRouter (dengan model gratis terkini), bukan terkunci ke satu vendor.
- **Graceful degradation** — kalau AI gagal merespons format yang benar, app otomatis fallback ke template lokal dan memberi peringatan jelas ke user (tidak diam-diam menyesatkan).
- **Zero backend** — semua proses (termasuk upload foto ke hosting pihak ketiga) berjalan langsung dari browser via `fetch`, cocok untuk hosting statis gratis seperti Netlify/GitHub Pages.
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

## 🚀 Cara Pakai

1. Clone repo ini atau download `index.html`.
2. Buka langsung di browser — tidak ada proses install/build.
3. Tiap modul punya kolom API Key sendiri. Isi sesuai kebutuhan (lihat tabel di bawah untuk cara dapat key gratis).
4. Klik tombol 👁 di header untuk lihat semua key yang sudah diisi sekaligus.
5. Klik 🌙/☀️ untuk ganti dark/light mode.

> Tidak ada API key yang dikirim/disimpan ke server manapun selain langsung ke provider AI masing-masing. Semua key cuma hidup di memori browser selama tab terbuka.

---

## 🔑 Sumber API Key Gratis

| Provider | Link Daftar | Free Tier |
|---|---|---|
| Gemini | [aistudio.google.com](https://aistudio.google.com) | 1.500 request/hari |
| Groq | [console.groq.com](https://console.groq.com) | Gratis, rate limit tinggi |
| OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) | Beberapa model gratis (`:free`), berubah-ubah — cek [openrouter.ai/models](https://openrouter.ai/models?max_price=0) |
| Fal.ai | [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) | Trial credit awal, lalu berbayar |
| D-ID | [studio.d-id.com](https://studio.d-id.com) | 20 kredit trial |
| ElevenLabs | [elevenlabs.io](https://elevenlabs.io) | 10.000 karakter/bulan |
| RapidAPI (Face Swap) | [rapidapi.com](https://rapidapi.com/ai-engine-ai-engine-default/api/deepfake-face-swap-ai) | 100 request/bulan, tanpa kartu kredit |
| imgbb | [api.imgbb.com](https://api.imgbb.com/) | Gratis tanpa batas |

---

## 📦 Deploy

**Netlify (drag & drop):**
1. Buka [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag file `index.html` ke browser

**Netlify (via GitHub, disarankan — auto-deploy tiap push):**
1. Push repo ini ke GitHub
2. Di Netlify: **New site from Git** → pilih repo ini
3. Build command: _(kosongkan)_ — Publish directory: `/`

**GitHub Pages:**
1. Settings → Pages → Source: branch `main`, folder `/`
2. Akses di `https://<username>.github.io/<repo-name>/`

---

## ⚠️ Batasan yang Diketahui

- Avatar preset D-ID memakai 1 foto contoh resmi (ada watermark) — untuk hasil bersih, upload foto sendiri + isi key imgbb.
- Voice Indonesia D-ID terbatas ke 2 suara resmi Microsoft (Gadis/Ardi) — ini batasan dari Microsoft Azure, bukan dari app.
- Voice ID ElevenLabs harus diambil dari akun sendiri (menu "My Voices") — free tier tidak bisa pakai Voice Library lewat API.
- Daftar model gratis OpenRouter berubah dari waktu ke waktu — kalau ada error "unavailable for free", cek model terbaru dan isi manual di kolom "Model ID Custom".

---

## 📄 Lisensi

MIT License — bebas dipakai, dimodifikasi, dan didistribusikan ulang.

---

## 👤 Author

**Daffa Novendra Aditama**
AI Automation Engineer
[GitHub](https://github.com/Tama260) · [LinkedIn](https://linkedin.com/in/daffanovendraaditama)
