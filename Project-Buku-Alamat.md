Membuat project baru dengan menggunakan template angular dengan nama buku-alamat. Sebelum membuat project, pastikan sudah menginstal NodeJS dan NPM pada komputer, dan pastinya angular sudah ada dikomputer kita. Berikut adalah langkah-langkah membuat project buku-alamat dengan Angular :
1.	Pertama, kita masuk kedalam cmd, setelah itu kita buat project baru dengan perintah ng new buku-alamat. Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.Pastikan perangkat terhubung dengan internet, karena ada beberapa komponen yang mengharuskan terhubung dengan internet.
 
![image](https://user-images.githubusercontent.com/62321785/80056395-4df3fb80-854e-11ea-9b89-6e39f3f89fd4.png)

![image](https://user-images.githubusercontent.com/62321785/80056407-58ae9080-854e-11ea-9e60-251a7d24bf7e.png)

2.	Selanjutnya adalah cd buku-alamat untuk masuk kedalam project yang sudah kita buat. Setelah masuk kedalam folder aplikasi Angular tulislah perintah ng serve.
Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

![image](https://user-images.githubusercontent.com/62321785/80056437-6c59f700-854e-11ea-88df-4b3b847f7ca3.png)

3.	Gambar dibawah adalah menampilkan aplikasi Angular yang berhasil Anda buat. 

 
![image](https://user-images.githubusercontent.com/62321785/80056462-7aa81300-854e-11ea-8d19-9eeddcf42197.png)


4.	Struktur file pada Angular adalah sebagai berikut:
File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:
•	app-routing-module.ts untuk mengatur navigasi.
•	app.component.css untuk membuat style desain user interface
•	app.component.html untuk membuat desain user interface.
•	app.component.spec.ts
•	app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
•	app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

![image](https://user-images.githubusercontent.com/62321785/80056469-8398e480-854e-11ea-9ba8-c9320bc7bb7c.png)

 

5.	Pada project buku-alamat, kita akan menggunakan Material Desain sebagai framework UI. Yang dapat diakses melalui http://material.angular.io
	
 
![image](https://user-images.githubusercontent.com/62321785/80056488-8eec1000-854e-11ea-928a-786e37b1ee1f.png)



6.	Untuk mengintegrasikan MD kedalam project Angular dengan perintah ng add @angular/material, kemudian pilih tema yang akan digunakan dalam project.

![image](https://user-images.githubusercontent.com/62321785/80056500-96131e00-854e-11ea-9c1c-5394a641d7ff.png)

 

Menerapkan Template dalam Aplikasi

7.	Memasukkan modul komponen Material Desain kedalam modul app.module.ts
 
![image](https://user-images.githubusercontent.com/62321785/80056512-9c08ff00-854e-11ea-9253-46b94b7da8e8.png)



