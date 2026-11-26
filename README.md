# Finish Good Analysis

Aplikasi web lokal untuk membantu pencatatan Finish Good Analysis dari jadwal produksi QC Field.

## Cara menjalankan
1. Ekstrak folder `Finish_Good_Analysis`.
2. Buka `index.html` menggunakan Chrome atau Microsoft Edge.
3. Untuk OCR pertama kali, pastikan perangkat terhubung ke internet. Mesin Tesseract.js dan pustaka ekspor gambar dimuat dari CDN.
4. Unggah foto jadwal, tekan **Baca jadwal dengan OCR**, lalu periksa hasilnya.
5. Lengkapi/perbaiki baris di editor tiga shift dan tekan **Simpan ke Buku Digital**.
6. Di Buku Digital, gunakan **Cetak / PDF**, **Simpan gambar**, atau **Bagikan WhatsApp**.

## Fitur
- Upload foto jadwal produksi.
- OCR berbasis Tesseract.js (bahasa Inggris untuk membantu pembacaan kode dan angka).
- Draft pembacaan teks dan isian yang bisa dikoreksi manual.
- Tiga shift, nomor line 1–11, kode flavour, dan kode ganda dalam satu baris.
- Pengaturan judul, jumlah kolom, dan nilai awal kolom.
- Penyimpanan lokal browser.
- Cetak/PDF dan ekspor gambar PNG.
- Berbagi hasil melalui menu share perangkat/WhatsApp jika browser mendukung.

## Catatan akurasi dan batasan
OCR tidak dijamin 100% akurat. Foto jadwal produksi memiliki tabel padat, garis, angka, dan sel kosong. OCR dapat kehilangan posisi kolom atau salah membaca kode. Draft otomatis adalah bantuan awal saja. Cocokkan tanggal, nomor dokumen, line, flavour, dan shift dengan foto sumber sebelum menyimpan atau membagikan. Jika pembacaan shift tidak tepat, ubah melalui editor.

Versi ini menggunakan OCR di browser, bukan integrasi AI/server khusus untuk memahami struktur tabel. Untuk akurasi produksi yang lebih tinggi, tahap berikutnya adalah menguji beberapa puluh foto jadwal asli dan menyempurnakan pembacaan berdasarkan pola form PPIC yang konsisten.

## Penyimpanan
Data disimpan di `localStorage` browser/perangkat yang digunakan. Data tidak otomatis tersinkron ke perangkat lain. Jangan menghapus data browser sebelum melakukan ekspor/backup hasil yang diperlukan.

## Identitas visual
Logo Indofood yang disediakan pengguna disertakan sebagai aset referensi. Ikon aplikasi Finish Good dibuat khusus sebagai identitas aplikasi bantu, bukan logo resmi perusahaan.

## Privasi dan penggunaan
Aplikasi ini merupakan prototipe alat bantu pencatatan dan bukan sistem resmi perusahaan. Pastikan penggunaan, penyimpanan foto jadwal, dan distribusi hasil sesuai kebijakan internal yang berlaku.
