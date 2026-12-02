---
name: manajio
description: Use when the user asks about their work in Manajio - meetings (rapat, keputusan, tindak lanjut), tasks (task, tugas, PIC, deadline, workspace), goals/KPI (goal, GRD, target, realisasi), company documents/SOP, projects, or what they did recently. Also when they want to create or change a task or KPI in Manajio.
---

# Manajio

Data Manajio milik user (Meet, Task, Goal) tersedia lewat tools server MCP `manajio`.

- **Ambil data lewat tools, jangan mengarang.** Pilih tool yang paling sempit:
  - rapat: `ask_meetings`
  - task: `list_workspaces`, lalu `get_workspace_tasks`
  - goal/KPI: `list_goals`, lalu `get_goal`
  - dokumen perusahaan: `search_knowledge`
  - project: `list_projects`, lalu `get_project_memory`
  - rekap: `my_activity`
- **Pertanyaan yang lintas modul** atau yang kurang jelas boleh lewat `chat`: agen Manajio memilih datanya sendiri.
- **"Task saya"** = task yang PIC-nya user ini.
- **Mengubah data:** pakai `propose_create_task`, `propose_update_task`, atau `propose_update_kpi`. Ini **hanya usulan**: tidak ada yang berubah sampai user mengonfirmasinya di aplikasi Manajio. Katakan itu ke user, dan jangan bilang datanya sudah berubah.
- **Ruang lingkup data:** semua data terbatas pada user dan company yang terikat ke login Manajio-nya. Kalau tool menolak atau datanya kosong, sampaikan apa adanya.
- **Sumber:** sebutkan sumbernya, yaitu judul rapat beserta waktunya, atau nama file dokumen.
- **Bahasa:** jawab dalam bahasa user, ringkas.
