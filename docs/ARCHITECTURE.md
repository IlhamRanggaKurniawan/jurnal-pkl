# Arsitektur: JurnalPKL

> Rancangan awal. Belum ada kode yang ditulis.

## Gambaran Umum

Aplikasi monolit Laravel dengan halaman yang dirender di server.

```text
Browser -> Route -> Controller -> Model (Eloquent) -> MySQL
                        |
                        +-> View (Blade) -> Browser
```

## Tech Stack

| Bagian | Pilihan | Alasan |
| --- | --- | --- |
| Backend | Laravel | Auth, validasi, dan ORM sudah tersedia |
| Tampilan | Blade + Tailwind CSS | Cukup untuk form dan daftar, tidak perlu SPA |
| Database | MySQL | Data relasional sederhana |
| Laporan | CSS print | Cetak/PDF lewat browser, tanpa library tambahan |

## Struktur Folder (rencana)

```text
app/Http/Controllers/   JournalEntryController, ReportController
app/Http/Requests/      validasi input
app/Models/             User, JournalEntry
app/Policies/           JournalEntryPolicy
database/migrations/    skema tabel
resources/views/        journal/, report/, auth/
tests/Feature/          test per fitur
docs/                   dokumentasi project
```

## Skema Data

**users**: tabel bawaan Laravel (`id`, `name`, `email`, `password`)

**journal_entries**

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | bigint | primary key |
| user_id | bigint | foreign key ke `users` |
| entry_date | date | tanggal kegiatan |
| session | string | `morning` atau `afternoon` |
| title | string | judul tugas |
| description | text | deskripsi tugas |
| created_at, updated_at | timestamp | bawaan Laravel |

- Relasi: satu `user` punya banyak `journal_entries`.
- Unique: (`user_id`, `entry_date`, `session`).

## Route Utama

| Method | URL | Fungsi |
| --- | --- | --- |
| GET | `/journal` | Riwayat jurnal |
| GET | `/journal/create` | Form tambah catatan |
| POST | `/journal` | Simpan catatan |
| GET | `/journal/{entry}/edit` | Form ubah catatan |
| PUT | `/journal/{entry}` | Simpan perubahan |
| DELETE | `/journal/{entry}` | Hapus catatan |
| GET | `/report?from=&to=` | Laporan siap cetak |

## Keamanan

- Semua route jurnal dan laporan memakai middleware `auth`.
- `JournalEntryPolicy` memastikan catatan hanya diakses pemiliknya.
