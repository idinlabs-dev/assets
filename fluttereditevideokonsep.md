# 🎬 iCut — Modern AI Video Editor
### Developed by Idin Iskandar

> **“Your Creativity, Your Story.”**  
> Edit lebih mudah, berkarya tanpa batas.

**iCut** adalah konsep aplikasi video editing modern berbasis kecerdasan buatan (AI) yang menggabungkan kemudahan penggunaan untuk pemula dengan fitur profesional untuk content creator. Terinspirasi dari kemudahan CapCut, fleksibilitas Alight Motion, dan kemampuan editing profesional Adobe Premiere Pro, tetapi memiliki identitas serta pengalaman pengguna tersendiri.

---

# 1. 📋 Identitas Aplikasi

| Keterangan | Detail |
|---|---|
| Nama Aplikasi | **iCut** |
| Nama Lengkap | iCut – AI Video Editor |
| Developer | Idin Iskandar |
| Kategori | Video Editing & Creative Tools |
| Platform | Android, iOS, Windows, macOS, Web |
| Target Pengguna | Pemula, Content Creator, Videografer, UMKM |
| Konsep | Modern, Minimalist, Futuristic |
| Model Bisnis | Freemium & Premium |
| Tema Utama | Dark Mode |
| Teknologi Unggulan | Artificial Intelligence |
| Versi Awal | v1.0.0 |
| Bahasa Default | Indonesia & Inggris |

### Alternatif slogan
- **Create Without Limits.**
- **One Cut, Endless Creativity.**
- **Edit Smarter, Create Faster.**
- **Your Vision, Made Simple.**
- **Satu Sentuhan, Sejuta Kreasi.**

---

# 2. 🎨 Konsep Desain UI/UX

## 2.1 Design Philosophy

iCut menggunakan konsep desain:

- Modern minimalist.
- Futuristic dark interface.
- Glassmorphism secukupnya.
- Rounded corner.
- Smooth micro-interactions.
- Clean typography.
- Desain responsif.
- Animasi antarmuka yang ringan.
- Navigasi yang mudah dipahami.
- Fokus pada konten pengguna.
- Nyaman digunakan dengan satu tangan.

## 2.2 Color Palette

Kombinasi warna hitam gelap, electric purple, dan cyan sebagai identitas utama iCut.

| Warna | HEX Code | Penggunaan |
|---|---|---|
| 🖤 Midnight Black | `#09090B` | Background utama |
| Dark Surface | `#131316` | Panel dan navigasi |
| Dark Card | `#1C1C22` | Card dan container |
| 🟣 Electric Purple | `#8B5CF6` | Warna utama |
| 💜 Light Purple | `#A78BFA` | Highlight |
| 🔵 Neon Cyan | `#22D3EE` | AI dan aksen |
| ⚪ Pure White | `#FFFFFF` | Teks utama |
| Gray | `#A1A1AA` | Teks sekunder |
| 🟢 Success Green | `#22C55E` | Status berhasil |
| 🔴 Danger Red | `#EF4444` | Hapus dan peringatan |
| 🟡 Premium Gold | `#FBBF24` | Fitur premium |

### Gradient utama

```css
background: linear-gradient(
  135deg,
  #8B5CF6 0%,
  #6366F1 50%,
  #22D3EE 100%
);
```

## 2.3 Typography

| Elemen | Font | Ukuran |
|---|---|---|
| Logo | Sora ExtraBold | 32px |
| Heading | Plus Jakarta Sans Bold | 24px |
| Subheading | Plus Jakarta Sans SemiBold | 18px |
| Body | Inter Regular | 14px |
| Button | Inter SemiBold | 14px |
| Caption | Inter Medium | 12px |
| Timeline | JetBrains Mono | 11px |

## 2.4 Design System

