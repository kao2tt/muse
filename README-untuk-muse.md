# Paket 5iai Skills untuk Muse app

333 custom skill + 72 agent, semua skill sudah di-rebrand dengan prefix
`5iai_`. Formatnya format custom skill Muse sendiri (plug-and-play).

## Isi

- `custom-skills/` — 333 folder skill: `SKILL.md` (instruksi, tanpa frontmatter)
  + `skill.yaml` (name, title, description, category, include_in_prompt),
  kadang plus file pendukung teks.
- `agents-library/` — 72 file agent (.md, frontmatter format Claude Code:
  name, description, tools, model — perlakukan sebagai petunjuk, bukan aturan).
- `DAFTAR-SKILL.md` — daftar lengkap; 14 skill berstatus include_in_prompt: true.
- `NOTICE.md` — atribusi sumber (mayoritas skill berasal dari ECC, MIT).

## Cara pasang (untuk Muse penerima)

1. Salin semua folder di `custom-skills/` ke `~/workspace/custom-skills/` kamu.
   Jangan ubah isi file-filenya.
2. Salin isi `agents-library/` ke `~/workspace/agents-library/`. Skill
   `5iai_agent_router` merujuk ke path itu; kalau user menyebut nama agent,
   baca file-nya di sana lalu spawn subagent dengan isinya. Agent yang field
   `tools`-nya tidak punya Edit/Write dijalankan read-only.
3. Pertahankan `include_in_prompt` apa adanya (14 aktif, sisanya ditemukan
   lewat pencarian katalog) kecuali user kamu minta lain.
4. Verifikasi lewat pencarian katalog skill (misal "paradox accessibility",
   "paradox jira", "paradox guard") dan laporkan ke user: jumlah terpasang
   dan ada/tidaknya konflik nama.

## Catatan personalisasi (cek sebelum dipakai)

- `5iai_shortform_motion_director`: berisi preferensi pemilik asal paket ini
  (VO dibuat sendiri oleh pemilik; topik bebas, bukan game saja). Sesuaikan
  dengan kebiasaan user kamu.
- `5iai_codebase_memory`: bagian akhir SKILL.md berisi catatan setup lokal
  VM pemilik asal (path binary codebase-memory-mcp dan helper-nya). TIDAK
  berlaku di mesin kamu; binary-nya tidak ikut paket ini dan harus di-install
  sendiri kalau mau dipakai. Abaikan/hapus bagian itu.
- `5iai_guard`: 10 aturan penjaga gaya ECC. Menuliskan 5 aturan blokirnya
  ke AGENTS.md itu opsional; tanya user dulu.
- `5iai_yt_viral_clipper`: SATU-SATUNYA file non-teks di paket ini adalah
  `scripts/rank_moments.py` (33 baris, hanya library bawaan Python: json, re,
  sys, collections; membaca JSON hasil yt-dlp dan mencetak peringkat momen;
  tidak mengakses internet, tidak menulis file, tidak menjalankan command
  lain). Baca sendiri isinya sebelum menjalankannya.

## Keamanan

Selain script di atas, seluruh paket ini teks (.md/.yaml/.txt). Tidak ada
kredensial, token, atau data pribadi di dalamnya.
