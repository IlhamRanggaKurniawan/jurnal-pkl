# AGENTS.md

Petunjuk utama untuk AI agent (dan developer) yang bekerja di repo ini.
Baca file ini dulu sebelum mengubah apa pun.

## Tentang Project

**JurnalPKL** adalah aplikasi web untuk mencatat tugas harian siswa PKL
(sesi pagi dan sore), lalu merangkumnya menjadi laporan siap cetak.

Status: **tahap dokumentasi, belum ada kode aplikasi.**

## Urutan Baca Dokumen

| File | Isi | Kapan dibaca |
| --- | --- | --- |
| `docs/PROGRESS.md` | Status terakhir dan langkah berikutnya | Selalu, paling awal |
| `docs/PLAN.md` | Fase dan daftar tugas | Sebelum memilih tugas |
| `docs/PRD.md` | Kebutuhan dan batasan fitur | Sebelum membuat fitur |
| `docs/ARCHITECTURE.md` | Stack, struktur, skema data | Sebelum menulis kode |

## Tech Stack (rencana)

- Laravel + Blade
- Tailwind CSS
- MySQL
- PHPUnit untuk testing

## Aturan Kerja

1. Kerjakan satu tugas dari `docs/PLAN.md` dalam satu waktu.
2. Jangan menambah fitur yang tidak ada di `docs/PRD.md`. Usulkan dulu.
3. Jangan mengganti stack atau menambah library tanpa persetujuan.
4. Jika kebutuhan tidak jelas, tanya. Jangan menebak.
5. Jika keputusan teknis berubah, perbarui `docs/ARCHITECTURE.md`.
6. Setelah selesai, perbarui `docs/PROGRESS.md`.

## Konvensi

- Kode (variabel, class, tabel) memakai bahasa Inggris.
- Teks antarmuka dan dokumentasi memakai bahasa Indonesia.
- Validasi input lewat Form Request, bukan langsung di controller.
- Hak akses data lewat Policy.
- Format commit: `tipe: ringkasan`, dengan tipe `feat`, `fix`, `docs`,
  `refactor`, `test`, atau `chore`.

## Perintah (berlaku setelah Fase 1)

```bash
composer install && npm install   # pasang dependensi
php artisan migrate --seed        # siapkan database
composer run dev                  # jalankan aplikasi
php artisan test                  # jalankan test
```

## Larangan

- Jangan commit `.env`, password, token, atau API key.
- Jangan memakai data asli siswa atau perusahaan di seeder dan test.
- Jangan mengubah migration yang sudah di-push. Buat migration baru.

## Definisi Selesai

- Kriteria penerimaan fitur di `docs/PRD.md` terpenuhi.
- Test terkait ada dan lulus.
- `docs/PROGRESS.md` sudah diperbarui.
