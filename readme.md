# Go Digital — Digital Marketing Service

Website profil bisnis dan layanan pemasaran digital **Go Digital** untuk membantu berbagai skala usaha di seluruh Indonesia tumbuh di ekosistem online—melalui strategi konten Instagram & TikTok, manajemen KOL/Influencer, optimasi Food Delivery, hingga peningkatan trafik Google Maps terhubung website.

---

## Tentang Aplikasi Ini

- **Nama usaha:** Go Digital — Digital Marketing Service
- **Tagline:** Bikin Usahamu Laris di Online, Tidak Hanya di Offline
- **Pembuat:** (isi nama lengkapmu)
- **Link aplikasi:** (isi link GitHub Pages, mis. `https://username.github.io/go-digital/`)
- **Status pengerjaan:** US-01 selesai (US-02 s/d US-06 & US-19 dikerjakan bertahap)
- **Fitur bonus yang dikerjakan:** belum ada

---

## Ringkasan Fitur & Kebijakan

- **Satu Sumber Konfigurasi (`GO_DIGITAL_CONFIG`):** Seluruh data bisnis, 4 layanan utama, 4 paket pengelolaan, dan tabel perbandingan fitur dikelola dari satu objek konfigurasi di `index.html`.
- **Tanpa Harga di Website:** Sesuai kebijakan bisnis, nominal biaya tidak ditampilkan di halaman mana pun. Seluruh CTA mengarah ke **Konsultasi Gratis** via WhatsApp.
- **Pesan WhatsApp Terformat Otomatis:** Setiap tombol konsultasi membuka chat WhatsApp bisnis dengan format otomatis (`Nama / Usaha / Lokasi`, plus `Paket diminati` jika berasal dari kartu paket).
- **Responsif (Mobile-First):** Dirancang rapi untuk tampilan ponsel, tablet, dan desktop.

---

## Cara Deploy di GitHub Pages

1. Upload file `index.html`, `README.md`, dan `PROMPTS.md` ke repository GitHub (**Public**).
2. Buka tab **Settings** → **Pages**.
3. Pada bagian **Build and deployment → Branch**, pilih **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
4. Tunggu 1–2 menit lalu refresh halaman untuk mendapatkan link live website.

---

## Cara Memperbarui Data Kontak & Media Sosial

Buka file `index.html`, cari objek `GO_DIGITAL_CONFIG` di bagian `<script>`, lalu ubah nilai sesuai kebutuhan:

- `WA_NUMBER`: Nomor WhatsApp format internasional tanpa `+` dan tanpa `0` (contoh: `62895802267755`)
- `EMAIL`: Email resmi bisnis
- `IG_URL` & `TIKTOK_URL`: Isi tautan profil akun saat sudah siap (jika kosong, otomatis tampil sebagai *Segera Hadir*)

---

## Checklist Akhir (Cek di Link Live)

- [ ] Semua tombol WhatsApp dicoba di HP dan pesan otomatis terisi sesuai format
- [ ] Tidak ada harga paket yang tampil di halaman mana pun
- [ ] Tidak ada link mati dan tampilan rapi di HP maupun laptop
- [ ] Tidak ada file `.env`, API key, atau tautan database internal di repository GitHub
- [ ] Testimoni dan data performa sudah disesuaikan sebelum publikasi luas
- [ ] `PROMPTS.md` dan `README.md` sudah lengkap
