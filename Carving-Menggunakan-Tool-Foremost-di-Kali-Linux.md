pada kasus ini saya menggunakan SO kali linux dan menggunakan tools foremost untuk melakukan carving, tools foremost ini digunakan untuk mengekstrak sebuah file image/dd yang telah dibuat, download file image/dd nya **disini** jika ingin melakukan percobaan.

* hal pertama dilakukan adalah melakukan update pada sistem, dengan perintah `sudo apt update`

* setelah selesai, maka lanjut ke proses instalasi tool foremost pada kali linux, ketikkan perintah `sudo apt install foremost`

* untuk melihat options yang ada pada tool foremost, ketikkan perintah `foremost -h`

dd if =/dev/urandom of =/dev/null bs = 100M count = 5 (https://kalitut.com/dd-command/)

* selanjutnya untuk melakukan ekstraksi/carving pada sebuah file, ketikkan perintah `foremost -t all fat_fs.dd -v -o /home/ariandy/ekstrak`

![gambar 1](https://user-images.githubusercontent.com/64933556/125166407-ae0fa580-e1c5-11eb-8f7a-57b4132d2aa4.png)


* tunggu hingga proses selesai, jika sudah selesai maka akan tampil informasi terkait file yang di ekstrak dan log aktivitas, pada kasus ini terlihat sebuah file gambar yang bernama 00000074.jpg

![gambar 2](https://user-images.githubusercontent.com/64933556/125166406-acde7880-e1c5-11eb-90ae-1087ee558af9.png)


* silahkan cek pada folder `/home/ariandy/ekstrak`, nantinya akan ada sebuah folder baru yang bernama ekstrak

![gambar 3](https://user-images.githubusercontent.com/64933556/125166405-acde7880-e1c5-11eb-9f07-cc74e7622fa6.png)


* silahkan masuk ke folder jpg, file yang akan kita cari, nanti akan ketemu sebuah file gambar dengan nama 00000074.jpg

![gambar 4](https://user-images.githubusercontent.com/64933556/125166404-ac45e200-e1c5-11eb-8f70-51f850d64809.png)


* silahkan buka maka nanti akan keliahatn kode yang kita cari

![gambar 5](https://user-images.githubusercontent.com/64933556/125166403-abad4b80-e1c5-11eb-8bc2-029a69911413.png)

![gambar 6](https://user-images.githubusercontent.com/64933556/125166400-a9e38800-e1c5-11eb-9d33-c7949e7700c5.png)


***

penjelasan option:

-t digunakan untuk type/jenis file yang ingin di cari, pada kasus ini saya menggunakan all untuk semua type/jenis file

-v diguanak untuk melihat dan menampilkan log  informasi yang ada pada  file iamge/dd yang di ekstrak tadi

-o diguakan untuk mengatur tempat penyimpanan hasil ekstrak filenya, pada kasus ini saya menyimpannya di folder `/home/ariandy/ekstrak`