- Border radius button: `14px`
- Border radius card: `20px`
- Border radius modal: `24px`
- Padding utama: `16px`
- Grid spacing: `8px`
- Tinggi tombol utama: `56px`
- Area sentuh ikon: minimal `48dp`
- Ukuran ikon: `22–24px`
- Durasi animasi: `150–300ms`
- Icon library: Lucide Icons atau Phosphor Icons.
- Mendukung pengaturan ukuran teks dan reduced motion.

---

# 3. 💎 Konsep Logo iCut

Logo menggunakan gabungan simbol:

- Huruf **i** sebagai identitas Idin Iskandar.
- Huruf **C** sebagai identitas Cut.
- Simbol gunting.
- Simbol play video.
- Simbol potongan timeline.
- Aksen kilauan AI.

### Karakteristik logo
- Bentuk geometris sederhana.
- Mudah dikenali dalam ukuran kecil.
- Menggunakan gradient purple dan cyan.
- Background hitam.
- Memiliki versi monokrom.
- Memiliki versi horizontal dan app icon.

### Contoh konsep teks

```text
        ◩
      iCut
  AI VIDEO EDITOR

Developed by Idin Iskandar
```

---

# 4. 📱 Struktur Halaman Aplikasi

## 4.1 Splash Screen

Halaman pertama ketika aplikasi dibuka.

**Elemen:**
- Logo iCut di tengah.
- Background midnight black.
- Animasi logo muncul.
- Efek cahaya gradient.
- Loading indicator minimalis.
- Nama developer di bawah.

```text
┌──────────────────────────────┐
│                              │
│                              │
│                              │
│             ◩                │
│            iCut              │
│                              │
│    Create Without Limits     │
│                              │
│          ━━━━━━━             │
│                              │
│                              │
│                              │
│        Developed by          │
│        Idin Iskandar         │
└──────────────────────────────┘
```

---

## 4.2 Onboarding Screen

Tampilan pengenalan fitur untuk pengguna baru.

### Slide 1 — Easy Video Editing
Edit video dengan mudah menggunakan berbagai alat profesional.

### Slide 2 — Powered by AI
Hapus background, buat subtitle otomatis, dan tingkatkan kualitas video.

### Slide 3 — Trending Templates
Gunakan template menarik untuk membuat konten dalam hitungan menit.

### Slide 4 — Start Creating
Mulai perjalanan kreatif bersama iCut.

**Pilihan pengguna:**
- Masuk dengan Google.
- Masuk dengan Apple.
- Masuk menggunakan email.
- Lanjutkan sebagai tamu.
- Lewati onboarding.

---

## 4.3 Home Screen

Halaman utama dirancang agar pengguna dapat langsung membuat project tanpa melalui banyak langkah.

### Wireframe Home Screen

```text
┌─────────────────────────────────┐
│ iCut                  ♕ Pro  ⚙ │
│                                 │
│ Halo, Creator! 👋               │
│ Apa yang ingin kamu buat?       │
│                                 │
│ ┌─────────────────────────────┐ │
│ │                             │ │
│ │              ＋             │ │
│ │        Project Baru         │ │
│ │   Mulai membuat video       │ │
│ │                             │ │
│ └─────────────────────────────┘ │
│                                 │
│  ✨ AI     ✂ Auto    ◉ Photo    │
│  Studio    Cut       Editor     │
│                                 │
│  🎤 Audio  CC Auto   ◇ More     │
│  Tools     Caption   Tools      │
│                                 │
│ Project Saya          Semua >   │
│                                 │
│ ┌───────────┐ ┌───────────┐    │
│ │           │ │           │    │
│ │ Thumbnail │ │ Thumbnail │    │
│ │      0:25 │ │      1:30 │    │
│ └───────────┘ └───────────┘    │
│ My Project    Cinematic         │
│                                 │
│ Template Trending      Semua >  │
│                                 │
│ ┌────────┐┌────────┐┌────────┐ │
│ │        ││        ││        │ │
│ └────────┘└────────┘└────────┘ │
│                                 │
├─────────────────────────────────┤
│  Home  Template  AI  Cloud  Me  │
└─────────────────────────────────┘
```

