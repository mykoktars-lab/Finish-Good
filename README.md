# Finish Good Analysis — PWA Edition

Aplikasi web progresif (PWA) untuk pencatatan Finish Good Analysis tiga shift.

## Deploy ke GitHub Pages
1. Buat repository GitHub (disarankan **Private** untuk melindungi aset dan contoh dokumen internal).
2. Unggah **seluruh isi folder ini** ke root repository, bukan folder pembungkus `Finish_Good_Analysis`.
3. Pastikan `index.html`, `manifest.webmanifest`, dan `service-worker.js` berada langsung di root.
4. Buka Settings → Pages.
5. Source: Deploy from a branch; Branch: `main`; Folder: `/(root)`, lalu Save.
6. Setelah URL Pages aktif, buka menggunakan Chrome Android.

## Pasang di Android
- Buka URL GitHub Pages dengan Chrome.
- Tunggu halaman selesai dimuat.
- Pilih menu Chrome (⋮) → Install app / Tambahkan ke layar utama.
- Jika tersedia tombol **Pasang aplikasi** di header, tombol itu juga dapat digunakan.

## Catatan teknis
- Ini adalah PWA yang dapat dipasang dari browser melalui HTTPS; bukan APK native.
- Service worker menyimpan shell aplikasi dan beberapa aset lokal untuk pembukaan ulang saat offline.
- OCR Tesseract.js dan ekspor gambar html2canvas dimuat dari CDN sehingga fitur tersebut memerlukan internet, terutama pada pemakaian pertama.
- Penyimpanan buku masih lokal di browser/perangkat, belum tersinkron antar pengguna.
- OCR adalah alat bantu; hasil kode flavour, nomor line, dan angka wajib diperiksa manusia sebelum dipakai.
- Contoh foto jadwal dan logo hanya disertakan sebagai aset yang diberikan untuk prototipe. Pastikan ada izin perusahaan sebelum repository atau situs dipublikasikan.
