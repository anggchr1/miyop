# 🎁 Hadiah Buat Sayang — Cara Pakai

Isi folder ini:

```
index.html      ← semua tampilan, animasi, dan teks (edit di sini)
photos/         ← foto-foto kalian (1.jpg – 11.jpg)
CARA_PAKAI.md   ← panduan ini
```

## 1. Ganti foto

Timpa file di folder `photos/` dengan foto kalian, nama file tetap sama (`1.jpg` sampai `11.jpg`).
Mau nambah foto? Tambah file baru di `photos/`, lalu tambahkan barisnya di bagian `foto` pada `index.html`:

```js
{ file: "photos/12.jpg", caption: "Caption lucu di sini" },
```

## 2. Ganti kata-kata

Buka `index.html` pakai Notepad / VS Code, cari tulisan **`EDIT DI SINI`** (di bagian `<script>` bawah). Edit `CONFIG`:

- `nama` → panggilan / nama dia
- `dari` → nama kamu
- `hero` → kalimat pembuka di bawah namanya
- `foto` → daftar foto + caption
- `surat` → isi pesan (tiap kutip = satu paragraf)
- `lagu` → opsional. Taruh file lagu (misal `lagu.mp3`) di folder yang sama, lalu isi `lagu: "lagu.mp3"`. Tombol ♪ bakal muncul di kanan atas.

Simpan file, lalu buka `index.html` (double-click) buat lihat hasilnya di laptop.

## 3. Upload ke GitHub Pages (gratis)

1. Buat repo baru di [github.com/new](https://github.com/new), nama misal `miyop`, pilih **Public**, jangan centang apa-apa. Klik **Create repository**.
2. Di halaman repo, klik **uploading an existing file**, lalu drag & drop **isi** folder ini (`index.html`, `photos/`, `CARA_PAKAI.md`) — bukan folder induknya. Pastikan `index.html` ada di root repo. Klik **Commit changes**.
3. Buka **Settings → Pages**. Di *Source* pilih **Deploy from a branch**, *Branch* pilih **main** dan **/ (root)**, klik **Save**.
4. Tunggu 1–2 menit, refresh halaman Pages. Link kalian jadi:

```
https://anggchr1.github.io/miyop/
```

Kirim link itu ke dia. Setiap kali kamu edit dan commit ulang, web-nya otomatis update.

## Alternatif lewat Git (kalau terbiasa CLI)

```powershell
cd D:\ME\github\miyopp
git init
git add .
git commit -m "hadiah buat sayang"
git branch -M main
git remote add origin https://github.com/anggchr1/miyop.git
git push -u origin main
```

Lalu tetap aktifkan Pages di **Settings → Pages** seperti langkah 3.

## Tips

- Repo harus **Public** biar GitHub Pages gratis.
- Foto sebaiknya ukuran wajar (di bawah ~500 KB per foto) biar cepat dibuka di HP.
- Web-nya sudah responsif, enak dibuka di HP.
- Tap di mana aja di halaman → muncul kembang api ✨
- Halaman sengaja dikunci (belum bisa di-scroll) sampai kadonya diklik. Kalau mau diubah, hapus `html.locked` di CSS dan `root.classList.add('locked')` di bagian script `index.html`.