### Fitur Home Screen

- New Project.
- Quick Edit.
- Auto Cut.
- AI Studio.
- Photo Editor.
- Recent Project.
- Draft Project.
- Favorite Project.
- Template Trending.
- Cloud Storage.
- Tutorial Editing.
- Search Project.
- Project Folder.
- Notifikasi.
- Shortcut yang dapat dikustomisasi.

---

## 4.4 Bottom Navigation

| Menu | Fungsi |
|---|---|
| 🏠 Home | Dashboard dan project |
| 🎨 Template | Kumpulan template |
| ✨ AI Studio | Seluruh fitur AI |
| ☁️ Cloud | Penyimpanan online |
| 👤 Profile | Akun dan pengaturan |

Menu **AI Studio** memiliki tampilan tombol gradient yang sedikit lebih menonjol sebagai fitur unggulan iCut.

---

# 5. 🎞️ Halaman Utama Video Editor

Ini merupakan bagian terpenting dari aplikasi.

### Konsep Layout Editor Mobile

```text
┌─────────────────────────────────┐
│ ✕     My Project    1080P  ↑    │
├─────────────────────────────────┤
│                                 │
│                                 │
│       ┌─────────────────┐       │
│       │                 │       │
│       │                 │       │
│       │  VIDEO PREVIEW  │       │
│       │                 │       │
│       │                 │       │
│       └─────────────────┘       │
│                                 │
│  ⛶        ◀  ▶  ▶|       ↶ ↷   │
│                                 │
│ 00:05 / 00:30            ◇  ⊕  │
├─────────────────────────────────┤
│ 00:00    00:05    00:10   00:15│
│              │                  │
│ ┌────────────│──────────────┐ + │
│ │ ▧ ▧ ▧ ▧ ▧  │ ▧ ▧ ▧ ▧ ▧ ▧ │   │
│ └────────────│──────────────┘   │
│ ┌────────────│──────────────┐   │
│ │ ♫ Audio ∿∿∿│∿∿∿∿∿∿∿∿∿∿∿∿ │   │
│ └────────────│──────────────┘   │
│      ┌───────│──────┐           │
│      │ T Text│Layer │           │
│      └───────│──────┘           │
├─────────────────────────────────┤
│ Edit Audio Text Overlay Effects │
│  ✂    ♫     T      ◩      ✨   │
└─────────────────────────────────┘
```

## 5.1 Top Bar

- Keluar editor.
- Nama project.
- Cloud save status.
- Pilihan resolusi.
- Pengaturan project.
- Export video.
- Riwayat perubahan.

## 5.2 Video Preview

- Real-time preview.
- Pinch to zoom.
- Drag and drop.
- Rotate gesture.
- Fullscreen preview.
- Safe area untuk media sosial.
- Alignment guides.
- Grid overlay.
- Before and after.
- Preview quality.
- Background transparency.
- Multi-layer selection.

## 5.3 Playback Control

- Play/Pause.
- Next frame.
- Previous frame.
- Jump to start.
- Jump to end.
- Loop playback.
- Undo.
- Redo.
- Timecode.
- Add keyframe.
- Screenshot frame.

## 5.4 Advanced Timeline

- Multi-track timeline.
- Thumbnail video.
- Audio waveform.
- Zoom timeline menggunakan dua jari.
- Magnetic timeline.
- Snapping.
- Frame-by-frame editing.
- Drag and drop layer.
- Ripple editing.
- Timeline marker.
- Lock layer.
- Hide layer.
- Mute track.
- Group layer.
- Nested sequence.
- Color label.
- Multi-select clip.
- Copy dan paste attributes.
- Compound clip.
- Adjustment layer.

---

# 6. 🛠️ Fitur Dasar Video Editing

