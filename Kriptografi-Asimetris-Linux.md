1. Buka terminal
2. Ketikkan perintah `gpg --full-gen-key`
3. Ketikkan perintah `gpg --list-keys`
4. Ketikkan perintah `gpg --list-secret`
5. Ketikkan perintah `gpg --list-secret-keys`
6. Ketikkan perintah `gpg --export -a (alamat email yang dimasukkan tadi)`
7. Ketikkan perintah gpg --export -a (alamat email yang dimasukkan tadi) > (nama file.asc)
8. Ketikkan perintah gpg --export-secret-keys -a (alamat email yang dimasukkan tadi)
9. Ketikkan perintah `gpg --list-keys`
10. ketikkan perintah `nano testing.txt`
11. Ketikkan perintah `gpg --encrypt -r (alamat email yang dimasukkan tadi) -a (testing.txt)`
13. Ketiikan perintah `cat testing.txt.asc`
14. Ketikkan perintah `gpg --descrypt testing.txt.asc`
15. Ketikkan perintah `gpg --output data --descrypt testing.txt.asc`
16. Ketikkan Perintah `md5sum testing.txt`