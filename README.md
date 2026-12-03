# Plugin Manajio untuk Claude Code

Akses data Manajio **Meet, Task, dan Goal** dari Claude Code lewat Manajio AI (server MCP `one-manajio-ai`).

## Pasang

```bash
claude plugin marketplace add HUMPLUS-IT/manajio-claude-plugin
claude plugin install manajio@manajio
```

Lalu di Claude Code jalankan `/mcp` → pilih **manajio** → **Authenticate**. Browser membuka halaman login Manajio AI. Tempelkan token personal Manajio di sana. Tokennya didapat dari aplikasi Manajio (menu "Hubungkan ke ChatGPT/Claude"), atau minta ke tim AI selama masa uji.

Repo ini private, jadi `marketplace add` butuh akses GitHub ke HUMPLUS-IT.

## Isi

| Komponen | Fungsi |
|---|---|
| Server MCP `manajio` | Tools: rapat, workspace & task, goal & KPI, project memory, dokumen perusahaan, riwayat aktivitas, memori, dan usulan buat/ubah task & KPI |
| Skill `manajio` | Mengarahkan Claude memakai tool yang tepat dan menjelaskan bahwa perubahan data hanya berupa usulan |
| `/manajio:brief [hari]` | Briefing: task jatuh tempo, keputusan rapat, progres goal |
| `/manajio:task <judul> [due] [PIC]` | Mengusulkan task baru |
| `/manajio:record <file atau link> [judul]` | Memasukkan rekaman rapat ke Meet: unggah file dari komputer (link sekali pakai), impor dari link, atau link halaman rekam |

**Keamanan:** AI tidak pernah mengubah data Manajio langsung. Semua `propose_*` menunggu konfirmasi user di aplikasi. Data terbatas pada user dan company yang terikat ke login.

## Server

Saat ini mengarah ke **staging**: `https://staging-one-ai.apps.hsf.my.id/mcp`. Begitu prod siap, `plugins/manajio/.mcp.json` diganti ke URL prod dan versi di `plugin.json` dinaikkan.
