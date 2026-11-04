# MY GROWTH — Android PWA

## Isi aplikasi
- Jadwal mingguan: freelance Senin/Rabu/Jumat/Sabtu pukul 20.30; kelas Jepang Selasa/Kamis; Minggu fleksibel.
- Tracker 30 hari, checklist project KOPI SENJA, income tracker, personal branding checklist.
- Timer fokus 60 menit.
- Ekspor jadwal freelance berulang ke Google Calendar melalui file `.ics`.

## Cara pasang di Android
1. Upload isi folder ini ke hosting HTTPS (contoh GitHub Pages).
2. Buka URL website dari Google Chrome Android.
3. Pilih menu ⋮ > Add to Home screen / Install app.
4. Buka aplikasi dari ikon MY GROWTH.

PWA memerlukan HTTPS atau localhost agar service worker dan instalasi berfungsi.

## Google Calendar
1. Di aplikasi, buka tab Jadwal > Unduh jadwal .ics.
2. Buka Google Calendar melalui browser desktop.
3. Settings > Import & export > Import, lalu pilih file `my-growth-freelance-schedule.ics`.
4. Periksa zona waktu Asia/Jakarta dan notifikasi 10 menit sebelum acara.

File kalender hanya memasukkan sesi freelance (Senin, Rabu, Jumat, Sabtu, 20.30–21.30 WIB). Jam kelas Jepang belum dimasukkan karena jam kelas belum diberikan.

## Batasan notifikasi
- Izin notifikasi browser bisa diminta dari aplikasi.
- Timer 60 menit dan notifikasi selesai bekerja saat halaman tetap terbuka.
- Web app ini tidak menjadwalkan notifikasi lokal yang andal saat browser/aplikasi benar-benar ditutup. Gunakan Google Calendar untuk pengingat terjadwal di background.
- Dukungan notifikasi PWA Android bergantung pada Chrome, izin notifikasi, pengaturan baterai, dan versi Android.

## Privasi dan data
Data tracker disimpan lokal di browser perangkat (`localStorage`), tidak tersinkron otomatis antarperangkat. Jangan hapus data situs tanpa backup.

## Instagram launch planner
Tab Instagram berisi:
- Checklist setup akun dari nol (username, foto profil, bio, kontak, highlight, template).
- Jadwal rutin: Rabu 19.30 publish, Jumat 20.30 design/caption, Sabtu 17.00 finalisasi dan scheduling, Minggu 10.00 publish.
- Kalender konten 30 hari dengan 8 ide post dan tugas persiapan.
- Checklist kualitas konten sebelum publish.

Jadwal posting adalah titik awal untuk diuji, bukan klaim jam optimal. Evaluasi Insights setelah 3–4 minggu.


## Pindah data antara Android dan laptop
- Buka tab Jadwal → Backup & pindah perangkat → Ekspor backup pada perangkat sumber.
- Pindahkan file `.json` ke perangkat tujuan (misalnya melalui Drive atau kabel).
- Buka MY GROWTH di perangkat tujuan → Impor backup → pilih file tersebut.
- Impor mengganti data lokal pada perangkat tujuan. Ekspor backup lama terlebih dahulu jika ingin menyimpannya.
- Ini adalah pemindahan backup manual, bukan sinkronisasi cloud otomatis.

## Tampilan
- Mobile-first dengan navigasi bawah pada layar kecil agar nyaman di Android.
- Layout melebar dan kartu lebih lapang pada laptop/desktop.
- Tema navy dan orange.


## MY GROWTH v3 — agenda harian
- Home menampilkan agenda berdasarkan hari lokal perangkat dan memperbarui status waktunya setiap menit.
- Checklist agenda tersimpan per tanggal, jadi centang hari ini tidak mengubah checklist besok.
- Jadwal mingguan memiliki blok waktu spesifik untuk coding, desain Instagram, portfolio/client hunting, dan review.
- Jam les Jepang dapat diisi sendiri di tab Jadwal karena jam kelas pengguna belum ditentukan.
- Agenda dan jam les ikut masuk ke file backup.
- Catatan penting: browser tidak dapat menjamin notifikasi terjadwal ketika PWA benar-benar tertutup. Impor file kalender ke Google Calendar untuk pengingat yang lebih andal.
