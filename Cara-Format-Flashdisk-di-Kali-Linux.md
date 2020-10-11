1. Format exfat > 3 GB
Awalnya format exfat ini tidak bisa di baca di linux, tapi sekarang bisa di baca dengan menginstal sebuah perintah di terminal, ketikkan peritah berikut:

`sudo apt update`

`sudo apt -y install exfat-fuse exfat-utils`

Cara Formatnya:

- `df -h` untuk liat flashdisk apakah sudah di colok atau belum
- `umount /media/ihsanharyansyah/"nama flashdiks"`
- `fdisk /dev/sdc/` lalu ketikkan `p` untuk melihat typenya
- ketikkan `d` untuk menghapus partisi nya
- Ketikkan `n` untuk new partisi/membuat partisi baru, untuk partition number sama last sector dipilih defaul saja, di tekan enter saja untuk skip
- Untuk remove the signature bisa di pilih `yes` atau `Y`
- Lalu pada command (m for help) ketikkan `t`
- Lalu untuk type partitionnya bisa bebas, disini saya pake `H` saja
- Lalu akan ada pilihan type partitionnya, ada sekitar 23 type, bisa di pilih sesuai kebutuhan, disini saya memilih no `11. Microsoft basic data`
- Lalu ketikkan `w` untuk write, maka akan langsung keluar dari perintah commandline tadi.

Selanjutnya proses format:

`mkfs.exfat -n "nama volume" /dev/sdc1`



2. Format ntfs bisa juga > 3 GB

Cara Formatnya:

`mkntfs -Q -L "nama volume" /dev/sdc1`