## 6.1 Video Tools

| Fitur | Fungsi |
|---|---|
| Split | Memotong video pada playhead |
| Trim | Memangkas durasi |
| Cut | Menghapus bagian tertentu |
| Merge | Menggabungkan video |
| Crop | Memotong area tampilan |
| Resize | Mengubah ukuran |
| Rotate | Memutar video |
| Mirror | Membalik tampilan |
| Reverse | Memutar video terbalik |
| Freeze | Membekukan frame |
| Duplicate | Menggandakan clip |
| Replace | Mengganti media |
| Delete | Menghapus clip |
| Opacity | Mengatur transparansi |
| Blend | Menggabungkan tampilan layer |
| Stabilize | Mengurangi guncangan |
| Motion Blur | Memberikan efek gerakan |
| Reduce Flicker | Mengurangi kedipan |
| Extract Audio | Memisahkan audio dari video |
| Enhance | Meningkatkan tampilan video |
| Masking | Menampilkan area tertentu |
| Transform | Mengatur posisi dan skala |
| Keyframe | Membuat perubahan animasi |
| Remove Background | Menghapus latar belakang |
| Chroma Key | Menghapus warna tertentu |

---

# 7. ⚡ Speed & Velocity Editing

Fitur penting untuk membuat video cinematic, jedag-jedug, dan konten kreatif.

### Normal Speed
- Kecepatan `0.1x – 100x`.
- Preserve audio pitch.
- Smooth slow motion.
- Frame blending.
- Optical flow.
- Time remapping.

### Curve Speed

Preset:

- Montage.
- Hero.
- Bullet.
- Jump Cut.
- Flash In.
- Flash Out.
- Cinematic.
- Beat Drop.
- Slow Fast Slow.
- Custom Curve.

### Advanced Graph Editor

- Linear.
- Ease In.
- Ease Out.
- Ease In Out.
- Bounce.
- Elastic.
- Custom Bézier Curve.
- Velocity Graph.
- Value Graph.

Pengguna dapat membuat preset kecepatan sendiri dan menyimpannya.

---

# 8. 🤖 AI Studio — Fitur Unggulan iCut

AI Studio menjadi salah satu pembeda utama iCut dengan aplikasi editor video lainnya.

## 8.1 AI Auto Edit

Pengguna hanya perlu memilih beberapa video dan foto, kemudian AI membantu menyusun video secara otomatis.

AI dapat dirancang untuk:

- Memilih bagian video terbaik.
- Menghapus bagian yang tidak diperlukan.
- Menyesuaikan potongan dengan musik.
- Menambahkan transisi.
- Membuat subtitle.
- Menambahkan efek.
- Melakukan color correction.
- Menentukan durasi.
- Menyesuaikan rasio video.

Pilihan style:

- Cinematic.
- Travel.
- Daily Vlog.
- Wedding.
- Gaming.
- Podcast.
- Product Promotion.
- TikTok/Reels.
- Documentary.
- Jedag-Jedug.

---

## 8.2 AI Assistant — iCut Copilot

Fitur editing menggunakan perintah bahasa alami.

Pengguna dapat mengetik perintah seperti:

> "Buat video ini menjadi cinematic dengan warna hangat dan tambahkan musik santai."

> "Hapus semua bagian ketika saya diam."

> "Buat subtitle bahasa Indonesia dengan animasi karaoke."

> "Potong video ini menjadi 5 konten pendek untuk TikTok."

> "Tambahkan zoom setiap kali saya menyebutkan kata penting."

> "Buat durasi video menjadi 30 detik mengikuti beat musik."

### Konsep tampilan

