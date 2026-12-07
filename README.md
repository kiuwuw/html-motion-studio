# HTML Motion Studio — Agent Skill (`1080p 60fps` WebGL / Canvas / WebAudio)

Skill siap pakai untuk AI Coding Agent (**Antigravity**, **Claude Code**, **Cursor**, **Codex**) buat bikin **motion graphics video 1080p 60fps** langsung di satu komposisi HTML + Three.js PBR + Canvas2D + Web Audio — lengkap dengan **After Effects Speed-Graph Drawer**, **Beat-Drop MP3 Offset Scrubber**, dan tombol **1-Click Local Render (`0` AI token)**.

---

## ✨ Apa Aja yang Diatur di Skill Ini?

- **1:1 Shape-Morph Match-Cut (`Object/Card → App Window`)** — Transisi *rounded-rectangle morphing* mulus dari objek fisik di meja langsung melar jadi window aplikasi tanpa bikin layout UI di dalamnya gepeng/reflow.
- **2-Frame Sakuga Impact + `40×40px` Pixel-Mosaic Glitch Reveal** — Autofocus reticle zoom ke tengah → 2-frame B&W high-contrast Sakuga invert + radial speed lines → blocky pixel reveal dengan frontier `+ / 1 / 0` deep-glow.
- **Offline Three.js 3D PBR Workbench & Physical Extruded Cards** — Prop meja 3D dengan crossfade *Wireframe → Solid PBR*, permukaan meja *B&W → Full Color bloom*, volumetric sun godrays, dan kartu 3D fisik tebal (*beveled cardstock + linen bump + clearcoat*) dengan *2-half edge-on spin-flip* (`0° → 90° / -90° → 0°`).
- **Apple Keynote Dark Smoked Obsidian Glass UI** — Frosted smoked glass (`backdrop-filter: blur(38px)`), tipografi optikal `InterVariable` (`opsz 32`, Semibold `600`), *Apple Soft Blur-Fade* text entrance, dan *Liquid-Glass Segmented Pill Dock*.
- **Hard Digital / Rage Sound Design + MP3 Offset Timing (`⏱`)** — Sub-thump `808` terdistorsi + micro-glitch stutter (tanpa *windy whoosh* generik), *slow-mo lowpass filter drop* (`18kHz → 380Hz`), plus fitur upload MP3 sendiri lengkap dengan **slider geser posisi mulai lagu (`0.05s` precision + preview bunyi saat pause)** biar gampang ngepasin beat drop.
- **Interactive `🎛 AE Segment Graph Editor` & `🎬 Render` Lokal** — Tweak kurva *Speed/Value Graph* langsung di browser + rekam hasil akhir `1080p 60fps` + audio ke `.mp4` / `.webm` murni lokal tanpa makan token AI.

---

## 🚀 Cara Install Buat Temen Lu

### Opsi 1 — Antigravity (Windows / macOS / Linux)
Clone repo ini langsung ke folder global skills Antigravity:

**Windows (PowerShell):**
```powershell
git clone https://github.com/<USERNAME_GITHUB_LU>/html-motion-studio.git "$env:USERPROFILE\.gemini\config\skills\html-motion-studio"
```

**macOS / Linux:**
```bash
git clone https://github.com/<USERNAME_GITHUB_LU>/html-motion-studio.git "$HOME/.gemini/config/skills/html-motion-studio"
```

### Opsi 2 — Pakai `npx skills` CLI (Otomatis untuk Claude Code / Cursor / Antigravity)
```bash
npx skills add <USERNAME_GITHUB_LU>/html-motion-studio
```

### Opsi 3 — Per-Project (Taruh di Workspace)
Copy folder `html-motion-studio` (yang berisi `SKILL.md`) ke dalam `.agents/skills/html-motion-studio/` atau `.gemini/skills/html-motion-studio/` di project masing-masing.

---

## 💡 Contoh Prompt Setelah Install

> *"Pakai skill `html-motion-studio`, bikinin video motion graphics 15 detik 1080p 60fps: mulai dari slow-mo impact di detik 2.36 dengan AF reticle + Sakuga 2-frame invert, buka 3D PBR cutting-mat workbench lewat blocky pixel glitch reveal, terus kartu di tengah meja shape-morph match-cut jadi dark smoked macOS window yang nampilin 4 kartu 3D produk gue dengan gaya Apple Keynote."*

---

## 📄 License
MIT License — bebas dipakai, dimodifikasi, dan dikembangkan.
