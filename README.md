# عَالَمُ الْفَوَاكِهِ | Dunia Buah-Buahan

Website belajar mufradat Bahasa Arab bertema buah-buahan. Dibuat sebagai website statis, tanpa backend dan tanpa API key.

## Fitur
- 20 kartu kosakata buah: tulisan Arab berharakat, transliterasi, arti Indonesia, dan pelafalan melalui Web Speech API (`ar-SA`).
- Latihan kata tunjuk هَذَا dan هَذِهِ berdasarkan gender kata benda yang digunakan.
- Permainan tebak nama buah dalam Bahasa Arab.
- Permainan mencocokkan kosakata Arab dengan arti bahasa Indonesia.
- Pilihan buah favorit dengan contoh kalimat أُحِبُّ ...
- Kuis 10 soal dan poin.
- Musik instrumental sintetis orisinal melalui Web Audio API. Musik hanya mulai setelah tombol musik ditekan.
- Responsive untuk desktop dan ponsel.

## Menjalankan secara lokal
Cukup buka `index.html` di browser. Untuk pengalaman terbaik, jalankan server lokal, misalnya:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Upload ke GitHub
1. Buat repository baru di GitHub, misalnya `alam-buah-arab`.
2. Ekstrak ZIP ini.
3. Upload `index.html` dan `README.md` ke root repository.
4. Commit perubahan.

Atau gunakan Git:

```bash
git init
git add .
git commit -m "Create Arabic fruit vocabulary learning website"
git branch -M main
git remote add origin https://github.com/USERNAME/alam-buah-arab.git
git push -u origin main
```

Ganti `USERNAME` dengan username GitHub milikmu.

## Deploy ke Vercel
1. Masuk ke https://vercel.com dan pilih **Add New → Project**.
2. Import repository `alam-buah-arab` dari GitHub.
3. Framework Preset: **Other**.
4. Build Command: kosongkan.
5. Output Directory: `.` (root project).
6. Klik **Deploy**.

Setelah deploy pertama, setiap push ke branch yang terhubung akan memicu deployment baru.

## Catatan pelafalan
Audio menggunakan suara Arab yang tersedia di browser/perangkat. Ketersediaan dan kualitas suara `ar-SA` bergantung pada sistem operasi dan browser. Musik latar dibuat secara sintetis di browser dan tidak memerlukan file musik eksternal.


## Fitur versi Kelas 3 MI
- Halaman registrasi nama siswa sebelum masuk.
- Musik instrumental dimulai setelah siswa menekan tombol mulai (mengikuti aturan autoplay browser).
- Ilustrasi maskot buah 3D dengan animasi gerak mengambang.
- Laporan hasil belajar berisi nama, nilai, jumlah jawaban benar, total latihan, bintang, dan rincian aktivitas.
- Hasil dapat dicetak atau disimpan sebagai PDF melalui dialog cetak browser.

Pastikan `index.html`, `README.md`, dan `fruit-mascots-3d.png` berada dalam folder root repository GitHub.
