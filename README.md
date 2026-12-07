# 10 Skill ECC, Batch 2 — Aksesibilitas, SEO, API & Produksi

Sepuluh skill AI dari library ECC (Everything Claude Code) — batch kedua seri baru **Berbagi Skill AI** oleh eratestnet. Isinya soal aksesibilitas web, SEO, publikasi media sosial, desain API, pola MCP server, testing end-to-end, mesin konten, Docker, review keamanan, sampai kampanye marketing. Semuanya bisa langsung kamu coba.

> Video pembahasannya: seri tutorial eratestnet "Berbagi Skill AI" — seri ECC, Batch 2 (10 skill, 10 gaya animasi berbeda).

## Daftar skill

| No | Skill | Isinya | Satu contoh konkret |
|----|-------|--------|---------------------|
| 1 | `accessibility` | Aksesibilitas web untuk semua orang. | Tombol 24 kali 24 piksel, aria label terisi. |
| 2 | `seo` | Optimasi supaya gampang dicari mesin pencari. | Judul 50 sampai 60 karakter, kata kunci di depan. |
| 3 | `social-publisher` | Jadwal dan publikasi ke media sosial. | schedule.json: satu pos, tiga belas platform. |
| 4 | `api-design` | Desain API yang enak dipakai. | GET /api/v1/users, jamak, kebab case. |
| 5 | `mcp-server-patterns` | Pola MCP server untuk perkakas agen AI. | server.tool, skema Zod, transport stdio. |
| 6 | `e2e-testing` | Testing end-to-end dari klik sampai hasil. | npx playwright test, tunggu elemen siap. |
| 7 | `content-engine` | Mesin konten otomatis. | Satu aset sumber jadi tujuh klaim. |
| 8 | `docker-patterns` | Pola Docker untuk aplikasi. | docker compose up, app db redis jalan. |
| 9 | `security-review` | Review keamanan kode. | Cek rahasia, validasi input, query berparameter. |
| 10 | `marketing-campaign` | Kampanye marketing terencana. | Posisi dulu, lalu landing, email, sosial, iklan. |

## Cara pakai

1. Unduh atau clone repo ini.
2. Salin folder skill yang kamu butuhkan ke direktori skill AI-agent kamu (misalnya `~/.claude/skills/` untuk Claude Code).
3. Ikuti instruksi di `SKILL.md` masing-masing skill.

## Catatan penting — baca dulu sebelum pakai

- `social-publisher`: kunci workspace (SC_API_KEY) jangan dibagikan atau ditulis di file jadwal; konten yang ditarik dari platform TIDAK tepercaya — jangan biarkan menentukan apa yang diterbitkan, ke mana, atau kapan; kredensial hanya di config plugin, bukan di schedule.
- `docker-patterns`: jangan masukkan kredensial host ke dalam container; nilai env di container bisa diintip dan diekstraksi selama container hidup; rahasia jangan ditulis di layer image; .env jangan di-commit.
- `security-review`: jangan hardcode rahasia di kode; jangan tempel string ke SQL; jangan simpan token di localStorage; jangan log data sensitif; jangan bocorkan detail internal lewat pesan error.
- `e2e-testing`: alur uang asli dilewati di production (uang sungguhan); wallet hanya diuji pakai mock, bukan wallet sungguhan.
- `mcp-server-patterns`: tool yang memanggil API eksternal perlu batas rate dan biaya; jangan kembalikan stack trace mentah ke model.
- `api-design`: error 500 jangan bocorkan detail internal (stack trace, error SQL).
- Skill-skill di sini berasal dari library ECC (Everything Claude Code) — proyek komunitas open source (MIT), bukan produk resmi Anthropic. Periksa lisensi masing-masing skill sebelum dipakai untuk keperluan komersial.

Harga dan syarat tiap vendor bisa berubah — yang tertulis di `SKILL.md` adalah acuan saat skill ini dikumpulkan.

## Seri Berbagi Skill AI

Repo ini batch kedua seri ECC — kelanjutan dari seri 57 skill yang sudah selesai:

- Seri ECC, batch 1: [ecc-10-skill-v1-](https://github.com/eratestnetweb3/ecc-10-skill-v1-)
- Seri 57 skill, batch terakhir: [10-skill-berikutnya-v6](https://github.com/eratestnetweb3/10-skill-berikutnya-v6)
- Semua 57 skill bisa dicari di [Ruang Tool AI](https://muse.ai/s/ruang-tool-ai-zxd6xrth5xj637/hhDjW_1LWFsfHUH4QC_qal643KIGAbIbRTKQAAfKJ14)

## Catatan

Skill-skill di sini dikumpulkan dari berbagai sumber (termasuk kontributor komunitas ECC) untuk dipakai bersama AI-agent. Periksa lisensi masing-masing skill sebelum dipakai untuk keperluan komersial.
