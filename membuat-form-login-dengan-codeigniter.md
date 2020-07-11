1.Sebelumnya buat terlebih dahulu databasenya, bisa menggunakan sqlyog maupun phpmyadmin.

  Untuk membuat database jangan lupa nyalakan web server dalam hal ini kita gunakan xamppp.

  membuat database praktikum kemudian di dalamnya ada tabel user seperti berikut.
  ![](https://github.com/ahmadsufyan455/form-login-ci4/raw/master/public/asset/1.png)

2. Menghubungkan database dengan project CI 4
   Untuk menghubungkan database yang dibuat dengan project, sekarang  buka folder project di code editor dan fokus pada folder App disana akan 
   ada banyak folder yang biasa digunakan adalah Config, Controller, Models, dan Views.

   Kemudian pada folder Config cari Database.php kemudian sesuaikan isinya seperti berikut.
   ![hubung](https://user-images.githubusercontent.com/62322621/87211869-da3fde80-c345-11ea-96e9-1925fc42859b.PNG)

3.Membuat model
   membuat sebuah model untuk mengambil data yang ada di database.Buat file baru di dalam folder Models dengan nama M_user.php Kemudian kita isi dengan 
   kode berikut.
  ![membuat model](https://user-images.githubusercontent.com/62322621/87211939-3c98df00-c346-11ea-9b2d-3a16bb3c2876.PNG)

  Kode diatas berfungsi untuk mengambil data dari tabel user yang ada di database dan fungsi get_data untuk memfilter field user_email dan user_pass yang akan digunakan sebagai data untuk login.

4.  Membuat controller
    Selanjutnya masuk ke folder Controller dan buat sebuah file dengan nama Login.php kemudian isi dengan kode berikut.
   ![controller](https://user-images.githubusercontent.com/62322621/87212095-f728e180-c346-11ea-95fe-12221c008f70.PNG)
   ![controoler](https://user-images.githubusercontent.com/62322621/87212129-217a9f00-c347-11ea-8797-f3afec8486af.PNG)
  berfungsi untuk menampilkan halaman user_form untuk melakukan login. Kemudian fungsi login_action berfungsi untuk memfilter inputan user, jika benar 
  maka redirect ke halaman user, jika salah maka tetap di halaman login dan menampilkan pesan warning bahwa email/password salah.

5.Membuat view user form
  membuat sebuah view baru untuk form login. Buka folder Views dan buat file dengan nama user_form dan isi dengan kode untuk membuat form berikut.
 ![user form](https://user-images.githubusercontent.com/62322621/87212283-ef1d7180-c347-11ea-98a7-7b3169c734f4.PNG)
 ![user form 2](https://user-images.githubusercontent.com/62322621/87212290-f6447f80-c347-11ea-8d8d-8ad2acd1cb28.PNG)

6.Membuat view user
 
 buat view untuk user ketika berhasil login.
 Buat file baru di folder Views dengan nama user_view isi dengan kode berikut.
 ![view user](https://user-images.githubusercontent.com/62322621/87212190-7f0eeb80-c347-11ea-9975-25fbb385943b.PNG)
 ![view user 2](https://user-images.githubusercontent.com/62322621/87212199-88985380-c347-11ea-8bfb-11eca018459e.PNG)

7. Membuat controller user
  Untuk menampilkan user view ketika login berhasil maka kita memerlukan controller.

  Buka folder Controller kemudian buat file dengan nama User.php kemudian isi dengan kode berikut.
  ![controller user](https://user-images.githubusercontent.com/62322621/87212382-6d7a1380-c348-11ea-8132-3d14ee14f56e.PNG)

8. coba login
 
![login](https://user-images.githubusercontent.com/62322621/87212997-d747ec80-c34b-11ea-96cd-509cedc2bd9a.PNG)



9.jika login gagal akan tampil seperti ini:

 ![logi slalah](https://user-images.githubusercontent.com/62322621/87213006-ea5abc80-c34b-11ea-8769-43cf524891fe.PNG)



10.login berhasil
 
![logout](https://user-images.githubusercontent.com/62322621/87212760-77047b00-c34a-11ea-8a08-dc7693dadadc.PNG)







