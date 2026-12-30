# Rencana Kerja: JurnalPKL

Kerjakan berurutan. Status harian dicatat di `PROGRESS.md`.

## Fase 0: Dokumentasi

- [x] Tentukan nama dan ide project
- [x] Buat `AGENTS.md`
- [x] Buat PRD, ARCHITECTURE, PLAN, dan PROGRESS
- [ ] Jawab pertanyaan terbuka di `PRD.md`

## Fase 1: Setup

- [ ] Buat project Laravel dan pasang Tailwind CSS
- [ ] Siapkan `.env.example` dan koneksi MySQL
- [ ] Buat daftar, login, dan logout (F1)

**Selesai jika:** pengguna bisa daftar, login, dan logout.

## Fase 2: Jurnal

- [ ] Buat migration, model, dan policy `JournalEntry`
- [ ] Buat form tambah catatan (F2)
- [ ] Buat riwayat, edit, dan hapus (F3)
- [ ] Tulis feature test untuk F2, F3, dan hak akses

**Selesai jika:** F2 dan F3 memenuhi PRD dan semua test lulus.

## Fase 3: Laporan

- [ ] Buat filter rentang tanggal (F4)
- [ ] Buat tampilan cetak
- [ ] Tulis feature test untuk F4

**Selesai jika:** laporan satu bulan bisa disimpan sebagai PDF dari browser.

## Fase 4: Rilis

- [ ] Uji tampilan di HP
- [ ] Tulis cara instalasi di `README.md`
- [ ] Deploy

## Risiko

| Risiko | Penanganan |
| --- | --- |
| Format laporan sekolah berbeda | Minta contoh format sebelum Fase 3 |
| Fitur melebar | Tolak yang tidak ada di PRD sampai MVP selesai |
