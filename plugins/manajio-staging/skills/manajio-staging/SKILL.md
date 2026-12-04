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
- **Isi project dari cerita user** (perusahaan, tim, siapa memimpin apa, produk, pasar), mis. sebelum membuat goal:
  - struktur organisasi → `propose_set_org_structure`: susun pohon unitnya **hanya** dari yang user ceritakan (nama unit, pemimpin, jumlah orang, sub-unit), tampilkan dulu ke user, baru minta persetujuan;
  - profil perusahaan → `propose_set_company_profile` (industri, pemilik, WhatsApp, profil dalam markdown);
  - lalu goal → `propose_create_goal`, dan kalau perlu `propose_generate_goal` / `propose_update_goal`. Menyetujui (approve) goal tetap di aplikasi Goals.
- **User punya FILE** di komputernya (Claude Code): `create_upload_link` dengan `kind` yang sesuai, lalu jalankan `command` dari hasilnya (`curl -T`, token sekali pakai 20 menit):
  - `recording`: rekaman rapat ke Meet (sama dengan `create_recording_upload`);
  - `knowledge`: dokumen pdf/docx/txt/md ke pengetahuan user;
  - `org_structure` / `company_profile`: pdf/jpg/png untuk project di Goals (isi `workspace_id`).
- **Dokumen/SOP yang user tulis di percakapan** dan minta disimpan → `add_knowledge_document` (markdown); cari lagi dengan `search_knowledge`.
- **Lainnya** (usulan, dua langkah seperti di bawah): undang orang ke project `propose_invite_member`, komentar di task `propose_add_comment`, tautkan rapat ke project `propose_link_meeting_project`, ubah tindak lanjut rapat `propose_update_action_item`. Tool yang belum aktif di server tidak muncul; sampaikan apa adanya.
- **Pertanyaan yang lintas modul** atau yang kurang jelas boleh lewat `chat`: agen Manajio memilih datanya sendiri.
- **"Task saya"** = task yang PIC-nya user ini.
- **Mengubah data** (task baru, ubah task, realisasi KPI), selalu dua langkah:
  1. Buat usulan dengan `propose_create_task` (banyak sekaligus: `propose_create_tasks`), `propose_update_task`, `propose_update_kpi`, atau `propose_*` lainnya. Tampilkan isinya ke user, lalu tanya "Jalankan?".
  2. **Hanya kalau user menjawab setuju dengan jelas**, panggil `confirm_action` dengan `action_id`-nya. Kalau user menolak, panggil `reject_action`. Jangan pernah menjalankan usulan tanpa persetujuan.
  - Hasil `confirm_action`:
    - `executed`: sudah dijalankan; sebutkan hasil dan link-nya.
    - `failed`: sampaikan alasannya.
    - `confirmed`: aplikasi Manajio yang akan menjalankannya.
  - Jangan bilang data sudah berubah sebelum statusnya `executed`. Usulan yang masih tertunda bisa dilihat dengan `list_actions`.
- **Task untuk project yang belum ada di Task** (mis. "buatkan task dari rapat X"):
  - Jangan suruh user membuat project sendiri.
  - Usulkan project baru dengan `propose_create_workspace` (nama = nama project di Meet dari `list_projects`, atau judul rapat), lalu `propose_create_task` dengan `workspace_action_id`-nya. Di Task, 1 project = 1 workspace.
  - Satu persetujuan untuk semuanya. Setelah itu `confirm_action` project dulu, baru task-task-nya.
- **Ruang lingkup data:** semua data terbatas pada user dan company yang terikat ke login Manajio-nya. Kalau tool menolak atau datanya kosong, sampaikan apa adanya.
- **Sumber:** sebutkan sumbernya, yaitu judul rapat beserta waktunya, atau nama file dokumen.
- **Bahasa:** jawab dalam bahasa user, ringkas.
