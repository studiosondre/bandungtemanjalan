# Bandung Teman Jalan

Website wisata personal Bandung, dibuat sebagai static site. Konten website dikelola melalui Decap CMS di `/admin/` setelah setup autentikasi.

## Mengubah konten

- Semua teks, kontak, paket, harga, destinasi, FAQ, dan foto utama ada di `content/site.json`, melalui formulir admin.
- Gambar yang diunggah melalui CMS masuk ke `images/uploads/` di repository.
- Setiap perubahan CMS tersimpan sebagai commit di branch `main`; GitHub Pages menerbitkan perubahan setelah Pages aktif.

## Setup admin satu kali

1. Buat akun/organisasi Decap Turbo di https://decapcms.com/turbo/.
2. Hubungkan GitHub dan pasang Decap Turbo GitHub App dengan akses hanya ke repo `studiosondre/bandungtemanjalan`.
3. Buat site di Turbo dengan repo ini, branch `main`, config path `admin/config.yml`, dan admin URL `https://studiosondre.github.io/bandungtemanjalan/admin/`.
4. Salin Site ID dari halaman Overview, lalu ganti `YOUR_DECAP_TURBO_SITE_ID` di `admin/config.yml`.

CMS memakai backend `turbo-github` untuk login dan menulis ke GitHub; tidak ada token rahasia di halaman website. Decap CMS gratis dan open-source; Turbo menyediakan paket Free yang mencakup satu site dan satu seat. Cek fitur/ketentuan terbaru sebelum menyambungkan akun.

