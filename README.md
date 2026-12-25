# Simulasi Monitoring Kebersihan Air

Website simulasi untuk menampilkan status kebersihan air melalui smartphone.

## Fitur
- Status **JERNIH** jika nilai simulasi di bawah 25 NTU.
- Status **KERUH** jika nilai simulasi 25 NTU atau lebih.
- Visual air berubah dari biru menjadi kecokelatan.
- Slider untuk mengatur nilai kekeruhan.
- Tombol simulasi cepat untuk kondisi jernih dan keruh.
- Tampilan responsif untuk smartphone dan komputer.

## Menjalankan di komputer
1. Download atau clone repository.
2. Buka file `index.html` menggunakan browser.

## Upload ke GitHub
1. Buat repository baru di GitHub.
2. Upload `index.html` dan `README.md`.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses selesai. GitHub Pages akan memberikan alamat website.

## Catatan
Ini adalah simulasi antarmuka. Nilai NTU diatur secara manual dan belum dibaca dari turbidity sensor atau mikrokontroler. Batas 25 NTU hanya ambang demonstrasi dalam simulasi, bukan penetapan standar kelayakan air minum.