```text
┌─────────────────────────────────┐
│ ✨ iCut Copilot             ✕   │
│                                 │
│ Apa yang ingin kamu edit?       │
│                                 │
│ [ Buat video cinematic ]        │
│ [ Hapus bagian diam    ]        │
│ [ Tambahkan subtitle   ]        │
│ [ Sinkronkan musik     ]        │
│                                 │
│ ┌─────────────────────────────┐ │
│ │ Ketik perintah editing... 🎤│ │
│ └─────────────────────────────┘ │
│                                 │
│       [ Generate Edit ]         │
└─────────────────────────────────┘
```

AI menghasilkan perubahan dalam bentuk preview yang dapat diterima, dimodifikasi, atau dibatalkan pengguna.

---

## 8.3 Daftar Fitur AI Canggih

| Fitur | Deskripsi |
|---|---|
| AI Background Remover | Menghapus background tanpa green screen |
| AI Object Removal | Menghapus objek yang mengganggu |
| AI Video Enhancer | Meningkatkan kualitas visual |
| AI Upscaler | Meningkatkan resolusi video |
| AI Auto Caption | Membuat subtitle otomatis |
| AI Translator | Menerjemahkan subtitle |
| AI Dubbing | Dubbing ke berbagai bahasa |
| AI Text to Speech | Mengubah teks menjadi suara |
| AI Speech to Text | Mengubah suara menjadi teks |
| AI Voice Cloning | Membuat suara sintetis dengan persetujuan pemilik suara |
| AI Noise Reduction | Mengurangi kebisingan |
| AI Vocal Isolation | Memisahkan vokal dan musik |
| AI Music Generator | Membuat musik berdasarkan deskripsi |
| AI Sound Effect | Membuat efek suara |
| AI Beat Detection | Mendeteksi ketukan musik |
| AI Motion Tracking | Mengikuti pergerakan objek |
| AI Auto Reframe | Menyesuaikan framing berdasarkan objek |
| AI Smart Crop | Memotong video secara cerdas |
| AI Color Grading | Menyesuaikan warna video |
| AI Relight | Mengubah pencahayaan |
| AI Image Generator | Membuat gambar dari teks |
| AI Text to Video | Membuat video berdasarkan deskripsi |
| AI Image to Video | Memberikan gerakan pada gambar |
| AI Script Generator | Membuat naskah konten |
| AI Thumbnail Generator | Membuat thumbnail |
| AI Highlight Detection | Mendeteksi momen menarik |
| AI Silence Remover | Menghapus bagian tanpa suara |
| AI Filler Word Removal | Menghapus kata pengisi seperti “eee” |
| AI Video Summary | Meringkas isi video |
| AI Frame Interpolation | Menambahkan frame perantara |
| AI Smart Search | Mencari isi video berdasarkan deskripsi |
| AI Content Repurpose | Mengubah video panjang menjadi konten pendek |

---

# 9. 🎵 Audio Editing Studio

## 9.1 Audio Tools

- Import MP3, WAV, AAC, FLAC, M4A.
- Extract audio dari video.
- Voice recording.
- Voice over.
- Multi-track audio.
- Audio trimming.
- Audio splitting.
- Audio fade in/out.
- Audio normalization.
- Volume keyframe.
- Pitch adjustment.
- Audio speed.
- Stereo balance.
- Audio ducking.
- Audio synchronization.
- Noise reduction.
- Echo removal.
- Vocal isolation.
- Bass booster.
- Equalizer.
- Compressor.
- Limiter.
- Reverb.
- Delay.
- Loudness meter.

## 9.2 Voice Effects

- Robot.
- Deep Voice.
- Chipmunk.
- Monster.
- Radio.
- Telephone.
- Echo.
- Cave.
- Studio Voice.
- Megaphone.
- Retro.
- Cartoon.
- Alien.
- Custom Voice Effect.

## 9.3 Music Library

Kategori musik dengan lisensi penggunaan yang jelas:

- Trending.
- Cinematic.
- Lofi.
- EDM.
- DJ Remix.
- Acoustic.
- Happy.
- Sad.
- Romantic.
- Gaming.
- Horror.
- Corporate.
- Podcast.
- Travel.
- Motivational.
- Instrumental.
- Royalty-free.

