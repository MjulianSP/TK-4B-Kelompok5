# Perintah Praktik dan Log — TK-4B Kelompok 5

Dokumen ini mencatat perintah Linux yang benar-benar digunakan selama praktik pembuatan, mount, dan pengujian EXT4 serta F2FS di Ubuntu VM. Praktik tidak membuat program Python/Java/C.

## A.1 Pemeriksaan lingkungan dan persiapan direktori

```bash
whoami
hostname
date
uname -r
free -h
nproc
lsblk -f
df -h
which mkfs.ext4
which mkfs.f2fs
mkdir -p ~/praktikum_TK-4B_Kelompok5
cd ~/praktikum_TK-4B_Kelompok5
pwd
```

**Log penting:** pengguna `mhs`; hostname `srv-mobile-250660121033`; kernel `7.0.0-38-generic`; RAM VM sekitar 1,4 GiB; 2 vCPU. `mkfs.ext4` tersedia, sedangkan `mkfs.f2fs` belum tersedia pada pemeriksaan awal.

## A.2 Pembaruan daftar paket dan instalasi F2FS Tools

```bash
sudo apt update
sudo apt install f2fs-tools -y
which mkfs.f2fs
mkfs.f2fs -V
```

**Log penting:** `apt update` selesai tanpa error. Terminal menyebutkan 81 paket dapat diperbarui; pembaruan paket tersebut tidak dilakukan dalam praktik ini. `f2fs-tools` berhasil dipasang. Lokasi `mkfs.f2fs`: `/usr/sbin/mkfs.f2fs`; versi: `1.16.0 (2023-04-11)`.

## A.3 Pembuatan disk virtual

```bash
truncate -s 512M ext4.img
truncate -s 512M f2fs.img
ls -lh *.img
```

**Log penting:** `ext4.img` dan `f2fs.img` berhasil dibuat, masing-masing dengan ukuran virtual 512 MB.

## A.4 Pembuatan perangkat loop

```bash
sudo losetup --find --show ext4.img
sudo losetup --find --show f2fs.img
```

**Log penting:** pada pelaksanaan ini `ext4.img` terhubung ke `/dev/loop2` dan `f2fs.img` ke `/dev/loop6`. Nomor perangkat loop dapat berbeda pada VM lain; gunakan nama perangkat yang benar-benar ditampilkan oleh `losetup`.

## A.5 Pembuatan dan pemeriksaan file system

```bash
sudo mkfs.ext4 -F /dev/loop2
sudo mkfs.f2fs -f /dev/loop6
lsblk -f /dev/loop2 /dev/loop6
```

**Log penting:** pemformatan EXT4 dan F2FS berhasil. `lsblk -f` menunjukkan `/dev/loop2` bertipe `ext4` dan `/dev/loop6` bertipe `f2fs`. Partisi sistem Ubuntu `/dev/sda2` tidak diformat.

## A.6 Mount dan pemeriksaan kapasitas

```bash
mkdir -p mnt-ext4 mnt-f2fs
sudo mount -t ext4 /dev/loop2 ./mnt-ext4
sudo mount -t f2fs /dev/loop6 ./mnt-f2fs
df -hT
```

**Log penting:** EXT4 terpasang pada direktori `mnt-ext4`, sedangkan F2FS terpasang pada `mnt-f2fs`. Pemeriksaan `df -hT` menampilkan tipe file system dan kapasitas keduanya.

## A.7 Pengaturan izin serta pengujian penyimpanan dan pembacaan

```bash
sudo chown mhs:mhs mnt-ext4 mnt-f2fs
ls -ld mnt-ext4 mnt-f2fs

echo "Pengujian penyimpanan pada file system EXT4 TK-4B Kelompok 5" | tee mnt-ext4/uji_ext4.txt
echo "Pengujian penyimpanan pada file system F2FS TK-4B Kelompok 5" | tee mnt-f2fs/uji_f2fs.txt

ls -lh mnt-ext4
ls -lh mnt-f2fs
cat mnt-ext4/uji_ext4.txt
cat mnt-f2fs/uji_f2fs.txt
```

**Log penting:** setelah kepemilikan direktori mount diubah menjadi `mhs`, kedua file uji berhasil dibuat dan dibaca. Percobaan awal sempat menampilkan `Permission denied`; masalah izin diperbaiki dengan `chown` seperti di atas.

## A.8 Pengujian data setelah unmount dan mount ulang

```bash
sync
sudo umount mnt-ext4
sudo umount mnt-f2fs
sudo mount -t ext4 /dev/loop2 ./mnt-ext4
sudo mount -t f2fs /dev/loop6 ./mnt-f2fs
cat mnt-ext4/uji_ext4.txt
cat mnt-f2fs/uji_f2fs.txt
```

**Log penting:** kedua file system berhasil dilepas dan dipasang kembali. Isi kedua file uji tetap dapat dibaca setelah mount ulang.

## A.9 Pengujian kapasitas dan kecepatan penulisan

```bash
df -hT mnt-ext4 mnt-f2fs

time dd if=/dev/zero of=mnt-ext4/benchmark.bin bs=1M count=32 conv=fdatasync status=progress
time dd if=/dev/zero of=mnt-f2fs/benchmark.bin bs=1M count=32 conv=fdatasync status=progress

ls -lh mnt-ext4/benchmark.bin mnt-f2fs/benchmark.bin
```

**Log penting:** masing-masing `benchmark.bin` berukuran 32 MiB (33.554.432 byte). Waktu `real` yang tercatat sekitar 1,522 detik pada EXT4 dan 1,486 detik pada F2FS. Kecepatan yang ditampilkan sekitar 23 MB/s untuk keduanya. Ini hasil satu pengujian pada disk virtual dan lingkungan VM yang digunakan, bukan kesimpulan umum bahwa salah satu file system selalu lebih cepat.

## A.10 Pengujian integritas menggunakan SHA-256 dan CMP

```bash
sha256sum mnt-ext4/benchmark.bin mnt-f2fs/benchmark.bin
cmp mnt-ext4/benchmark.bin mnt-f2fs/benchmark.bin
echo $?
```

**Log penting:** kedua file menghasilkan nilai SHA-256 yang sama:

`83ee47245398adee79bd9c0a8bc57d821e92aba10f5f9adea85d1fae4d8c4302`

Perintah `cmp` tidak menampilkan perbedaan dan `echo $?` menghasilkan `0`, yang menunjukkan kedua file identik.

## Daftar bukti screenshot

Tiga belas screenshot praktik tersimpan di folder `Dokumentasi/Dokumentasi_TK-4B_Kelompok5/` dan diberi nomor sesuai urutan kegiatan, dari pemeriksaan lingkungan sampai verifikasi CMP.
