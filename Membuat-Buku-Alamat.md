## Langkah-Langkah Membuat Buku Alamat
**Memulai Angular**
1. Buka Command Prompt Nodejs, kemudian buat projek baru dengan nama Buku-Alamat. Masukkan perintah **ng new buku-alamat**. akan muncul pertayaan berikut, _Would you like to add Angular routing? (y/N)_. Masukkan** y **untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Lalu, Pilihlah **CSS** untuk membuat pengaturan style desain menggunakan CSS saat muncul pertanyaan _Which stylesheet format would you like to use?_.
 
   ![1](https://user-images.githubusercontent.com/62318295/78993339-b662d600-7b67-11ea-8b04-5e111595a94e.PNG)

   ![2](https://user-images.githubusercontent.com/62318295/78993346-b82c9980-7b67-11ea-96d7-eeb2841fdeff.PNG)

   ![3](https://user-images.githubusercontent.com/62318295/78993347-b8c53000-7b67-11ea-8823-c975407767e9.PNG)

2. Akan ada folder baru bernama buku-alamat. Arahkan terminal kedalam folder yang baru saja dibuat dengan cara masukkan perintah **cd Buku-Alamat**. Kemudian, masukkan perintah **ng serve**.

   ![4](https://user-images.githubusercontent.com/62318295/78993331-b2cf4f00-7b67-11ea-81fe-f87330431a42.png)

3. Masukkan localhost:4200 di browser. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200. Tampilan aplikasi Angular yang berhasil dibuat.

   ![5](https://user-images.githubusercontent.com/62318295/78993761-a4cdfe00-7b68-11ea-9d9e-0ec3e88a7fab.PNG)

**Memasang Template**

4. Material desain untuk template dapat diakses melalui http://material.angular.io. Lalu, Untuk integrasikannya kedalam project Angular dengan menuliskan perintah **ng add @angular/material**. Pilih warna tema sesuai keinginan.

   ![7](https://user-images.githubusercontent.com/62318295/78993765-a5ff2b00-7b68-11ea-9465-cd69f35c2423.PNG)

5. Buka file app.module.ts dan sesuaikan isinya seperti berikut untuk import modul material desain

   ![9](https://user-images.githubusercontent.com/62318295/78993769-a8fa1b80-7b68-11ea-9829-fcd6db2f60a3.PNG)

6. Hapus semua yang ada pada file app.component.html dan ganti isinya seperti di bawah ini, untuk memasukkan komponen MD ke dalamnya.

   ![10](https://user-images.githubusercontent.com/62318295/78993757-a26ba400-7b68-11ea-9602-f355d2466aaf.PNG)

**Membuat Toolbar**

7. Selanjutnya adalah menambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Tambahkan skrip CSS berikut pada file app.component.css

   ![11](https://user-images.githubusercontent.com/62318295/78993760-a4356780-7b68-11ea-9426-551e91da1cc3.PNG)

8. Buka app.module.ts, lalu tambahkan modul komponen Button dengan memamsukkan skrip berikut.

   ![12](https://user-images.githubusercontent.com/62318295/78995785-5a9b4b80-7b6d-11ea-9815-88447dc27835.PNG)

9. Buka app.component.html, lalu tambahkan button dengan memamsukkan skrip berikut.

   ![13](https://user-images.githubusercontent.com/62318295/78995789-5e2ed280-7b6d-11ea-8b6e-581722956324.PNG)

**Membuat Card Daftar Alamat**

10. Buka app.module.ts, lalu tambahkan skrip berikut untuk memasukkan komponen Card, List, dan Icon. Card daftar alamat ini digunakan untuk menampilkan data alamat.

    ![14](https://user-images.githubusercontent.com/62318295/78995793-60912c80-7b6d-11ea-8117-338dbf14b0bf.PNG)

11. Buka app.component.html untuk membuat desain card pada. avatar.png adalah nama file gambar profil. file gambar tersebut berada fi folder src/assets. 

    ![15](https://user-images.githubusercontent.com/62318295/78995800-62f38680-7b6d-11ea-9078-95e0e5bd354e.PNG)

12. Pada app.component.css tambahkan CSS. Tambahkan skrip berikut untuk menampilkan card dengan batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

    ![16](https://user-images.githubusercontent.com/62318295/78995738-42c3c780-7b6d-11ea-9420-17dfb493e9c3.PNG)

13. Selanjutnya menambahkan list menu dengan daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. List merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Pada app.module.ts, tambahkan skrip berikut.

    ![17](https://user-images.githubusercontent.com/62318295/78995761-4e16f300-7b6d-11ea-9a9d-057dba6f6a15.PNG)

14. Pada app.component.html tambahkan skrip berikut untuk menambahkan menu pada list

    ![18](https://user-images.githubusercontent.com/62318295/78996774-85869f00-7b6f-11ea-8879-fcec4cc57415.PNG)