## 9.4 Smart Beat Sync

Fitur khusus untuk membuat video mengikuti irama musik.

- Auto beat detection.
- Manual beat marker.
- BPM analyzer.
- Auto cut on beat.
- Flash on beat.
- Zoom on beat.
- Shake on beat.
- Bass synchronization.
- Beat strength adjustment.

---

# 10. 🔤 Text & Subtitle Editor

### Text Tools

- Add text.
- Rich text editor.
- Font library.
- Import font `.ttf` dan `.otf`.
- Bold.
- Italic.
- Underline.
- Letter spacing.
- Line spacing.
- Text alignment.
- Curved text.
- Vertical text.
- Text background.
- Stroke.
- Shadow.
- Glow.
- Gradient text.
- 3D text.
- Text mask.
- Text tracking.

### Text Animation

**In Animation**
- Fade In.
- Pop Up.
- Slide In.
- Typewriter.
- Zoom In.
- Bounce In.

**Out Animation**
- Fade Out.
- Fly Out.
- Zoom Out.
- Dissolve.
- Drop Out.

**Loop Animation**
- Floating.
- Glitch.
- Pulse.
- Shake.
- Neon Flicker.
- Wave.
- Spin.

### Subtitle Professional

- Auto caption.
- Deteksi bahasa otomatis.
- Subtitle bilingual.
- Highlight kata aktif.
- Karaoke caption.
- Word-by-word animation.
- Deteksi pembicara.
- Subtitle correction.
- Subtitle timeline editor.
- Import dan export SRT.
- Import dan export VTT.
- Batch edit caption.
- Custom subtitle preset.
- Sensor kata otomatis.
- Emoji suggestion.
- Subtitle safe area.

---

# 11. 🎨 Filters & Color Grading

## Basic Adjustment

- Brightness.
- Contrast.
- Saturation.
- Exposure.
- Temperature.
- Tint.
- Highlights.
- Shadows.
- Whites.
- Blacks.
- Sharpen.
- Clarity.
- Fade.
- Vignette.
- Grain.
- Vibrance.

## Professional Color Grading

- RGB Curves.
- Luma Curves.
- HSL Adjustment.
- Color Wheels.
- Lift, Gamma, Gain.
- White Balance.
- Selective Color.
- Color Match.
- Import LUT `.cube`.
- Custom LUT.
- Histogram.
- Waveform Monitor.
- Vectorscope.
- RGB Parade.
- HDR support pada perangkat kompatibel.

## Filter Categories

- Cinematic.
- Vintage.
- Retro.
- Film.
- Moody.
- Black & White.
- Warm.
- Cold.
- Travel.
- Food.
- Nature.
- Portrait.
- Neon.
- Cyberpunk.
- Aesthetic.
- Indonesian Tropical.

---

# 12. ✨ Video Effects

| Kategori | Contoh Efek |
|---|---|
| Basic | Blur, Sharpen, Glow |
| Party | Flash, Disco, Strobe |
| Glitch | RGB Split, Digital Error |
| Cinematic | Film Grain, Lens Flare |
| Retro | VHS, Old TV, Film Dust |
| Light | Light Leak, Neon, Rainbow |
| Distortion | Fisheye, Warp, Ripple |
| Motion | Shake, Zoom, Motion Blur |
| Nature | Rain, Snow, Fog |
| Fantasy | Magic, Sparkle, Lightning |
| Comic | Halftone, Sketch, Cartoon |
| 3D | Perspective, Rotation, Depth |
| Camera | Handheld, Focus, Shutter |
| Gaming | HUD, Damage, Speedline |
| Audio Reactive | Beat Flash, Spectrum |

Setiap efek memiliki pengaturan:

- Intensity.
- Speed.
- Duration.
- Direction.
- Opacity.
- Blend mode.
- Keyframe.
- Mask.
- Favorite.
- Save as preset.

