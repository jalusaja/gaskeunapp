# GasKeun — Landing Page

Landing page satu halaman untuk memperkenalkan 3 aplikasi GasKeun (Penumpang, Driver, Merchant). File statis, tanpa build tool — tinggal upload ke GitHub Pages.

## Isi Folder

- `index.html` — seluruh landing page (HTML + CSS + JS dalam satu file, sudah mendukung dark mode & responsif HP/desktop)
- `CNAME` — berisi `gaskeun.id`, dipakai GitHub Pages untuk custom domain
- `.nojekyll` — mencegah GitHub Pages memproses file lewat Jekyll (biar aman untuk file statis biasa)

## Langkah 1 — Upload ke GitHub

1. Buat repository baru di GitHub, misalnya `gaskeun-landing` (boleh publik/private, tapi GitHub Pages custom domain butuh publik kecuali punya GitHub Pro/Enterprise).
2. Upload ketiga file di folder ini (`index.html`, `CNAME`, `.nojekyll`) ke root repo tersebut. Bisa lewat web GitHub (drag & drop) atau lewat git:

   ```bash
   git init
   git add index.html CNAME .nojekyll
   git commit -m "Landing page GasKeun"
   git branch -M main
   git remote add origin https://github.com/USERNAME/gaskeun-landing.git
   git push -u origin main
   ```

## Langkah 2 — Aktifkan GitHub Pages

1. Buka repo di GitHub → tab **Settings** → menu **Pages** (di sidebar kiri).
2. Pada **Build and deployment → Source**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit, GitHub akan memberi URL sementara seperti `https://USERNAME.github.io/gaskeun-landing/`. Buka untuk memastikan halaman tampil dengan benar.

## Langkah 3 — Arahkan Domain gaskeun.id

Di panel DNS penyedia domain gaskeun.id (misalnya Niagahoster, Cloudflare, dsb), tambahkan record berikut:

**Untuk domain root (gaskeun.id):**

Tambahkan 4 A record yang mengarah ke IP GitHub Pages:

```
Type: A    Host: @    Value: 185.199.108.153
Type: A    Host: @    Value: 185.199.109.153
Type: A    Host: @    Value: 185.199.110.153
Type: A    Host: @    Value: 185.199.111.153
```

**Untuk subdomain www (opsional, agar www.gaskeun.id juga jalan):**

```
Type: CNAME    Host: www    Value: USERNAME.github.io
```

Setelah DNS tersimpan (propagasi bisa 10 menit – 24 jam), kembali ke **Settings → Pages** di GitHub:

1. Pastikan kolom **Custom domain** terisi `gaskeun.id` (harusnya otomatis terbaca dari file `CNAME`). Kalau belum, isi manual lalu **Save**.
2. Setelah GitHub berhasil verifikasi DNS, centang **Enforce HTTPS** supaya situs otomatis pakai `https://gaskeun.id`.

## Mengganti Link Download Aplikasi

Saat 3 aplikasi sudah tayang di Play Store, buka `index.html`, cari 3 baris berikut dan ganti `href="#"` dengan link Play Store masing-masing:

```html
<a class="store-btn" href="#" id="linkPenumpang" ...>   <!-- GasKeun Penumpang -->
<a class="store-btn" href="#" id="linkDriver" ...>      <!-- GasKeun Driver -->
<a class="store-btn" href="#" id="linkMerchant" ...>    <!-- GasKeun Merchant -->
```

Ganti juga teks "Segera hadir di Google Play" menjadi "Download di Google Play" bila perlu.

## Kustomisasi Lain

- Warna utama diatur lewat variabel CSS `--green` dan `--amber` di bagian atas `index.html` (dalam blok `:root`) — ganti nilainya kalau nanti sudah ada brand guideline resmi.
- Semua teks fitur ada langsung di dalam `index.html` per section (Penumpang, Driver, Merchant), tinggal cari teks yang ingin diubah lalu edit langsung.
- Ikon saat ini pakai emoji supaya ringan tanpa perlu file gambar tambahan — bisa diganti dengan logo/ikon asli kapan saja.
