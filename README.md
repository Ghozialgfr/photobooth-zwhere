# Photobooth Mini

Aplikasi photobooth berbasis web dalam **satu file HTML** (`photobooth.html`) dengan tema **Dark Pink Neon**. Mendukung kamera langsung, countdown, layout multi-foto, filter, frame canvas, teks kustom, dan download PNG.

## Fitur

- **Kamera langsung**: Menggunakan `getUserMedia` (kamera depan, mirror preview). Penanganan error hanya muncul saat bermasalah (izin ditolak, kamera tidak ditemukan/dipakai, browser tidak mendukung).
- **Countdown & capture**: Hitung mundur 3-2-1, efek flash, badge progres foto.
- **Layout**: `1 Foto`, `Strip 3`, `Strip 4`, `Grid 2×2`.
- **Filter**: Normal, Hitam-Putih, Sepia, Vintage, Cerah, Dingin. Bisa diganti sebelum foto dan setelah hasil jadi.
- **Frame canvas**: 12 frame digambar di canvas (Klasik Putih, Hitam Elegan, Pastel Pink, Retro Film Strip, Pelangi, Floral, Bintang, Neon Glow, Vintage Sepia, Ulang Tahun, Mint Segar, Biru Langit). Thumbnail seragam dengan indikator terpilih.
- **Teks kustom**: Teks bawah frame + tanggal otomatis (format Indonesia).
- **Hasil & download**: Preview hasil, edit frame/filter/teks setelah foto, download PNG dengan nama `photobooth-YYYYMMDD-HHMMSS.png`.
- **UI responsif**: Lebar maksimal 960px, rapi di mobile/tablet/desktop, tanpa scroll horizontal. Tema gelap pink neon dengan efek glow/blob halus dan dukungan `prefers-reduced-motion`.

## Cara Menjalankan

Kamera memerlukan konteks aman (**HTTPS** atau **localhost**). Jangan buka via `file://`.

### Opsi 1 — VS Code Live Server
1. Buka folder proyek di VS Code.
2. Install ekstensi **Live Server**.
3. Klik kanan `photobooth.html` → **Open with Live Server**.

### Opsi 2 — Python HTTP Server
```bash
# Dari folder C:\photobooth
python -m http.server 8080
```
Lalu buka `http://localhost:8080/photobooth.html`.

### Opsi 3 — Node (npx)
```bash
npx serve .
```

## Cara Pakai

1. Izinkan akses kamera saat browser meminta.
2. Pilih **Layout**, **Filter**, dan **Frame**.
3. Isi **Teks di bawah frame** (opsional).
4. Klik **Mulai Foto** dan ikuti countdown. Gunakan **Batalkan** untuk menghentikan sesi.
5. Di layar hasil, klik **Ganti Frame / Filter / Teks** untuk edit tanpa foto ulang.
6. Klik **Download PNG** untuk menyimpan, atau **Ulangi** untuk mengambil foto baru.

## Kustomisasi

### Menambah Frame
Edit array `FRAMES` di dalam `<script>` pada `photobooth.html`. Contoh struktur:

```js
{
  id: 'nama-id',
  nama: 'Nama Frame',
  bg: '#warna-bg',
  paper: '#warna-paper',
  border: '#warna-border',
  accent: '#warna-accent',
  textColor: '#warna-teks',
  deco: 'nama-dekorasi', // opsional, tangani di gambarDekoFoto/gambarDekoGlobal
  padBottom: 28,
  rounded: true,         // opsional
  emoji: '✦'             // opsional
}
```

### Menambah Filter
Edit array `FILTERS`:

```js
{ id: 'nama', nama: 'Label', css: 'grayscale(100%) contrast(110%)' }
```

Nilai `css` menggunakan sintaks CSS filter canvas (`ctx.filter`).

### Mengubah Tema Warna
Ubah CSS variables di `:root`:

```css
--bg-900: #0d0610;
--bg-800: #170a1f;
--card: #1f0f2a;
--card-soft: #2a1538;
--border: rgba(255,77,157,.25);
--pink-500: #ff4d9d;
--text: #ffeaf4;
```

## Struktur Proyek

```text
C:\photobooth\
├── photobooth.html   # Aplikasi lengkap (HTML + CSS + JS)
└── README.md         # Dokumentasi
```

## Catatan Teknis

- **Tanpa library eksternal**; semua rendering frame/filter memakai Canvas API.
- **Resolusi hasil**: lebar foto per slot 1200px (hasil akhir minimal sisi terpanjang ~1200px, tergantung layout).
- **Privasi**: foto diproses lokal di browser, tidak diunggah ke server.
- **Kompatibilitas**: browser modern (Chrome/Edge/Firefox). Akses kamera membutuhkan izin pengguna dan konteks aman.
