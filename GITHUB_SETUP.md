# Panduan Setup GitHub & Hosting

## Langkah 1: Buat Repository di GitHub

1. Buka [GitHub.com](https://github.com) dan login
2. Klik tombol **"+"** di pojok kanan atas, pilih **"New repository"**
3. Isi nama repository (contoh: `WebPipoPipo` atau `pipopipo-website`)
4. Pilih **Public** (untuk GitHub Pages gratis)
5. **JANGAN** centang "Initialize with README" (karena kita sudah punya)
6. Klik **"Create repository"**

## Langkah 2: Hubungkan Repository Lokal ke GitHub

Setelah repository dibuat, GitHub akan menampilkan URL repository. Copy URL tersebut, lalu jalankan perintah berikut di terminal (ganti `YOUR_USERNAME` dan `YOUR_REPO_NAME`):

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

**Contoh:**
```bash
git remote add origin https://github.com/username/WebPipoPipo.git
git branch -M main
git push -u origin main
```

## Langkah 3: Setup GitHub Pages untuk Hosting

1. Di repository GitHub Anda, klik tab **"Settings"**
2. Scroll ke bagian **"Pages"** di sidebar kiri
3. Di bagian **"Source"**, pilih branch **"main"** dan folder **"/ (root)"**
4. Klik **"Save"**
5. Tunggu beberapa menit, lalu website Anda akan tersedia di:
   ```
   https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
   ```

## Alternatif: Hosting di Netlify (Lebih Mudah)

1. Buka [Netlify.com](https://netlify.com) dan buat akun (gratis)
2. Login dan klik **"Add new site"** → **"Import an existing project"**
3. Pilih **"Deploy with GitHub"**
4. Pilih repository Anda
5. Netlify akan otomatis deploy website Anda
6. Website akan tersedia di URL seperti: `your-site-name.netlify.app`

## Catatan Penting

- Pastikan file utama bernama `index.html` atau `WebPipoPipo.html` (GitHub Pages akan otomatis mendeteksi)
- Jika menggunakan GitHub Pages, pastikan repository adalah **Public**
- Untuk custom domain, bisa ditambahkan di Settings → Pages → Custom domain

## Troubleshooting

**Jika push ke GitHub gagal:**
- Pastikan sudah login ke GitHub di browser
- Atau gunakan Personal Access Token sebagai password saat push

**Jika GitHub Pages tidak muncul:**
- Pastikan branch adalah `main` atau `master`
- Tunggu 5-10 menit untuk proses deployment
- Cek tab "Actions" untuk melihat status deployment

