# School of Indonesia - Virtual Network Simulator

Repositori ini berisi dokumentasi dan artefak pengembangan proyek **School of Indonesia**, sebuah game edukasi multipemain berbasis Roblox yang memadukan simulasi lingkungan sekolah di Indonesia dengan sistem pembelajaran jaringan komputer interaktif.

## 🎯 Cara Menjalankan atau Menggunakan Repositori

### Prerequisites
- Roblox Studio terbaru
- Rojo (optional, untuk sync kode)
- Git untuk version control

### Langkah Setup
1. Clone repository ini:
   ```bash
   git clone https://github.com/Skeyiae/uts-school-of-indonesia-23312223.git
   cd uts-school-of-indonesia-23312223
   ```

2. Buka Roblox Studio dan load project file (jika tersedia)

3. Baca dokumentasi di folder `docs/` untuk memahami fitur-fitur yang tersedia

4. Untuk development dengan Rojo:
   ```bash
   rojo serve
   ```
   Lalu connect dari Roblox Studio menggunakan Rojo plugin

### Struktur Dokumentasi
- `docs/visi-produk.md` - Visi dan misi proyek
- `docs/ruang-lingkup.md` - Scope proyek (in/out of scope)
- `docs/pengguna.md` - Profil target pengguna
- `docs/kebutuhan-fungsional.md` - Daftar kebutuhan fungsional
- `docs/kebutuhan-nonfungsional.md` - Daftar kebutuhan non-fungsional
- `docs/user-stories.md` - User stories dengan format standar
- `docs/acceptance-criteria.md` - Kriteria penerimaan untuk setiap fitur

## Tujuan Proyek
Menciptakan media pembelajaran interaktif berbasis game 3D yang menyenangkan dan mudah diakses oleh siswa, di mana pemain dapat merasakan suasana sekolah virtual sekaligus menguji pemahaman materi pelajaran secara kompetitif maupun kolaboratif.

## Masalah Pengguna yang Ingin Diselesaikan
- **Kurangnya minat belajar pada metode kuis konvensional:** Siswa sering merasa jenuh dengan latihan soal berbasis teks yang monoton.
- **Minimnya ruang interaksi belajar virtual yang relevan dengan konteks lokal:** Banyak game edukasi belum menghadirkan nuansa sekolah Indonesia yang akrab dengan keseharian siswa.
- **Kebutuhan evaluasi pemahaman yang cepat dan terukur:** Guru atau penyelenggara membutuhkan sistem kuis yang dapat langsung menampilkan skor serta peringkat siswa secara real-time.

## Ruang Lingkup Proyek
- **Lingkungan 3D Sekolah:** Pemodelan area sekolah bergaya Indonesia (ruang kelas, area masuk/loker, dan fasilitas pendukung) yang dioptimalkan untuk performa Roblox.
- **Sistem Kuis Interaktif:** Mekanisme pertanyaan pilihan ganda yang mencakup materi pelajaran tingkat SD, SMP, dan SMK.
- **Sistem Skor & Papan Peringkat (Leaderboard):** Pencatatan poin otomatis berdasarkan ketepatan jawaban, mencakup peringkat per sesi kelas maupun peringkat global.
- **Aktivitas Sosial & Mini-Game:** Fitur interaksi antar pemain di area sekolah untuk menjaga keterlibatan pengguna di luar sesi kuis utama.

## Daftar Berkas di Repositori
- `README.md` — Dokumentasi utama yang memuat deskripsi, tujuan, ruang lingkup, dan struktur repositori proyek.
- `docs/` — Dokumen perancangan sistem, alur permainan (game flow), serta daftar kebutuhan fitur.
- `assets/` — Referensi desain antarmuka (UI), tekstur 2D, dan pratinjau model 3D lingkungan sekolah.
- `src/` — Kode sumber skrip permainan (Luau) untuk sistem kuis, interaksi pemain, dan manajemen skor.
