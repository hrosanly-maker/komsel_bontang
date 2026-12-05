# KOMSEL Bontang

Aplikasi web komunitas (satu berkas `index.html`, tanpa server dan tanpa instalasi). Data awal kosong.

## Cara deploy ke GitHub Pages

1. Ekstrak zip ini. Hasilnya langsung tiga berkas: `index.html`, `README.md`, `.nojekyll`.
2. Buat repository baru di GitHub (Public).
3. Unggah **berkas-berkasnya** (bukan berkas zip, bukan folder pembungkus) lewat **Add file > Upload files**, lalu **Commit changes**. `index.html` harus tampil di halaman utama repository (paling atas, bukan di dalam folder).
4. Buka **Settings > Pages**. **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1-2 menit lalu muat ulang halaman Settings > Pages; alamat aplikasi muncul di bagian atas:
   `https://<username>.github.io/<nama-repo>/`

## Jika muncul 404

- `index.html` berada di dalam folder (mis. `komsel-bontang/index.html`): pindahkan ke root repository, atau tambahkan nama folder di alamat.
- Pages belum diaktifkan, atau branch/folder salah (harus `main` dan `/ (root)`).
- Repository Private pada akun gratis tidak bisa memakai Pages: ubah menjadi Public.
- Baru saja dideploy: tunggu beberapa menit, lalu tekan Ctrl+F5.
- Nama berkas harus persis `index.html` (huruf kecil).

## Catatan

- Data tersimpan di browser masing-masing perangkat (localStorage), bukan di server.
- Sandi admin ada di `index.html` (`ADMIN_PASS`) dan bisa dibaca siapa saja yang membuka kode sumber. Ganti sebelum dipakai.
