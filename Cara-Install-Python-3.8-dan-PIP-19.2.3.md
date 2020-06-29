1. Silahkan masuk ke super user terlebih dahulu, guanakan perintah `sudo su`
2. Lakukan update terlebih dahulu, `apt-get update` dan lakukan upgrade `apt-get upgrade`
3. Silahkan download source codenya [disini](www.python.org)
4. Setelah didownload ekstrak filenya
5. Lalu buka terminal pada folder yang telah di ekstrak tadi, lalu ketikkan perintah `./configure`
6. Lalu ketikkan perintah `make`
7. Selanjutnya ketikkan perintah `make install`, jika selesai maka akan muncul tulisan succesfully installed pip 19.2.3
8. Selanjutnya ketikkan perintah `apt-get install -y python3-pip`
9. Terakhirketikkan perintah `apt-get install build-essential libssl-dev libffi-dev python-dev`
10. Selesai, silahkan cek kembali versi python dilaptop anda, bisa gunakan perintah `python --version`