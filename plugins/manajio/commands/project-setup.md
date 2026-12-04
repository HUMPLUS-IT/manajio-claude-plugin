---
description: Siapkan project di Manajio dari cerita Anda - struktur organisasi, profil perusahaan, lalu goal
argument-hint: "<nama project> [cerita singkat perusahaan/tim]"
---

Saya ingin menyiapkan project di Manajio: $ARGUMENTS

1. **Project:** cari dengan `list_workspaces`. Kalau belum ada, usulkan dengan `propose_create_workspace` (pakai `workspace_action_id`-nya di langkah berikut).
2. **Tanya saya seperlunya** kalau ceritanya belum cukup: siapa memimpin, unit/tim apa saja (dan sub-unitnya), jumlah orang, industri, produk/layanan, pasar, target utama. Jangan mengarang yang tidak saya sebut.
3. **Struktur organisasi:** susun pohonnya dari cerita saya lalu `propose_set_org_structure`. Tampilkan strukturnya (indentasi) sebelum minta persetujuan. Kalau saya punya FILE struktur organisasi, pakai `create_upload_link` kind `org_structure` lalu jalankan `command`-nya.
4. **Profil perusahaan:** `propose_set_company_profile` (industri, nama pemilik, WhatsApp, profil dalam markdown). Kalau saya punya FILE profil, `create_upload_link` kind `company_profile`.
5. **Goal:** kalau saya menyebut target, `propose_create_goal` untuk project ini (judul, goal utama, masalah, rencana).
6. **Tampilkan semua usulan** dan minta **satu** persetujuan. Setelah saya setuju: jalankan project dulu, lalu struktur organisasi, profil, dan goal (`confirm_action` / `confirm_actions`).
7. **Laporkan:** apa yang sudah tersimpan beserta link-nya, dan apakah goal sudah mulai disusun AI. Menyetujui (approve) goal tetap saya lakukan di aplikasi Goals.

Kalau tool yang dibutuhkan belum tersedia di server, sebutkan bagian mana yang belum bisa dan lanjutkan yang bisa.
