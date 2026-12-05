# KOMSEL Bontang

Aplikasi web komunitas (satu berkas `index.html`, tanpa server dan tanpa instalasi). Data awal kosong.

Fitur: Beranda (sampul geser dengan teks/tautan, Newsfeed, Kelas, Prayer Request), Jadwal ibadah, WA (menyusul), dan Admin (Persembahan, Data Jemaat, Keuangan).

## Cara deploy ke GitHub Pages

1. Buat repository baru di GitHub (mis. `komsel-bontang`), boleh Public.
2. Unggah **isi** folder ini (`index.html`, `README.md`, `.nojekyll`) ke repository: tombol **Add file > Upload files**, lalu **Commit changes**.
3. Buka **Settings > Pages**.
4. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1-2 menit. Alamat aplikasi: `https://<username>.github.io/komsel-bontang/`

Setiap kali `index.html` diganti dan di-commit, situs ikut diperbarui otomatis.

## Catatan penting

- Data (berita, jemaat, persembahan, dll.) tersimpan di **browser masing-masing perangkat** (localStorage), bukan di server. Perangkat lain tidak melihat data yang sama.
- Sandi admin ada di berkas `index.html` (`ADMIN_PASS`, baris awal skrip) dan **bisa dibaca siapa saja** yang membuka kode sumber. Ganti sebelum dipakai, dan jangan anggap ini pengamanan kuat untuk data sensitif.
