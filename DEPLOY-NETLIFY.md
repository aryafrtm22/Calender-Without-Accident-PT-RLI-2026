# Checklist Deployment Netlify

## Sebelum deploy

- [ ] Ganti atau konfirmasi logo dan nama organisasi.
- [ ] Pastikan `data/events.json` tidak berisi data contoh yang tidak ingin dipublikasikan.
- [ ] Simpan proyek pada repository Git.

## Di Netlify

- [ ] Import repository sebagai project baru.
- [ ] Pastikan build command `npm run build`.
- [ ] Pastikan publish directory `.`.
- [ ] Tambahkan environment variable `ADMIN_PASSWORD` dengan scope Functions.
- [ ] Jalankan redeploy.

## Uji penerimaan

- [ ] Halaman utama terbuka melalui URL `*.netlify.app`.
- [ ] Tampilan desktop dan ponsel tidak terpotong.
- [ ] `/admin` menolak kata sandi salah.
- [ ] Admin dapat menambah agenda berstatus draf.
- [ ] Draf tidak muncul pada halaman publik.
- [ ] Setelah status diubah menjadi terbit, agenda muncul pada halaman publik.
- [ ] Fitur pencarian, filter, detail, berbagi, cetak, dan `.ics` berfungsi.
- [ ] Ekspor JSON dapat diunduh dan dibuka.

## Penanggung jawab yang disarankan

- Admin kalender: memutakhirkan isi agenda dan memverifikasi tanggal.
- PIC program: menyampaikan perubahan agenda kepada admin.
- Admin TI: mengelola Netlify, repository, password, domain, dan backup.
- Pimpinan/unit komunikasi: menyetujui agenda yang bersifat publik.
