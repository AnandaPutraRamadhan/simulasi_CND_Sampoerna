# Simulasi CND x Sampoerna — Aplikasi Android

Kalkulator kredit pensiun Bank Sampoerna (Fronting - CND) untuk program **Regular**, **Platinum** dan **SK Terusan**.
Rumus sama dengan Excel resmi `Simulasi_DLP_SMS.V16.xlsx`; gaji pokok diestimasi dari gaji full slip Taspen.
Data tersimpan di server Firebase dan tersinkron ke semua perangkat.

## Rumus singkat
- **Usia** = tahun penuh + 1 (sama dengan Excel). Program otomatis: Pensiun Sendiri usia 55–65 → Regular, 66–82 → Platinum.
  SK Terusan → hitungan Platinum, tenor maks 120 bln, status tunjangan hanya Lajang.
- **Estimasi gaji pokok** (dibulatkan ke bawah ke ratusan):
  Lajang = gaji full − 72.420 · Ada pasangan = (gaji full − 72.420 × 2) ÷ 1,10 · Pasangan + 1 anak = (gaji full − 72.420 × 3) ÷ 1,12.
- **Angsuran** = plafon ÷ tenor + plafon × rate flat ÷ 12. Ditolak bila angsuran > 95% gaji pokok atau take home pay minus.
- **Take home pay** = plafon − (adm + asuransi & cadangan + tata laksana) − SPSW − sisa take over − saldo minimum − 2 × angsuran.
- Tabel rate flat, premi asuransi, faktor plafon dan bunga efektif ada di `index.html` (konstanta `TBL`).
  Biaya, DBR, tunjangan beras dan pembagi bisa diubah admin di menu Parameter produk.

## Cara membuat APK
1. Buka tab **Actions** › workflow **Build APK** berjalan otomatis setiap push.
2. Setelah selesai, unduh artifact **SimulasiCNDxSampoerna-debug-apk**, ekstrak, lalu install `app-debug.apk` di HP
   (izinkan "Install dari sumber tidak dikenal").

Bisa juga lewat Android Studio: File › Open folder ini › Build › Build APK(s).

## Server (Firebase proyek `simulasi-cnd-sampoerna`)
1. **Aturan keamanan wajib dipasang**: Firebase Console › Firestore Database › tab **Rules**,
   ganti seluruh isinya dengan isi file [`firebase/firestore.rules`](firebase/firestore.rules), lalu **Publish**.
2. **Admin pertama** (pilih salah satu):
   - Isi GitHub Secrets `ADMIN_NAME`, `ADMIN_USERNAME`, `ADMIN_PASSWORD` (Settings › Secrets and variables › Actions),
     lalu jalankan workflow **Buat Admin Pertama** (tab Actions › Run workflow), atau
   - buka aplikasi: selama belum ada admin, layar login menampilkan **"Buat akun admin pertama"**.
3. Login memakai username; di Firebase Authentication akun tercatat sebagai `username@simulasi-cnd-sampoerna.firebaseapp.com`.
4. Staff ditambahkan admin dari menu Admin › Pengguna. Password staff diubah oleh admin.

Firebase SDK diunduh otomatis saat build di GitHub Actions.

## Catatan
- Staff hanya melihat simulasinya sendiri; admin melihat semua simulasi, pengguna, laporan dan log.
- Kode aplikasi web ada di `app/src/main/assets/www/index.html`.
