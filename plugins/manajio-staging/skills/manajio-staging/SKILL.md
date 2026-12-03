---
name: manajio-staging
description: Use when the user asks about their work in Manajio - meetings (rapat, keputusan, tindak lanjut), tasks (task, tugas, PIC, deadline, workspace), goals/KPI (goal, GRD, target, realisasi), company documents/SOP, projects, or what they did recently. Also when they want to create or change a task or KPI in Manajio.
---

# Manajio

Data Manajio milik user (Meet, Task, Goal) tersedia lewat tools server MCP `manajio-staging` (lingkungan STAGING, untuk tes).

- **Ambil data lewat tools, jangan mengarang.** Pilih tool yang paling sempit:
  - rapat: `ask_meetings`
  - task: `list_workspaces`, lalu `get_workspace_tasks`
  - goal/KPI: `list_goals`, lalu `get_goal`
  - dokumen perusahaan: `search_knowledge`
  - project: `list_projects`, lalu `get_project_memory`
  - rekap: `my_activity`
- **Rekaman rapat:** audio tidak bisa dikirim lewat argumen tool. Pilih salah satu:
  - link rekaman → `import_recording`;
  - file di komputer user (Claude Code) → `create_recording_upload`, lalu jalankan `command` dari hasilnya (`curl -T` dengan token sekali pakai, lihat `/manajio:record`);
  - selain itu → `record_meeting` (link halaman rekam Meet).

  Rekaman masuk sebagai rapat di Meet; setelah diproses, baca dengan `ask_meetings`. Jangan mencoba mentranskrip sendiri.
- **Pertanyaan yang lintas modul** atau yang kurang jelas boleh lewat `chat`: agen Manajio memilih datanya sendiri.
- **"Task saya"** = task yang PIC-nya user ini.
- **Mengubah data** (task baru, ubah task, realisasi KPI), selalu dua langkah:
  1. Buat usulan dengan `propose_create_task`, `propose_update_task`, atau `propose_update_kpi`. Tampilkan isinya ke user, lalu tanya "Jalankan?".
  2. **Hanya kalau user menjawab setuju dengan jelas**, panggil `confirm_action` dengan `action_id`-nya. Kalau user menolak, panggil `reject_action`. Jangan pernah menjalankan usulan tanpa persetujuan.
  - Hasil `confirm_action`:
    - `executed`: sudah dijalankan; sebutkan hasil dan link-nya.
    - `failed`: sampaikan alasannya.
    - `confirmed`: aplikasi Manajio yang akan menjalankannya.
  - Jangan bilang data sudah berubah sebelum statusnya `executed`. Usulan yang masih tertunda bisa dilihat dengan `list_actions`.
- **Task untuk project yang belum punya workspace di Task** (mis. "buatkan task dari rapat X"):
  - Jangan suruh user membuat workspace sendiri.
  - Usulkan dengan `propose_create_workspace` (nama = nama project di Meet dari `list_projects`, atau judul rapat; `company_name` = `business_name` project itu, atau nama user), lalu `propose_create_task` dengan `workspace_action_id`-nya.
  - Kalau user belum punya company di Task, company itu ikut dibuat; sebutkan ini saat minta persetujuan.
  - Satu persetujuan untuk semuanya. Setelah itu `confirm_action` workspace dulu, baru task-task-nya.
- **Ruang lingkup data:** semua data terbatas pada user dan company yang terikat ke login Manajio-nya. Kalau tool menolak atau datanya kosong, sampaikan apa adanya.
- **Sumber:** sebutkan sumbernya, yaitu judul rapat beserta waktunya, atau nama file dokumen.
- **Bahasa:** jawab dalam bahasa user, ringkas.
