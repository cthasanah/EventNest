# Project Brief: EventNest

## Goal
Platform rasmi digital untuk menguruskan jemputan event, hebahan maklumat, dan kutipan RSVP bagi ahli Kelab Badan Kebajikan dengan mudah.

## Audience
Ahli-ahli Kelab Badan Kebajikan dan tetamu jemputan yang ingin mendapatkan maklumat acara serta membuat pengesahan kehadiran.

## Stack
- **HTML & Tailwind CSS (via CDN):** Boleh terus design rupa luaran (frontend) dalam satu fail tanpa perlu setup build tools yang rumit.
- **Formspree / Embed Google Form:** Menguruskan data borang pendaftaran tanpa perlu bina pangkalan data (database) sendiri.
- **Netlify:** Pilihan hosting percuma yang membolehkan website live terus secara drag-and-drop.

## Pages
1. `index.html` (Home/Invitation): Menampilkan tajuk utama acara, ucapan aluan, dan butang tindakan (Call-to-Action) utama.
2. `details.html` (Event Details): Memaparkan info kritikal acara seperti tarikh, masa, lokasi (pautan peta), dan tentatif program.
3. `rsvp.html` (Registration): Ruangan bersih khusus untuk borang pendaftaran dan pengesahan kehadiran peserta.

## Features (max 3)
1. **Master Navbar:** Menu navigasi statik yang konsisten di atas setiap page untuk memudahkan pelawat bertukar halaman.
2. **Event Info Cards:** Susunan maklumat logistik acara yang kemas, jelas, dan responsif (mesra peranti mudah alih).
3. **Interactive RSVP Form:** Borang digital untuk mengumpul maklumat nama, nombor telefon, dan status kehadiran peserta secara terus.

## Non-goals
- Sistem log masuk pengurus atau ahli (User Authentication/Login).
- Pangkalan data berpusat sendiri (Custom Backend Database).
- Dashboard atau Admin Panel dinamik untuk kemas kini kandungan.

## Build order
1. **File Setup:** Cipta satu folder utama dan sediakan fail `index.html`, `details.html`, dan `rsvp.html`.
2. **Navbar Template:** Rekah satu navigation bar yang berfungsi dengan hyperlink biasa, kemudian copy ke ketiga-tiga fail.
3. **Build Home Page:** Selesaikan reka bentuk ruangan jemputan di `index.html`.
4. **Build Details Page:** Masukkan maklumat atur cara dan logistik acara di `details.html`.
5. **Build RSVP Form:** Sediakan borang input di `rsvp.html` dan sambungkan ke backend (Formspree/Google Form).
6. **Go Live:** Tarik folder projek ke Vercel untuk deployment.

## Success check
Ketiga-tiga halaman boleh diakses, menu navigasi berfungsi sepenuhnya tanpa pautan rosak (broken links), dan satu data ujian (test submission) borang RSVP berjaya dihantar serta direkodkan.
