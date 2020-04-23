# **Buku Alamat**

Membuat project baru dengan menggunakan template angular dengan nama **buku-alamat**. Sebelum membuat project, pastikan sudah menginstall ****NodeJS**** dan **NPM** pada komputer, dan pastinya **angular** sudah ada dikomputer kita.
Berikut adalah langkah-langkah membuat project buku-alamat dengan Angular :

1. Pertama, kita masuk kedalam cmd, setelah itu kita buat project baru dengan perintah **ng new buku-alamat**. Perintah tersebut akan menghasilkan _output Would you like to add Angular routing? (y/N)_. _Ketik y_ untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.Selanjutnya akan muncul pertanyaan _Which stylesheet format would you like to use?. Pilihlah CSS_ untuk membuat pengaturan style desain menggunakan CSS.Pastikan perangkat terhubung dengan internet, karena ada beberapa komponen yang mengharuskan terhubung dengan internet.

![image](https://user-images.githubusercontent.com/62321785/80118766-0fdcf300-85b3-11ea-9a32-440788d88b3f.png)

![1 (2)](https://user-images.githubusercontent.com/62321785/80118808-1cf9e200-85b3-11ea-9619-bb24f6401418.png)

2. Selanjutnya adalah **cd buku-alamat** untuk masuk kedalam project yang sudah kita buat. Setelah masuk kedalam folder buku-alamat tulislah perintah **ng serve.**
Tanda proses ini berhasil adalah munculnya informasi **Compiled successfully**. 
Kemudian buka browser dan arahkan ke alamat **localhost:4200.** Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

![2 (2)](https://user-images.githubusercontent.com/62321785/80118838-2420f000-85b3-11ea-95b3-65d8c487a22b.png)

3. Gambar dibawah adalah menampilkan aplikasi Angular yang berhasil dibuat. 

![3](https://user-images.githubusercontent.com/62321785/80118869-2c792b00-85b3-11ea-9d14-1fc213219af8.png)

4. Struktur file pada Angular adalah sebagai berikut:
File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:
• app-routing-module.ts untuk mengatur navigasi.
• app.component.css untuk membuat style desain user interface
• component.html untuk membuat desain user interface.
• app.component.spec.ts
• app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
• app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

![4 (2)](https://user-images.githubusercontent.com/62321785/80118949-44e94580-85b3-11ea-9127-6c2d23563442.png)
 

5. Pada project buku-alamat, kita akan menggunakan Material Desain sebagai framework UI. Yang dapat diakses melalui http://material.angular.io
	
 
![5](https://user-images.githubusercontent.com/62321785/80119560-0f912780-85b4-11ea-81ae-5c0cad93609a.png)

6. Untuk mengintegrasikan MD kedalam project Angular dengan perintah **ng add @angular/material** , kemudian pilih tema yang akan digunakan dalam project.

![6 (2)](https://user-images.githubusercontent.com/62321785/80119569-11f38180-85b4-11ea-9158-7711ae651435.png)

**Menerapkan Template dalam Aplikasi**

7. Memasukkan modul komponen Material Desain kedalam modul app.module.ts
 
![7 (2)](https://user-images.githubusercontent.com/62321785/80119579-13bd4500-85b4-11ea-8736-2e902b9f51a8.png)


8. Memasukkan komponen desain pada app.component.html
Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. 
Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar yang disediakan dalam module project. 

![8 (2)](https://user-images.githubusercontent.com/62321785/80119592-19b32600-85b4-11ea-8905-678052787a00.png)


**Membuat Desain UI**

	-Membuat Toolbar

9. Langkah pertama adalah menambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Yaitu dengan menambahkan CSS pada file app.component.css
 
![9 (2)](https://user-images.githubusercontent.com/62321785/80119604-1d46ad00-85b4-11ea-9dce-ebf61545c5c3.png)

10. Selanjutnya adalah menambahkan  modul komponen Button pada app.module.ts

![10 (2)](https://user-images.githubusercontent.com/62321785/80119606-1e77da00-85b4-11ea-9c25-2d4a025a893f.png)


11. Selanjutnya menambahkan button pada app.component.html didalam Toolbar

![11 (2)](https://user-images.githubusercontent.com/62321785/80119524-03a56580-85b4-11ea-87f8-b6b5cf8e4b71.png)


         -Membuat Card Daftar Alamat

12. Selanjutnya adalah membuat Card daftar alamat yang digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
Langkah pertama adalah memasukkan komponen Card, List, dan Icon kedalam app.module.ts

 ![12 (2)](https://user-images.githubusercontent.com/62321785/80119535-07d18300-85b4-11ea-966a-38901bab83b6.png)

13. Selanjutnya adalah membuat desain card pada app.component.html. Kita perlu menambahkan gambar dengan nama **avatar.png ** dan di simpan pada folder **src/assets** agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

 ![13 (2)](https://user-images.githubusercontent.com/62321785/80119550-0bfda080-85b4-11ea-9f5b-8187a343b108.png)

14. Selanjutnya menambahkan CSS pada app.component.css. 
CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

 ![14](https://user-images.githubusercontent.com/62321785/80119556-0e5ffa80-85b4-11ea-8e3d-b004bc3b63b0.PNG)

15. Dan hasilnya seperti gambar dibawah adalah Desain User Interface (UI) 

 ![15](https://user-images.githubusercontent.com/62321785/80121168-289ad800-85b6-11ea-92f1-4ae9104df9f7.png)


**Membuat List Menu**

16. Langkah pertama adalah menambahkan kode pada bagian  app.module.ts

 ![16](https://user-images.githubusercontent.com/62321785/80121173-2a649b80-85b6-11ea-8b36-6cafa11bfa96.png)


17. Selanjutnya adalah memasukkan komponen mat icon dan mat menu seperti gambar dibawah pada app.component.html
 

![17](https://user-images.githubusercontent.com/62321785/80121183-2cc6f580-85b6-11ea-9f64-0db12bfa10ab.png)


18. Dan hasilnya seperti gambar dibawah adalah List Menu.
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.

 ![17 1](https://user-images.githubusercontent.com/62321785/80121178-2c2e5f00-85b6-11ea-922e-126b47547fae.png)

**Membuat Dialog Penambahan Alamat**

19. Langkah yang pertama adalah menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

 ![18](https://user-images.githubusercontent.com/62321785/80121190-2e90b900-85b6-11ea-8431-dcbf3671cee2.png)


20. Selanjutnya adalah membuat Component baru untuk membuat desain dialog dengan perintah  **ng generate component 
tambah-alamat** . Pastikan terminal sudah mengarah pada project Angular. 

 ![19](https://user-images.githubusercontent.com/62321785/80121200-318ba980-85b6-11ea-82c0-b266f8b7673e.png)

21. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts

 ![20](https://user-images.githubusercontent.com/62321785/80121126-1c167f80-85b6-11ea-8712-ea759c1112e8.png)

22. Selanjutnya menambahkan komponen **TambahAlamat** tersebut pada atribut **EntryComponents** yang ada pada app.module.ts.
 
![21](https://user-images.githubusercontent.com/62321785/80121139-20db3380-85b6-11ea-9530-5c71e984a538.png)

23. Membuat desain HTML untuk menambahkan alamat baru. Pada file **tambah-alamat/tambah-alamat.component.html**
 
![22](https://user-images.githubusercontent.com/62321785/80121145-22a4f700-85b6-11ea-986c-262303e6886b.png)

24. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
Perintah tersebut berfungsi memanggil halaman TambahAlamatComponent.

 ![23](https://user-images.githubusercontent.com/62321785/80121158-26d11480-85b6-11ea-9b97-81ae4c14b365.png)

25. Menambahkan perintah **(click)="tambahAlamat()"** pada file app.component.html.
Perinth tersebut berfungsi **memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan**.
 

![24](https://user-images.githubusercontent.com/62321785/80126865-bfb75e00-85bd-11ea-8719-1750c6d44a39.png)


26. Dan hasilnya seperti gambar dibawah adalah Dialog Penambahan Alamat
 
![25](https://user-images.githubusercontent.com/62321785/80126877-c47c1200-85bd-11ea-9929-0bb5f3515eac.png)


**Menambahkan Dialog Detail Alamat**

27. Langkah pertama adalah menulis perintah **ng generate component detail-alamat** pada cmd dan akan mengasilkan beberapa file.

 ![26](https://user-images.githubusercontent.com/62321785/80126886-c5ad3f00-85bd-11ea-9d00-f3fe637ee31f.png)

28. Selanjutnya menambahkan kode HTML pada detail-alamat.component.html
 
![27](https://user-images.githubusercontent.com/62321785/80126891-c7770280-85bd-11ea-8108-ff5ebac75a58.png)


29. Selanjutnya menambahkan  komponen **DetailAlamatComponent** pada **EntryComponents** dalam file app.module.ts. Kemudian tambahkan juga komponen **DetailAlamatComponent** pada app.component.
 
 ![28](https://user-images.githubusercontent.com/62321785/80126898-ca71f300-85bd-11ea-9c99-6f42901aa7ac.png)


30. Kemudian panggil fungsi **detailAlamat()** melalui tombol **DETAIL** pada list menu.

 ![29](https://user-images.githubusercontent.com/62321785/80126911-cd6ce380-85bd-11ea-92d1-fb3345bcc14a.png)

31. Dan hasilnya seperti gambar dibawah adalah Dialog Detail Alamat
     ==> Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. 

![30](https://user-images.githubusercontent.com/62321785/80126918-cfcf3d80-85bd-11ea-9775-db8d2054034d.png)


**Membuat Dialog Konfirmasi Hapus Data**

32. Langkah pertama, membuat komponen dialog-konfirmasi
 
![31](https://user-images.githubusercontent.com/62321785/80126924-d1990100-85bd-11ea-865f-89b3e9b16f73.png)

33. Selanjutnya menambahkan  komponen** DialogKonfirmasiComponent** pada **EntryComponents** dalam file app.module.ts. Kemudian tambahkan juga komponen **DialogKonfirmasiComponent** pada app.component.
 
![32](https://user-images.githubusercontent.com/62321785/80126927-d2ca2e00-85bd-11ea-95e2-6613917dc699.png)


34. Selanjutnya tambahkan kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html**
 
![33](https://user-images.githubusercontent.com/62321785/80126940-d52c8800-85bd-11ea-8a34-679bea79c16a.png)

35. menambahkan fungsi **konfirmasi()** pada **dialog-konfirmasi/dialog-konfirmasi.ts** untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
 
![34](https://user-images.githubusercontent.com/62321785/80126947-d65db500-85bd-11ea-8063-3cb8c5f174e0.png)

36. Dan hasilnya seperti gambar dibawah adalah Dialog Konfirmasi Hapus.
 
![35](https://user-images.githubusercontent.com/62321785/80126951-d8c00f00-85bd-11ea-9c39-4f64e23fe77f.png)


**Membuat Dialog Edit Data**

37. Dialog edit data pada prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.

**Membuat API menggunakan Codeigniter**

38. Pastikan perangkat  sudah memiliki  **Apache web service atau memiliki xampp.**
**API (Application Programming Interface)** ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. 

	-Instalasi Codeigniter
File dapat diunduh dari repositori **github https://github.com/faridsurya/restapi_codeigniter3**. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi **rest-api.**

![36](https://user-images.githubusercontent.com/62321785/80126956-d958a580-85bd-11ea-90e8-366da5e0eaa0.png)


39. Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts

 ![37](https://user-images.githubusercontent.com/62321785/80126960-da89d280-85bd-11ea-9cad-971d03e76a45.png)


40. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal. Perintah **ng g service api** akan menciptakan dua file yaitu **api.service.spec.ts dan api.service.ts**

![38 (2)](https://user-images.githubusercontent.com/62321785/80126964-dbbaff80-85bd-11ea-806f-4bc4d7fb99a1.png)

41. Menuliskan kode berikut ini pada file api.service.ts.

![39](https://user-images.githubusercontent.com/62321785/80126976-deb5f000-85bd-11ea-8f8a-07410a6ef5f3.png)

 
42. Selanjutnya adalah membuat fungsi pada api.service.ts.

 ![40](https://user-images.githubusercontent.com/62321785/80126985-e1184a00-85bd-11ea-8c16-ba1525f7bc30.png)

43. Setelah itu, memanggil data pada server melalui component app.component.ts
Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.


 ![tambahan](https://user-images.githubusercontent.com/62321785/80130620-1a9f8400-85c3-11ea-97ca-0bba712349df.png)

 
44. Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan terdapat tulisan **ok** pada **status**  yaitu permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.

![41](https://user-images.githubusercontent.com/62321785/80126988-e2497700-85bd-11ea-92af-b2bf82282b2d.png)
 

**Menampilkan Data Server**

	-Menyediakan Data pada API
45. Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat **localhost/phpmyadmin**. Buatlah database baru dengan nama **buku_alamat.**
Kesalahan saya saat membuat data adalah id nya belum AUTO_INCREMENT dan kode pos seharusnya tidak di spasi. 

![42](https://user-images.githubusercontent.com/62321785/80126990-e37aa400-85bd-11ea-83af-c9513d2d6d2a.png)

46. Membuat data sample dengan mengeksekusi kode sql.

 ![43](https://user-images.githubusercontent.com/62321785/80126996-e5446780-85bd-11ea-9f33-737ffd22eb58.png)

 

47. Buka file pada **application/config/database.php** kemudian isikan **buku_alamat** pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![44](https://user-images.githubusercontent.com/62321785/80127002-e6759480-85bd-11ea-9f32-edfa2155be21.png)

 
48. Berikutnya membuka file **application/controllers/Api.php** yang ada pada aplikasi **API Codeigniter.**
Kode pada gambar dibawah merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url **http://localhost/rest-api/index.php/api/data** dengan metode GET.

 ![45](https://user-images.githubusercontent.com/62321785/80126850-bc23d700-85bd-11ea-9ef9-90af22014bda.png)


**Menampilkan Data pada Aplikasi Angular**

49. Pertama, update file api.service.ts 

 ![46](https://user-images.githubusercontent.com/62321785/80130630-1f643800-85c3-11ea-9505-4854ff5148b8.png)

50. Kedua, Update file app.component.ts.

 ![47](https://user-images.githubusercontent.com/62321785/80130639-212dfb80-85c3-11ea-97db-9ff11e7e93af.png)

	
51. Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tersedia dengan memeriksa Network pada Browser.
Gambar di bawah adalah respon data yang dihasilkan oleh fungsi getData()

 ![48](https://user-images.githubusercontent.com/62321785/80130649-2428ec00-85c3-11ea-97ee-0bd01a928734.png)

	
52. Ketiga, update file app.component.html.
Kode ***ngFor="let item of dataAlamat"** yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server.

 ![49](https://user-images.githubusercontent.com/62321785/80130657-2723dc80-85c3-11ea-8f84-5fdc2f7f07f7.png)

53. Merupakan contoh tampilan data yang berhasil diambil dari server.

 ![50](https://user-images.githubusercontent.com/62321785/80130659-28550980-85c3-11ea-8612-80354c031be7.png)


**Menambahkan Data Baru**

54. Pertama, buka kembali file api.service.ts dan sesuaikan kodenya sesuai modul 
 
![api service lengkap](https://user-images.githubusercontent.com/62321785/80131499-88987b00-85c4-11ea-9e24-94e388c8951d.png)


55. Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode pada modul.

![52](https://user-images.githubusercontent.com/62321785/80131510-8cc49880-85c4-11ea-8107-dd06e461499c.png)


56. Ketiga, buka file tambah-alamat.component.html dan sesuaikan kode seperti modul.
Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. 
 
![53](https://user-images.githubusercontent.com/62321785/80131515-8f26f280-85c4-11ea-82dd-eb6cf50cfaa1.png)


57. Keempat, tambahkan modul Form pada app.module.ts
 
![54](https://user-images.githubusercontent.com/62321785/80131534-93eba680-85c4-11ea-833f-3688bde7bc2e.png)


**Membuat List Daftar Alamat Otomatis Diperbarui**

58. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan code seperti modul.

 ![55](https://user-images.githubusercontent.com/62321785/80131540-964e0080-85c4-11ea-960e-be19c6a877a5.png)


**Menampilkan Data**

Tahap ini kita akan menampilkan detail data yang tersimpan. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya.

59. Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

![56 1](https://user-images.githubusercontent.com/62321785/80133261-2c832600-85c7-11ea-94a0-c9764e5b79fb.png)


60. Kedua, buka file app.component.ts dan sesuaikan kode dengan kode modul.
Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.

![57 11](https://user-images.githubusercontent.com/62321785/80131550-99e18780-85c4-11ea-91fd-4b8c0f06a65c.png)


61. Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode seperti modul.
Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

 ![58](https://user-images.githubusercontent.com/62321785/80131555-9bab4b00-85c4-11ea-9caa-8ec456700d63.png)

62. Keempat, buka file **detail-alamat.component.html** dan sesuaikan kode sesuai modul.
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

 ![59](https://user-images.githubusercontent.com/62321785/80131565-9e0da500-85c4-11ea-9d08-79a2ac85a3d3.png)


**Memperbarui Data**

Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data.

63. Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

 
![60](https://user-images.githubusercontent.com/62321785/80131569-9f3ed200-85c4-11ea-8fd3-99baead5acd5.png)

64. Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir.
Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.

 ![61](https://user-images.githubusercontent.com/62321785/80131578-a2d25900-85c4-11ea-8b07-f689cd8c62f6.png)

65. Ketiga, sesuaikan file tambah-alamat.component.ts seperti modul.
Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null.

 ![62](https://user-images.githubusercontent.com/62321785/80131584-a5cd4980-85c4-11ea-9665-5696508c4329.png)

	
66. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti modul.
 
![63 baru](https://user-images.githubusercontent.com/62321785/80131593-a960d080-85c4-11ea-80a8-8fb0d5f11daf.png)


**Menghapus Data**

67. Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts
 
![64](https://user-images.githubusercontent.com/62321785/80131600-ab2a9400-85c4-11ea-86d2-4a31e7ead8b3.png)

	
68. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter **id** data.

![65](https://user-images.githubusercontent.com/62321785/80131603-acf45780-85c4-11ea-9ad8-a29d09cecd78.png)

69. Dan hasil project buku-alamat pada **localhost:4200**	
 

![66](https://user-images.githubusercontent.com/62321785/80131611-af56b180-85c4-11ea-8510-8d83d48f7a2e.png)

**Mendistribusikan Aplikasi ke Website**

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. 

70. Perintah **ng build --base-href ./**  akan menciptakan folder **dist** pada proyek Angular.
 
![67](https://user-images.githubusercontent.com/62321785/80131617-b087de80-85c4-11ea-9aec-971b1b20d5d7.png)

71. File-file  dibawah ini merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah **buku-alamat**.

 
![68](https://user-images.githubusercontent.com/62321785/80131622-b251a200-85c4-11ea-9029-df281cebb770.png)


72. Akses melalui browser dengan alamat **localhost/buku-alamat**. Ini adalah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
 
![69](https://user-images.githubusercontent.com/62321785/80131628-b54c9280-85c4-11ea-9612-67d58a1fdb6f.png)



