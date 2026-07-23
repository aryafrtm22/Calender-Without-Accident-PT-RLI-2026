# Calendar of Event - Netlify

Situs kalender acara responsif berdasarkan gaya visual referensi PowerPoint: header biru tua, akhir pekan beraksen coral, tabel bernuansa biru muda, logo perusahaan, dan ornamen hijau pada footer.

## Fitur

- Kalender bulanan dengan navigasi bulan/tahun.
- Overview satu tahun dan tampilan daftar.
- Pencarian serta filter kategori.
- Detail agenda, tautan berbagi, cetak, dan unduh file `.ics`.
- Panel admin di `/admin` untuk tambah, ubah, hapus, draf, impor, dan ekspor agenda.
- Penyimpanan online memakai Netlify Functions + Netlify Blobs.
- Cadangan `data/events.json` untuk preview statis/lokal.
- Responsif untuk desktop, tablet, dan ponsel.

## Deployment yang direkomendasikan

1. Ekstrak ZIP proyek ini.
2. Unggah seluruh folder ke sebuah repository GitHub/GitLab/Bitbucket.
3. Di Netlify, pilih **Add new project > Import an existing project** dan hubungkan repository tersebut.
4. Netlify membaca `netlify.toml` secara otomatis. Build command: `npm run build`, publish directory: `.`.
5. Buka **Project configuration > Environment variables**, lalu buat:
   - Key: `ADMIN_PASSWORD`
   - Value: kata sandi kuat minimal 12 karakter
   - Scope: Functions atau semua scope
6. Lakukan redeploy setelah environment variable ditambahkan.
7. Halaman publik tersedia di alamat utama Netlify. Panel admin tersedia di `https://nama-situs.netlify.app/admin`.

> Drag-and-drop biasa dapat menampilkan versi publik statis, tetapi pengelolaan agenda online memerlukan proses build agar Functions dan dependency `@netlify/blobs` ikut dipasang.

## Penggunaan panel admin

1. Buka `/admin`.
2. Masukkan nilai `ADMIN_PASSWORD`.
3. Klik **Tambah agenda**, isi data, lalu pilih status:
   - **Terbit**: langsung terlihat oleh publik.
   - **Draf**: hanya terlihat di panel admin.
4. Gunakan **Ekspor JSON** sebagai cadangan berkala.
5. Gunakan **Impor JSON** untuk pemulihan atau migrasi data. Impor akan mengganti seluruh data yang tersimpan.

## Preview lokal

Preview tampilan publik tanpa fungsi server:

```bash
python -m http.server 8080
```

Buka `http://localhost:8080`. Halaman publik membaca `data/events.json` ketika API Netlify tidak tersedia.

Preview lengkap Functions/Blobs memerlukan Netlify CLI:

```bash
npm install
npx netlify dev
```

## Struktur data

Contoh format tersedia pada `data/events.example.json`. Data awal publik sengaja kosong karena materi referensi Januari-Juni 2026 menyatakan belum ada kejadian.

## Catatan keamanan dan operasional

- Jangan menaruh `ADMIN_PASSWORD` di kode, `netlify.toml`, atau repository.
- Gunakan HTTPS bawaan Netlify dan kata sandi unik.
- Ganti kata sandi bila akses admin berpindah tangan.
- Lakukan ekspor JSON setelah perubahan besar.
- Untuk organisasi dengan banyak administrator, kebutuhan audit trail terperinci, atau hak akses bertingkat, gunakan autentikasi pengguna dan database yang lebih lengkap.

Dokumentasi resmi:
- Netlify Blobs: https://docs.netlify.com/build/data-and-storage/netlify-blobs/
- Netlify Functions: https://docs.netlify.com/build/functions/get-started/
- Environment variables: https://docs.netlify.com/build/functions/environment-variables/
