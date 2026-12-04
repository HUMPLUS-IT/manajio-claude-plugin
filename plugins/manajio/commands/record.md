---
description: Masukkan rekaman rapat ke Manajio Meet (file di komputer, link rekaman, atau rekam di Meet)
argument-hint: "<path file audio | link rekaman> [judul]"
---

Saya ingin memasukkan rekaman rapat ke Manajio Meet: $ARGUMENTS

1. **Kalau argumennya link** (`http`/`https`): panggil `import_recording` dengan link itu (dan judul kalau saya sebutkan).
2. **Kalau argumennya path file di komputer saya**:
   - Pastikan filenya ada dan formatnya audio/video yang didukung (mp3, wav, m4a, ogg, webm, mp4, aac, opus; maks. 300 MB).
   - Panggil `create_upload_link` dengan `kind` `recording` (atau `create_recording_upload`), dengan judul kalau ada. Token yang didapat hanya bisa dipakai sekali dan berlaku 20 menit.
   - Jalankan perintah dari field `command` hasil tool itu, dengan `<path file>` dan `<nama file>` diganti yang benar, lalu baca hasil JSON-nya. Kalau upload gagal karena koneksi, jalankan lagi dengan token yang sama.
   - Jangan menampilkan, menyimpan, atau menulis token unggah di tempat lain.
3. **Kalau tidak ada argumen, atau file tidak bisa dikirim dari sini** (misalnya tidak ada akses jaringan): panggil `record_meeting` dan beri saya link halaman rekam Meet untuk merekam atau mengunggah sendiri.
4. **Kalau tool membalas bahwa impor langsung belum diaktifkan:** berikan link halaman rekam Meet dari balasan itu.

Laporkan hasilnya singkat: rapat sudah masuk dan sedang diproses (transkrip dan ringkasan). Setelah selesai, isinya bisa saya tanyakan lewat `ask_meetings`.
