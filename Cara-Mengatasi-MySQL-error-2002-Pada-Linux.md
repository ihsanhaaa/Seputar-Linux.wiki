Pastikan sebelum anda mengikuti langkah dibawah ini anda telah menginstall mysql di laptop anda. Tutorial ini untuk mengatasi error 2002 yang biasa terjadi pada linux, berikut langkah-langkahnya:

1. Silahkan buat folder terlebih dahulu, gunakan perintah `mkdir /var/run/mysqld`
2. Silahkan buat file mysqld.sock, gunakan perintah `touch /var/run/mysqld/mysqld.sock`
3. Ubah file permission filenya, gunakan perintah `chown -R mysql /var/run/mysqld`
4. Restart kembali mysqlnya, gunakan perintah `/etc/init.d/mysql restart`