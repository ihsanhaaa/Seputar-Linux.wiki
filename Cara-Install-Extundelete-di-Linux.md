1. Install extundelete

`sudo apt install extundelete`

`sudo apt update`

2. Cara penggunaan

flashdisknya di unmount terlebih dahulu

`unmount /media/ihsanharyansyah/nama flashdisk`

`sudo extundelete /dev/sdb --restore-all /home/ihsanharyansyah/Desktop/Recovery`

3. Setelah berhasil file permissionnya di ubah, iskuti langkah berikut:

`chmod -Rf 777 nama folder/`

`chown -Rf ihsanharyansyah: nama folder/`

4. Membuat usb image di terminal

`dd if=/dev/sdb of=usb.img`


