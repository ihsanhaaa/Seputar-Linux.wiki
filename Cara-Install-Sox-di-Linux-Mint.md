SoX adalah utilitas baris perintah lintas-platform (Windows, Linux, MacOS X, dll.) Yang dapat mengonversi berbagai format file audio komputer ke format lain. Ini juga dapat menerapkan berbagai efek pada file suara ini, dan, sebagai bonus tambahan, SoX dapat memutar dan merekam file audio pada kebanyakan platform. Ini biasanya diperlukan setiap kali ada proses konversi audio yang terjadi di sistem. 
Sumber: [https://at.projects.genivi.org/](https://at.projects.genivi.org/)

Sebelum memulai install ada baiknya mengupdate package aplikasi dulu, gunakan perintah `apt install update`, jika sudah maka lanjut ke penginstalan, ikuti langkah-langkah berikut:
1. Gunakan perintah `sudo apt-get install sox`
2. Selanjutnya gunakan perintah `sudo apt-get install sox libsox-fmt-all`
3. Dah selesai :v

Untuk menggunakan Sox ini gunakan format berikut `play file_name.extension`