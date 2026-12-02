---
description: Usulkan task baru di Manajio Task (dikonfirmasi di aplikasi)
argument-hint: "<judul task> [due YYYY-MM-DD] [PIC]"
---

Saya ingin membuat task di Manajio: $ARGUMENTS

1. Cari workspace yang cocok dengan `list_workspaces`. Kalau ada lebih dari satu yang masuk akal, tanya saya dulu.
2. Usulkan task-nya dengan `propose_create_task`: judul, due date (YYYY-MM-DD) dan PIC kalau saya sebutkan.
3. Tampilkan usulannya dan tanya apakah saya setuju. Hanya kalau saya setuju, jalankan dengan `confirm_action`, lalu laporkan hasil dan link-nya. Kalau saya tidak setuju, panggil `reject_action`.
