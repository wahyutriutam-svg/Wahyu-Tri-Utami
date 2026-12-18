# Hi... Wahyu (PWA)

Aplikasi aset, kas, ibadah, dan kesehatan. Semua data tersimpan di HP kamu sendiri.

## Isi folder
- `index.html` : aplikasinya
- `manifest.json`, `sw.js` : agar bisa dipasang dan dipakai offline
- `icons/` : ikon dan foto layar pembuka
- `lib/` : pustaka Excel dan PDF (sudah lokal, tidak perlu internet)

## Cara pasang di GitHub Pages (gratis)
1. Buat akun di github.com, lalu buat repository baru bernama `wahyu` (Public).
2. Tekan **Add file > Upload files**, lalu unggah **isi** folder ini (bukan folder induknya): `index.html`, `manifest.json`, `sw.js`, folder `icons` dan `lib`. Tekan **Commit changes**.
3. Buka **Settings > Pages**. Pada Source pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu 1 sampai 2 menit. Linknya: `https://NAMAKAMU.github.io/wahyu/`

Alternatif lebih cepat: buka app.netlify.com/drop lalu seret folder ini ke halamannya.

## Pasang di HP
- **Android (Chrome):** buka link, tekan menu titik tiga, pilih **Instal aplikasi**.
- **iPhone (Safari):** buka link, tekan Bagikan, pilih **Tambah ke Layar Utama**.

## Pindahkan data dari versi lama (claude.ai)
1. Di versi lama, buka tab **Aset**, turun ke bawah, tekan **Unduh cadangan**.
2. Di aplikasi baru, buka tab **Aset**, turun ke bawah, tekan **Pulihkan** lalu pilih file tadi.

## Harga emas dan saham
- Kurs USD: open.er-api.com. Emas: harga spot dunia (api.gold-api.com) dikonversi ke rupiah per gram. Saham: Yahoo Finance (kode Indonesia otomatis ditambah `.JK`).
- Harga emas spot biasanya lebih rendah dari harga emas Antam. Isi **Penyesuaian (%)** atau harga manual di kartu **Atur harga**.
- Jika sumber otomatis gagal, isi harga manual di kartu yang sama.
- Setelah tiap pembaruan kode, naikkan nomor `V` di `sw.js` (mis. `wahyu-v2`) agar HP mengambil versi baru.
