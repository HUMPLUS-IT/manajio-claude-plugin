---
description: Usulkan task baru di Manajio Task (termasuk dari rapat), dikonfirmasi dulu
argument-hint: "<judul task, atau 'dari rapat <nama rapat>'> [due YYYY-MM-DD] [PIC]"
---

Saya ingin membuat task di Manajio: $ARGUMENTS

1. **Kalau saya minta task dari rapat:** ambil tindak lanjutnya dengan `ask_meetings` (PIC dan deadline). Cari project rapat itu dengan `list_projects` (field `name`), atau pakai judul rapatnya.
2. **Cari project (workspace) yang cocok** dengan `list_workspaces`:
   - Ada project dengan nama tersebut: pakai itu.
   - Hanya ada satu project yang masuk akal: pakai itu.
   - Ada beberapa dan ambigu: tanya saya dulu.
   - **Tidak ada yang cocok:** jangan suruh saya membuatnya. Usulkan **project baru** dengan `propose_create_workspace` (nama = nama project di Meet, atau judul rapat).
3. **Usulkan task-nya**: satu task → `propose_create_task`; beberapa task (mis. semua tindak lanjut rapat) → `propose_create_tasks` sekaligus. Isi judul, due date (YYYY-MM-DD), dan PIC kalau ada. Untuk project yang baru diusulkan, pakai `workspace_action_id` dari usulan itu.
4. **Tampilkan semua usulan** (project baru kalau ada, plus daftar task) dan minta **satu** persetujuan.
5. **Setelah saya setuju dengan jelas:** jalankan `confirm_action` untuk usulan project **dulu**, baru task-task-nya (boleh sekaligus dengan `confirm_actions`, urut project dulu). Kalau saya menolak, panggil `reject_action` untuk usulan-usulan itu.
6. **Laporkan hasilnya:**
   - `executed`: sebutkan link-nya.
   - `failed`: sebutkan alasannya.
   - `confirmed`: aplikasi Manajio yang akan menjalankannya.
