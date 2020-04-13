## Langkah-Langkah Membuat Buku Alamat
**Memulai Angular**
1. Buka Command Prompt Nodejs, kemudian buat projek baru dengan nama Buku-Alamat. Masukkan perintah **ng new buku-alamat**. akan muncul pertayaan berikut, _Would you like to add Angular routing? (y/N)_. Masukkan ** y ** untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Lalu, Pilihlah **CSS** untuk membuat pengaturan style desain menggunakan CSS saat muncul pertanyaan _Which stylesheet format would you like to use?_.
 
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

15. Tampilannya seperti ini

    ![19](https://user-images.githubusercontent.com/62318295/78998379-af8d9080-7b72-11ea-974a-e40c3fc40dcd.PNG)

**Dialog Penambahan Alamat**

16. Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Pada app.module.ts tambahkan modul MatDialog, MatFormField, dan MatInput .

    ![20](https://user-images.githubusercontent.com/62318295/78998381-b0bebd80-7b72-11ea-8099-32d26c68b049.PNG)

17. Pada Command Prompt, masukkan perintah **ng generate component tambah-alamat** untuk membuat Component baru untuk membuat desain dialog.

    ![21](https://user-images.githubusercontent.com/62318295/78998391-b3b9ae00-7b72-11ea-8237-7d58f945cfa7.PNG)

18. Pada app.module.ts secara otomatis sistem Angular menambahkan kode baru, pada saat komponen baru dibuat.

    ![22](https://user-images.githubusercontent.com/62318295/78998351-a3a1ce80-7b72-11ea-839d-ba4abbc8b7a6.PNG)

19. Tambahkan komponen baru pada atribut EntryComponents yang ada pada app.module.ts. Karena komponen baru tersebut akan ditampilkan sebagai Dialog.

    ![23](https://user-images.githubusercontent.com/62318295/78998370-aac8dc80-7b72-11ea-9088-8b81e22278a8.PNG)

20. Pada file tambah-alamat.component.html tambahkan skrip berikut untuk menambahkan alamat baru. 

    ![24](https://user-images.githubusercontent.com/62318295/78999081-1b242d80-7b74-11ea-8102-749843d61236.PNG)

    ![25](https://user-images.githubusercontent.com/62318295/78999087-1f504b00-7b74-11ea-8fb4-da528b6e15f9.PNG)

21. Tambahkan perintah pada file app.component.ts untuk menampilkan dialog.

    ![31a](https://user-images.githubusercontent.com/62318295/78999502-f67c8580-7b74-11ea-9d49-a9b7124d70b6.png)

22. Tombol Tambah Alamat digunakan untuk memanggil fungsi buatAlamat(). Tambahkan perintah **(click)="tambahAlamat()"** pada file app.component.html.

    ![26](https://user-images.githubusercontent.com/62318295/78999088-20817800-7b74-11ea-91b5-4ed655ea0a89.PNG)

23. Tampilannya seperti di bawah ini.

    ![27](https://user-images.githubusercontent.com/62318295/78999739-79054500-7b75-11ea-9a8d-bc5730b3ea22.PNG)

**Dialog Detail Alamat**

24. Masukkan perintah **ng generate component detail-alamat** di Command Prompt untuk membuat komponen baru.\

    ![28](https://user-images.githubusercontent.com/62318295/79066517-a7ecf980-7ce2-11ea-8c14-9200d7b2ce64.PNG)

25. Pada detail-alamat.component.html, tambahkan kode HTML berikut

    ![29](https://user-images.githubusercontent.com/62318295/79066519-a8859000-7ce2-11ea-9369-b595343328e5.PNG)

26. Pada file app.module.ts, tambahkan komponen DetailAlamatComponent pada EntryComponents. 

    ![30](https://user-images.githubusercontent.com/62318295/79066520-a91e2680-7ce2-11ea-8c1c-8a855eee0848.PNG)

27. Tambahkan komponen DetailAlamatComponent pada app.component.ts dan buat fungsi untuk membuka dialog.
    
    ![31](https://user-images.githubusercontent.com/62318295/79066514-a58a9f80-7ce2-11ea-962d-846709d1d714.PNG)

28. Masukkan perintah untuk memanggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

    ![32](https://user-images.githubusercontent.com/62318295/79066640-b1c32c80-7ce3-11ea-807f-a0fb88829ca2.PNG)

29. Hasil tampilannya seperti di bawah ini.

    ![33](https://user-images.githubusercontent.com/62318295/79066641-b25bc300-7ce3-11ea-842e-d4f5d5f3309c.PNG)

**Membuat Dialog Konfirmasi Hapus Data**

30. Masukkan perintah **ng g c dialog-konfirmasi** pada Command Prompt untuk membuat komponen baru.

    ![34](https://user-images.githubusercontent.com/62318295/79066643-b25bc300-7ce3-11ea-8c3a-ddb3bbbef847.PNG)

31. Pada file app.module.ts, tambahkan DialogKonfirmasiComponent pada atribut entryComponents.

    ![35](https://user-images.githubusercontent.com/62318295/79066645-b38cf000-7ce3-11ea-80ae-73c3db9bd621.PNG)

32. Import komponen DialogKonfirmasiComponent pada app.component.ts. Lalu, tambahkan fungsi untuk menampilkan dialog.

    ![36](https://user-images.githubusercontent.com/62318295/79066635-aec83c00-7ce3-11ea-876e-484c06df8c0b.PNG)

    ![37](https://user-images.githubusercontent.com/62318295/79066637-b091ff80-7ce3-11ea-87b0-b5f18776db60.PNG)

33. Pada file dialog-konfirmasi.html, tambahkan kode HTML berikut

    ![38](https://user-images.githubusercontent.com/62318295/79066638-b12a9600-7ce3-11ea-831c-13bffe448510.PNG)

34. Tampilan untuk konfirmasi hapus.

    ![39](https://user-images.githubusercontent.com/62318295/79066983-24cda280-7ce6-11ea-8c7b-f6671b745d8c.PNG)

**Instalasi Codeigniter**

35. Buka repositori github https://github.com/faridsurya/restapi_codeigniter3. Klik Clone or Downlod, pilih Download Zip untuk mengunduh file.

    ![1](https://user-images.githubusercontent.com/62318295/79066871-4d08d180-7ce5-11ea-9c4d-41ecff34dfbc.PNG)

36. Ekstraksi file aplikasi dan pindahkan pada folder htdocs dalam XAMPP. Kemudian, ubah nama folder menjadi rest-api.

    ![2](https://user-images.githubusercontent.com/62318295/79066872-4da16800-7ce5-11ea-8961-ee46d3cfb2d8.PNG)

    ![3](https://user-images.githubusercontent.com/62318295/79066873-4e39fe80-7ce5-11ea-81e3-76e0700ba6f0.PNG)

**Mengatur Koneksi HTTP Angular**

37. Masukkan modul HTTP pada app.module.ts.

    ![5](https://user-images.githubusercontent.com/62318295/79066875-5003c200-7ce5-11ea-8f3b-60178f4ba831.PNG)

38. Masukkan perintah  **ng g service api** dalam Command Prompt untuk membuat api.service.ts.

    ![6](https://user-images.githubusercontent.com/62318295/79066876-5003c200-7ce5-11ea-9430-ce882438783c.PNG)

39. Perintah ng g service api akan menciptakan dua file baru yaitu api.service.spec.ts dan api.service.ts. Pada file api.service.ts masukkan skrip kode berikut.

    ![7](https://user-images.githubusercontent.com/62318295/79066878-509c5880-7ce5-11ea-8f26-cdc9e7876e85.PNG)

40. Kemudian, buat fungsi pada api.service.ts dengan memasukkan kode berikut

    ![8](https://user-images.githubusercontent.com/62318295/79066880-5134ef00-7ce5-11ea-9c9e-0deadc302aac.PNG)

41. Pada file app.component.ts, tambahkan skrip kode berikut untuk memanggil data pada server melalui komponen app.component.ts. 

    ![9](https://user-images.githubusercontent.com/62318295/79066881-51cd8580-7ce5-11ea-92db-d90251207937.PNG)

42. Buka http://localhost/rest-api/index.php/api/status untuk mengetahui apakah permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan. Atau, buka Inspect lalu pilih network untuk memastikannya.

    ![10](https://user-images.githubusercontent.com/62318295/79066870-4bd7a480-7ce5-11ea-9445-afa7278c47c1.PNG)

**Menyediakan Data pada API**

43. Buka aplikasi Phpmyadmin melalui browser dengan alamat **localhost/phpmyadmin**

    ![1](https://user-images.githubusercontent.com/62318295/79067165-b984d000-7ce7-11ea-9e29-a6548e3f7c9f.PNG)

44. Buat database baru dengan nama buku_alamat.

    ![2](https://user-images.githubusercontent.com/62318295/79067168-ba1d6680-7ce7-11ea-873a-7595b3c51a85.PNG)

45. Buat Tabel alamat dengan isi sebagai berikut

    ![5](https://user-images.githubusercontent.com/62318295/79067156-b558b280-7ce7-11ea-9877-d014823b4e9c.PNG)

46. Centang A_I pada id untuk menjadikannya primary key. Lalu, simpan.

    ![6](https://user-images.githubusercontent.com/62318295/79067160-b7bb0c80-7ce7-11ea-9633-6c73b14c1655.PNG)

47. Buka tabel, lalu pilih pada SQL. Masukkan perintah berikut untuk menambahkan data.

    ![7](https://user-images.githubusercontent.com/62318295/79067162-b7bb0c80-7ce7-11ea-8e40-4d0819a9ca3a.PNG)

48. Lalu, klik Simpan/Go.

    ![8](https://user-images.githubusercontent.com/62318295/79067163-b853a300-7ce7-11ea-902b-a1bb42251918.PNG)

49. Klik pada Browse untuk melihat data yang sudah ditambahkan.

    ![9](https://user-images.githubusercontent.com/62318295/79067374-f0a7b100-7ce8-11ea-8ee8-071f085bea33.PNG)

50. Agar API yang dibuat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file database.php.

    ![10](https://user-images.githubusercontent.com/62318295/79067427-66138180-7ce9-11ea-9338-8532a78a3514.PNG)

51. Tambahkan buku_alamat pada atribut database sesuai dengan nama database yang sudah dibuat.

    ![11](https://user-images.githubusercontent.com/62318295/79067428-6744ae80-7ce9-11ea-92f1-d714b0791294.PNG)

52. Buka file Api.php 

    ![12](https://user-images.githubusercontent.com/62318295/79067430-67dd4500-7ce9-11ea-90ff-0216261faa93.PNG)

53. Masukkan skrip kode berikut.

    ![13](https://user-images.githubusercontent.com/62318295/79067432-6875db80-7ce9-11ea-96a5-9479beb0f3b2.PNG)

    ![14](https://user-images.githubusercontent.com/62318295/79067434-690e7200-7ce9-11ea-9ff9-20bd99437f0f.PNG)

54. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.

    ![15](https://user-images.githubusercontent.com/62318295/79067435-69a70880-7ce9-11ea-9146-4d05db3df520.PNG)

**Menampilkan Data pada Aplikasi Angular**

55. Tambahkan skrip kode pada api.service.ts hingga menjadi seperti di bawah ini.

    ![16](https://user-images.githubusercontent.com/62318295/79067436-6a3f9f00-7ce9-11ea-9de2-288aab0cc5c7.PNG)

56. Perbarui kode pada file app.component.ts hingga seperti di bawah ini.

    ![17](https://user-images.githubusercontent.com/62318295/79067586-9b6c9f00-7cea-11ea-99ab-053629cb89f7.PNG)

57. Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

    ![18](https://user-images.githubusercontent.com/62318295/79067587-9c9dcc00-7cea-11ea-8cc0-0898212d5992.PNG)

58. Perbarui kode pada file app.component.html
 
    ![19](https://user-images.githubusercontent.com/62318295/79067589-9e678f80-7cea-11ea-83a4-77fdcac853fd.PNG)

59. Hasilnya seperti berikut.

    ![20](https://user-images.githubusercontent.com/62318295/79067590-9f002600-7cea-11ea-84a7-ca0d0f87701e.PNG)
   
**Menambahkan Data Baru**
    
60. Buka file api.service.ts, tambahkan skrip kodenya seperti sebagai berikut.

    ![1](https://user-images.githubusercontent.com/62318295/79105706-62d8ce00-7d9b-11ea-915b-a0f044569c7c.PNG)

    ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

61. Buka file tambah-alamat.component.ts. sesuaikan skrip kodenya seperti di bawah ini.

    ![2](https://user-images.githubusercontent.com/62318295/79105709-63716480-7d9b-11ea-8f32-92945b3ed0a3.PNG)

    Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

62. Buka file tambah-alamat.component.html, sesuaikan kodenya seperti berikut

    ![3](https://user-images.githubusercontent.com/62318295/79105711-6409fb00-7d9b-11ea-94a4-e344b8b99b5c.PNG)

    ![4](https://user-images.githubusercontent.com/62318295/79105698-60767400-7d9b-11ea-972d-d4b67c79fd07.PNG)

63. Pada app.module.ts tambahkan modul Form 

    ![5](https://user-images.githubusercontent.com/62318295/79105700-61a7a100-7d9b-11ea-8dca-01d4dfa84741.PNG)

**Membuat List Daftar Alamat Otomatis Diperbarui**

64. Buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini

    ![6](https://user-images.githubusercontent.com/62318295/79105704-62403780-7d9b-11ea-9b2a-6e56637c30b7.PNG)

**Menampilkan Data**

65. Pada file app.component.html, sesuaiakan trigger pada tombol yang membuka dialog detail data dengan menambahkan kode berikut

    ![1](https://user-images.githubusercontent.com/62318295/79106324-7afd1d00-7d9c-11ea-93e8-95a9acf39bac.PNG)

66. Sesuaikan kode seperti di bawah ini dalam file app.component.ts

    ![2](https://user-images.githubusercontent.com/62318295/79106329-7c2e4a00-7d9c-11ea-9e27-be4e9b3e4c98.PNG)

67. Sesuaikan kode dalam file detail-alamat.component.ts seperti berikut

    ![3](https://user-images.githubusercontent.com/62318295/79106330-7cc6e080-7d9c-11ea-8932-63b8da98286d.PNG)

68. Sesuaikan kode dalam detail-alamat.component.html seperti berikut

    ![4](https://user-images.githubusercontent.com/62318295/79106332-7d5f7700-7d9c-11ea-8645-998535e4f2a2.PNG)

69. Tampilannya seperti di bawah ini.

    ![5](https://user-images.githubusercontent.com/62318295/79106334-7df80d80-7d9c-11ea-8525-3b2693f5f2dd.PNG)

**Memperbarui Data**

70. Buka file app.component.html dan pada tombol Edit Data tambahkan perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

    ![1](https://user-images.githubusercontent.com/62318295/79106756-4ccc0d00-7d9d-11ea-965c-e64d695b2eb7.PNG)

71. Sesuaikan kode pada app.component.ts

    ![2](https://user-images.githubusercontent.com/62318295/79106759-4d64a380-7d9d-11ea-9c0f-ae62c2065ea6.PNG)

72. Sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini

    ![3](https://user-images.githubusercontent.com/62318295/79106744-49d11c80-7d9d-11ea-8c63-a72518d8d2da.PNG)

73. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini

    ![4](https://user-images.githubusercontent.com/62318295/79106751-4b9ae000-7d9d-11ea-9a55-e0f9e418e112.PNG)

74. Tampilan sebelum dan sesudah memprbarui data

    Sebelum

    ![5](https://user-images.githubusercontent.com/62318295/79106752-4b9ae000-7d9d-11ea-99ef-9b22d20f0a5f.PNG)

    Sesudah

    ![5a](https://user-images.githubusercontent.com/62318295/79106754-4c337680-7d9d-11ea-9b2f-b6e6b28c7d07.PNG)
    
**Menghapus Data**

75. Pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut ini

    ![1](https://user-images.githubusercontent.com/62318295/79107251-45f1ca00-7d9e-11ea-9407-e5619694cfc5.PNG)

76. Tambahkan paramter id data pada hapus tombol

    ![2](https://user-images.githubusercontent.com/62318295/79107253-4722f700-7d9e-11ea-9488-93a428f8d592.PNG)

77. Tampilan Sebelum dan sesudah di hapus

    Sebelum

    ![3a](https://user-images.githubusercontent.com/62318295/79107254-47bb8d80-7d9e-11ea-9021-1abbbd2dbc3f.PNG)

    Sesudah

    ![3b](https://user-images.githubusercontent.com/62318295/79107256-48542400-7d9e-11ea-89c4-7bbfe80d4739.PNG)

**Mendistribusikan Aplikasi ke Website**

78. Masukkan perintah **ng build --base-href ./** pada Command Prompt untuk mendistribusikan aplikasi Angular agar dapat dijalankan pada browser.

    ![1](https://user-images.githubusercontent.com/62318295/79107607-dd571d00-7d9e-11ea-832b-fbb925261e23.PNG)

79. Perintah tersebut akan menciptakan folder dist pada proyek Angular.

    ![2](https://user-images.githubusercontent.com/62318295/79107609-df20e080-7d9e-11ea-9a09-1ef141467b28.PNG)

80. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat.

    ![3](https://user-images.githubusercontent.com/62318295/79107610-dfb97700-7d9e-11ea-8bf9-70023f2c4084.PNG)

81. Akses melalui browser dengan alamat localhost/buku-alamat

    ![4](https://user-images.githubusercontent.com/62318295/79107611-e0520d80-7d9e-11ea-8b7f-b468a079f718.PNG)
