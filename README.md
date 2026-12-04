# Plugin Manajio untuk Claude Code

Akses data Manajio **Meet, Task, dan Goal** dari Claude Code lewat Manajio AI (server MCP `one-manajio-ai`).

## Pasang

```bash
claude plugin marketplace add HUMPLUS-IT/manajio-claude-plugin
claude plugin install manajio@manajio            # prod: https://ai.manajio.com/mcp
claude plugin install manajio-staging@manajio    # staging (tes): https://ai-staging.manajio.com/mcp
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

| Plugin | Server MCP | Untuk |
|---|---|---|
| `manajio` | `https://ai.manajio.com/mcp` | Pengguna (prod) |
| `manajio-staging` | `https://ai-staging.manajio.com/mcp` | Tes |

Skill dan command kedua plugin sama. Kalau mengubah salah satu, ubah juga di folder plugin satunya. Command staging memakai prefix `/manajio-staging:` (mis. `/manajio-staging:record`).

## Command

- `/manajio:brief`, `/manajio:task`, `/manajio:record`, dan `/manajio:project-setup` (ceritakan perusahaan/tim: struktur organisasi, profil, lalu goal). Versi staging memakai prefix `/manajio-staging:`.
