1. Buka terminal, lalu ketikkan perintah

`sudo apt install foremost`

`sudo apt update`

2. Lalu masuk ke superuser (sudo su) terlebih dahulu supaya urusannya mudah :v 

3. Lalu ketikkan `foremost -h` dan `man foremost` untuk melihat informasi seputar foremost

4. Oke selanjutnya kita eksperimen, colokkan usb yang menjadi target, untuk melihat daftar list usb bisa ketikkan perintah `df -h`, maka nanti akan muncul nama flashdisk ny, biasa di paling bawah yang bernama /dev/sdb

5. Lalu ikuti langkah berikut:

`foremost -t (format file) /dev/sdb (nama usb) -v -o /home/ihsanharyansyah/Desktop/Recovery (Tempat yang ingin kita simpan file recoverynya)`

`foremost -t all /dev/sdb -v -o /home/ihsanharyansyah/Desktop/Recovery`

Tunggu hingga proses selesai..