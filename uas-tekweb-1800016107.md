berikut ini adalah hasil uas tekweb

1.buat program dahulu pada angular cmd
  ng new project-uas
  dan hasilnya kurang lebih seperti ini 
 ![1](https://user-images.githubusercontent.com/62322621/88668422-cc8fa480-d10c-11ea-9061-2dd2475ab14d.png)

2. install material design pada projek angular kita dengan perintah

   ng add @angular/material
   ![2](https://user-images.githubusercontent.com/62322621/88668459-dd401a80-d10c-11ea-848c-47b1451982c8.png)
3. buat component baru hapus, home, login, tambah dengan perintah

   ng g c login // untuk halaman login
   ng g c home // untuk halaman home 
   ng  g c tambah // untuk dialog tambah data
   ng g c hapus // untuk dialog hapus
   
  dan hasil foldernya akan seperti ini:
  ![3](https://user-images.githubusercontent.com/62322621/88668481-e3ce9200-d10c-11ea-995e-aa1e67b9ad28.png)

4. buat file material.ts pada folder app lalu masukan code berikut
   ![4](https://user-images.githubusercontent.com/62322621/88668889-67887e80-d10d-11ea-875f-9faf5f34b9ce.png)
   ![5](https://user-images.githubusercontent.com/62322621/88668914-6eaf8c80-d10d-11ea-9836-d97fff5496b2.png)

5. setelah itu pada app.module.ts masukan code seperti berikut
  ![6](https://user-images.githubusercontent.com/62322621/88668923-72dbaa00-d10d-11ea-925b-8d8abfdaff18.png)

6. atur routingnya seperti berikut
  ![7](https://user-images.githubusercontent.com/62322621/88668942-796a2180-d10d-11ea-9f36-3f0fdffea1c9.png)

7. pada app.component.html ubah jadi seperti ini
 ![8](https://user-images.githubusercontent.com/62322621/88669502-2b095280-d10e-11ea-8db5-15d36a02a2d5.png)

8. codingan untuk login.component.html
 ![9](https://user-images.githubusercontent.com/62322621/88669514-2f357000-d10e-11ea-9e99-02046dba6034.png)

9. tambahkan fungsi masuk pada login.component.ts seperti gambar berikut
  ![10](https://user-images.githubusercontent.com/62322621/88669524-33618d80-d10e-11ea-98cb-75f542768df9.png)

10. codingan untuk login.component.css
 ![11](https://user-images.githubusercontent.com/62322621/88669804-8f2c1680-d10e-11ea-99a9-3359837c449c.png)

11. tampilan halaman login
 ![12](https://user-images.githubusercontent.com/62322621/88669810-90f5da00-d10e-11ea-9ca2-2d74ae652d4d.png)

12. codingan untuk home.component.html 
   ![13](https://user-images.githubusercontent.com/62322621/88669914-acf97b80-d10e-11ea-9e5b-0b3c19e4f352.png)

13. codingan untuk home.component.css
   ![14](https://user-images.githubusercontent.com/62322621/88669874-a3701380-d10e-11ea-86d4-4f28d09d0c6a.png)

14. codingn untuk home.component.ts 
  ![15](https://user-images.githubusercontent.com/62322621/88671160-29d92500-d110-11ea-9c1c-b9046af8c4d9.png)
  ![16](https://user-images.githubusercontent.com/62322621/88671179-2f366f80-d110-11ea-8dec-efa23b5e1840.png)

15. dan beginilah tampilan home
   ![17 tampilan](https://user-images.githubusercontent.com/62322621/88671202-36f61400-d110-11ea-957a-7713aafc4158.png)
16. berikutnya kita ubah codingan tambah.component.html menjadi seperti berikut
   ![18](https://user-images.githubusercontent.com/62322621/88671214-3b223180-d110-11ea-8c3a-dc0292fd3d24.png)
17. tambah.component.css 
   ![19](https://user-images.githubusercontent.com/62322621/88671232-42493f80-d110-11ea-8f1c-fcca749a64ec.png)
18. tambah.component.ts 
   ![20](https://user-images.githubusercontent.com/62322621/88671244-45dcc680-d110-11ea-96f9-cf975736371a.png)
19. tampilan dialog tambah
  ![21 tampilan](https://user-images.githubusercontent.com/62322621/88671303-5725d300-d110-11ea-84ad-f43abd46dfca.png)
20. berikutnya kita ubah hapus.component.html menjadi seperti ini
  ![22](https://user-images.githubusercontent.com/62322621/88671960-1b3f3d80-d111-11ea-89e5-1700e41975d9.png)
21. hapus.component.css 
![23](https://user-images.githubusercontent.com/62322621/88671973-2003f180-d111-11ea-9b39-65c43fb066fd.png)
22. hapus.component.ts
![24](https://user-images.githubusercontent.com/62322621/88672020-2befb380-d111-11ea-904c-049cfccfbd32.png)
23. tampilan dialog hapus komik
 ![25](https://user-images.githubusercontent.com/62322621/88672051-33af5800-d111-11ea-93ad-1475f95ddd39.png)
24. setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database project_uas dengan nama tabel komik dan sesuaikan kolomnya seperti dibawah ini
  ![26 php](https://user-images.githubusercontent.com/62322621/88672070-3ad66600-d111-11ea-8fea-6782a432d1d4.png)
25. selanjutnya config/database.php configurasikan menjadi seperti ini agar dapat membaca database project_uas
 ![27](https://user-images.githubusercontent.com/62322621/88672095-42960a80-d111-11ea-92fc-041f4e50a409.png)
26. kita buat controller baru bernama komik.php dan masukan codingan fungsi CRUD seperti berikut
 ![28](https://user-images.githubusercontent.com/62322621/88672106-47f35500-d111-11ea-86e1-fc432e9a9ffe.png)
 27. jika sudah pada config/config.php ubah link base_url menjadi seperti ini
 ![29](https://user-images.githubusercontent.com/62322621/88672123-4d509f80-d111-11ea-917c-d5b8b9e2d6b1.png)

28. setelah itu kita integrasikan project angular yang sudah kita buat dengan rest-api yang sudah kita konfigurasi. pada project daftar komik kita buat services api dengan perintah

 ng g service api

jika sudah tambah fungsi" berikut:
 ![30](https://user-images.githubusercontent.com/62322621/88672144-55104400-d111-11ea-85fb-28adc292e750.png)
29. sebelumnya pastikan dulu mysql dan apache pada xampp sudah nyala lalu coba kita jalankan project_uas kita dengan perintah

  ng serve
 ![31](https://user-images.githubusercontent.com/62322621/88672167-5b062500-d111-11ea-9f3e-1ee206564bdb.png)
30. dan inilah testing web aplikasi kita 
 ![32](https://user-images.githubusercontent.com/62322621/88672223-69ecd780-d111-11ea-8f76-088efa916acd.png)

Fungsi CRUD

-Create
![33](https://user-images.githubusercontent.com/62322621/88672253-72451280-d111-11ea-897c-0506977a47fd.png)
-Read
![34](https://user-images.githubusercontent.com/62322621/88672271-783af380-d111-11ea-9a2e-d05cd2e2fb0d.png)
Update
![35](https://user-images.githubusercontent.com/62322621/88672285-7c671100-d111-11ea-9bd3-52bba85a97cf.png)
Delete
![36](https://user-images.githubusercontent.com/62322621/88672301-80932e80-d111-11ea-9c10-9a4887b4b6ba.png)