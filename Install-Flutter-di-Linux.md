1. Silahkan download [Flutter](https://flutter.dev/).
2. Lalu download [Flutter Essentials](https://github.com/LinuxArchives).
3. Lalu ekstrak file yang didownload tadi dan simpan ke directory Home.
4. Setelah itu buat directory yang bernama Android di directory Home.
5. Setelah itu copy directory Sdk yang ada di directory Flutter_Essentials-master ke dalam directory Android(yang dibuat tadi).
6. Setelah itu tambahkan PATH  yang di download tadi ke file `.bashrc`, disini saya menggunakan nano untuk mengeditnya, ketikkan perintah `nano .bashrc` pada terminal, pastikan pwd-nya berada pada directory Home, lalu salin PATH dibawah:

> `export PATH="$PATH:'pwd'/flutter/bin"`

> `ANDORID_HOME="$PATH:'pwd'/Android/Sdk"`

> `export PATH="$PATH:'pwd'/Android/Sdk/platform-tools"`

7. Setelah itu ketikkan `source .bashrc` pada terminal.
8. Ketikkan `flutter doctor` untuk melihat hasil instalasi flutter berhasil atau tidak.
9. Jika masih terdapat error, silahkan tonton videonya [disini](https://www.youtube.com/watch?v=HQrcRodeZSY)
9. Download [vysor](https://github.com/koush/vysor.io/releases)
10. Baca juga tentang cara [install adb](https://www.xda-developers.com/install-adb-windows-macos-linux/#:~:text=Phone%20Setup.%201%20Launch%20the%20Settings%20application%20on,rest%20of%20the%20instructions%20for%20your%20...%20)