---

# 13. 🔄 Video Transitions

### Basic
- Fade.
- Dissolve.
- Swipe.
- Slide.
- Push.
- Zoom.
- Blur.
- Spin.

### Advanced
- Camera Shake.
- Whip Pan.
- Seamless Zoom.
- Motion Blur.
- Glitch Transition.
- Flash Transition.
- RGB Split.
- Light Leak.
- Film Burn.
- Ink Splash.
- Lens Transition.
- Pixel Transition.
- Morph Transition.
- 3D Cube.
- Page Turn.

### Smart Transition
- AI Match Cut.
- Beat Transition.
- Color Match Transition.
- Object Match Transition.
- Motion Match Transition.

**Pengaturan tambahan:**
- Durasi transisi.
- Arah transisi.
- Easing.
- Apply to all.
- Random transition.
- Save preset.

---

# 14. 🧩 Overlay, Layer & Masking

## Overlay

- Tambahkan video di atas video.
- Tambahkan foto.
- Picture-in-picture.
- Transparent PNG.
- GIF overlay.
- Animated sticker.
- Watermark milik pengguna.
- Screen recording.
- Multiple overlay.
- Layer grouping.

## Blend Mode

- Normal.
- Multiply.
- Screen.
- Overlay.
- Darken.
- Lighten.
- Soft Light.
- Hard Light.
- Difference.
- Color Dodge.
- Color Burn.
- Add.

## Masking

- Rectangle.
- Circle.
- Heart.
- Star.
- Split.
- Mirror.
- Linear.
- Custom pen mask.
- Bézier mask.
- Feather.
- Invert mask.
- Animated mask.
- AI subject mask.
- Mask tracking.

---

# 15. 🎯 Motion Tracking & Keyframe
Motion Tracking
Pengguna dapat memilih objek untuk diikuti oleh:

Text.
Sticker.
Emoji.
Blur.
Mosaic.
Image.
Video overlay.
Effect.
Spotlight.

Keyframe Properties
Position X dan Y.
Scale.
Rotation.
Opacity.
Anchor point.
Volume.
Blur.
Color.
Effect intensity.
Crop.
Mask.
Speed.
Professional Keyframe Editor
Copy keyframe.
Paste keyframe.
Multi-select.
Reverse keyframe.
Loop animation.
Custom easing.
Graph editor.
Motion path.
Keyframe preset.

16. 🖼️ Template Marketplace
Pengguna dapat menggunakan template siap pakai atau membuat template sendiri.

Kategori Template
Trending.
Viral.
Jedag-Jedug.
Cinematic.
Wedding.
Birthday.
Graduation.
Travel.
Fashion.
Product Promotion.
Business.
Ramadan.
Idulfitri.
Tahun Baru.
Gaming.
Podcast.
Photo Slideshow.
Anniversary.
Aesthetic.
Daily Vlog.

Template Detail :
┌─────────────────────────────────┐
│ ← Template                  ♡  │
│                                 │
│       ┌─────────────────┐       │
│       │                 │       │
│       │    TEMPLATE     │       │
│       │     PREVIEW     │       │
│       │                 │       │
│       └─────────────────┘       │
│                                 │
│ Cinematic Memories              │
│ By @Creator                     │
│                                 │
│ 12 Media • 18 Detik • 9:16      │
│                                 │
│ ♡ 12.5K   ↗ Share   ☆ Save     │
│                                 │
│ [     Gunakan Template       ]  │
└─────────────────────────────────┘


Fitur Template Creator
Publish template.
Simpan sebagai template pribadi.
Tentukan jumlah media.
Placeholder teks.
Placeholder foto dan video.
Template analytics.
Jumlah penggunaan.
Like dan komentar.
Follow creator.
Creator verification.
Monetisasi template.
Sistem royalti yang transparan.
Laporan pelanggaran hak cipta.
