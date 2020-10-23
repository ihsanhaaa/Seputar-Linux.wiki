Karena Kali Linux merupakan turunan Debian, kita bisa langsung download versi .deb dari Google Chrome dan install.

    wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

Install paket deb nya dengan perintah

    sudo dpkg -i google-chrome-stable_current_amd64.deb

Terakhir, install dependensi yang mungkin belum terpasang.

    sudo apt-get install -f

Dan selesai..., silahkan di cek apliaksinya


Sumber: https://www.linuxsec.org/2020/01/install-google-chrome-di-kali-linux.html