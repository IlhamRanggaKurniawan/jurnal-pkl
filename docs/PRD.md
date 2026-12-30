# PRD: JurnalPKL

## Masalah

- Siswa PKL perlu mencatat tugas setiap hari, sering kali untuk dua pihak:
  tempat PKL dan sekolah.
- Catatan tersebar di chat atau buku, sehingga laporan akhir harus disusun
  ulang dari ingatan.

## Tujuan

- Mencatat satu tugas dalam waktu kurang dari 1 menit.
- Menghasilkan laporan per rentang tanggal tanpa mengetik ulang.

## Pengguna

- **Siswa PKL**: satu-satunya peran di versi pertama (MVP).

## Fitur MVP

| ID | Fitur | Kriteria penerimaan |
| --- | --- | --- |
| F1 | Daftar dan login | Siswa hanya bisa melihat dan mengubah jurnalnya sendiri |
| F2 | Catat tugas | Isi tanggal, sesi (pagi/sore), judul, dan deskripsi; semuanya wajib |
| F3 | Riwayat jurnal | Tampil per tanggal, terbaru di atas; bisa diedit dan dihapus |
| F4 | Laporan | Pilih rentang tanggal, lalu cetak atau simpan PDF lewat browser |

## Aturan

- Satu sesi pada satu tanggal hanya punya satu catatan.
- Tanggal tidak boleh melebihi hari ini.

## Di Luar Cakupan MVP

- Akun pembimbing dan persetujuan jurnal
- Absensi atau lokasi GPS
- Upload foto
- Aplikasi mobile native

## Kebutuhan Non-Fungsional

- Nyaman dipakai di layar HP (lebar mulai 360 px).
- Password disimpan dalam bentuk hash.

## Pertanyaan Terbuka

- Apakah sekolah punya format laporan baku yang harus diikuti?
- Apakah satu catatan per sesi cukup, atau perlu lebih dari satu?
