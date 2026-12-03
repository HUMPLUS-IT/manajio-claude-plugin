---
description: Usulkan task baru di Manajio Task (termasuk dari rapat), dikonfirmasi dulu
argument-hint: "<judul task, atau 'dari rapat <nama rapat>'> [due YYYY-MM-DD] [PIC]"
---

Saya ingin membuat task di Manajio: $ARGUMENTS

1. **Kalau saya minta task dari rapat:** ambil tindak lanjutnya dengan `ask_meetings` (PIC dan deadline). Cari project rapat itu dengan `list_projects` (field `name`), atau pakai judul rapatnya.
2. **Cari workspace yang cocok** dengan `list_workspaces`:
   - Ada workspace dengan nama project tersebut: pakai itu.
   - Hanya ada satu workspace yang masuk akal: pakai itu.
   - Ada beberapa dan ambigu: tanya saya dulu.
   - **Tidak ada yang cocok:** jangan suruh saya membuatnya. Usulkan dengan `propose_create_workspace` (nama = nama project, atau judul rapat; `company_name` = company project di Meet, yaitu `business_name` dari `list_projects`, atau nama saya). Kalau saya belum punya company di Task, company itu ikut dibuat; sebutkan ini saat minta persetujuan.
3. **Usulkan task-nya** dengan `propose_create_task`: judul, due date (YYYY-MM-DD), dan PIC kalau ada. Untuk workspace yang baru diusulkan, pakai `workspace_action_id` dari usulan itu.
4. **Tampilkan semua usulan** (workspace kalau ada, plus daftar task) dan minta **satu** persetujuan.
5. **Setelah saya setuju dengan jelas:** jalankan `confirm_action` untuk usulan workspace **dulu**, baru untuk tiap task. Kalau saya menolak, panggil `reject_action` untuk usulan-usulan itu.
6. **Laporkan hasilnya:**
   - `executed`: sebutkan link-nya.
   - `failed`: sebutkan alasannya.
   - `confirmed`: aplikasi Manajio yang akan menjalankannya.
