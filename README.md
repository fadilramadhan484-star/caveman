# caveman (Antigravity)

Repositori ini berisi **9 skill resmi Caveman** dan **rule always-on** untuk Antigravity, diambil dari [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman).

## Isi

### Skills (`.agents/skills/`)

- `caveman` — mode jawaban ringkas, semua fakta teknis tetap utuh
- `ultracave` — kompresi maksimal (fragmen / satu kata bila cukup)
- `megacave` — gaya ringkas berbahasa Tiongkok Klasik (`wenyan`)
- `caveman-commit` — pesan commit Conventional Commits yang singkat
- `caveman-review` — review kode ringkas (satu baris per temuan)
- `caveman-help` — kartu referensi perintah `caveman`
- `caveman-stats` — info penggunaan token/sesi (atau lokasi laporan host)
- `caveman-compress` — kompres file memori/dokumen agar hemat token
- `cavecrew` — panduan delegasi subagent ringkas

### Rule (`.agents/rules/`)

- `caveman.md` — aturan always-on dari `src/rules/caveman-activate.md`

## Cara Pakai

- Antigravity otomatis menemukan skill dan rule di dalam `.agents/`.
- Ketik `/caveman` atau `"caveman mode"` di chat untuk mengaktifkan, dan `"stop caveman"` atau `"normal mode"` untuk kembali normal.

## Lisensi & Sumber

Sumber asli: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman). Lihat [LICENSE](LICENSE), [LICENSE-MIT](LICENSE-MIT), dan [NOTICE](NOTICE).
