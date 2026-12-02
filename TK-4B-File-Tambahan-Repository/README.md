# TK-4B Kelompok 5 — Perancangan Sistem Berkas dan Penyimpanan

Repository ini berisi dokumentasi praktik pembuatan, pemasangan (*mount*), dan pengujian file system EXT4 dan F2FS pada Ubuntu VM.

## Tujuan repository
- Menyimpan bukti praktik EXT4 dan F2FS.
- Mendokumentasikan perintah Linux yang digunakan.
- Mencatat ringkasan hasil pengujian dan verifikasi data.

## Lingkungan praktik
- Hostname VM: `srv-mobile-250660121033`
- Pengguna Ubuntu: `mhs`
- Sistem operasi VM: Ubuntu 26.04.1 LTS
- Kernel: `7.0.0-38-generic`
- Hypervisor: VirtualBox 7.2.6
- RAM VM saat diperiksa: sekitar 1,4 GiB
- vCPU: 2
- F2FS Tools: 1.16.0

## Isi repository
- `README.md`: penjelasan singkat repository.
- `Perintah-Praktik-dan-Log.md`: kumpulan perintah Linux dan ringkasan keluaran praktik.
- `Dokumentasi/Dokumentasi_TK-4B_Kelompok5/`: 13 screenshot bukti praktik yang disusun sesuai urutan pelaksanaan.

## Catatan implementasi
Praktik ini **tidak menggunakan atau membuat program Python, Java, maupun C**. Praktik dilakukan menggunakan utilitas bawaan/alat Linux, antara lain `mkfs.ext4`, `mkfs.f2fs`, `losetup`, `mount`, `dd`, `sha256sum`, dan `cmp`. Oleh karena itu, artefak yang disimpan dalam repository adalah dokumentasi perintah, log pengujian, serta screenshot, bukan source code aplikasi.

Disk virtual `ext4.img` dan `f2fs.img` dibuat di direktori praktikum Ubuntu VM. Kedua file image tersebut tidak dimasukkan ke repository; perintah pembuatannya dicatat di `Perintah-Praktik-dan-Log.md`.
