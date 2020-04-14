1.buat folder Buku-Alamat dengan angular menggunakan perintah ng new buku-alamat

2.setelah itu kita pasangkan template nya dengan perintah ng add @angular/material

![1](https://user-images.githubusercontent.com/62322621/79172116-04a0ff00-7e1e-11ea-8492-8a78da8052c3.png)

3.pada app.module.ts masukan codingan seperti gambar

![2](https://user-images.githubusercontent.com/62322621/79172139-14204800-7e1e-11ea-8cb2-9c1dcfb77c9a.png)

![3](https://user-images.githubusercontent.com/62322621/79172362-b6d8c680-7e1e-11ea-851c-7f0dec9bb5fd.png)

4.pada app.component.ts masukan fungsi" seperti dibawah

![4](https://user-images.githubusercontent.com/62322621/79172413-d4a62b80-7e1e-11ea-9b80-058e0eb5858e.png)

![5](https://user-images.githubusercontent.com/62322621/79172418-da9c0c80-7e1e-11ea-8f02-dcfab4ac374c.png)

5.pada app.component.html

![6](https://user-images.githubusercontent.com/62322621/79172430-e4be0b00-7e1e-11ea-8a22-3b24edbdbf6b.png)

6.pada app.component.css

![7](https://user-images.githubusercontent.com/62322621/79172585-56965480-7e1f-11ea-81b1-72bb9678b2ac.png)

7.selanjutnya buat folder tambah-alamat dengan perintah ng g c tambah-alamat dan pada tambah-alamat.component.ts masukan coding dibawah ini

![8](https://user-images.githubusercontent.com/62322621/79172599-5c8c3580-7e1f-11ea-9617-1179ff1c224d.png)

8.pada tambah-alamat.component.html masukan codingan seperti dibawah

![9](https://user-images.githubusercontent.com/62322621/79172606-60b85300-7e1f-11ea-853e-c8c45ee5d770.png)

9.lalu buat juga folder detail-alamat dengan perintah ng g c detail-alamat dan pada detail-alamat.component.ts masukan coding seperti ini

![10](https://user-images.githubusercontent.com/62322621/79172613-644bda00-7e1f-11ea-8caf-f33805dedff9.png)

10.pada detail-alamat.component.html kita isikan seperti dibawah

![11](https://user-images.githubusercontent.com/62322621/79172825-010e7780-7e20-11ea-8681-a377f0968ef1.png)

11.buat juga dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi dan pada dialog-konfirmasi.component.ts kita isikan seperti ini

![12](https://user-images.githubusercontent.com/62322621/79172836-07045880-7e20-11ea-8ba2-7392d31bf5ee.png)
 
12.dialog-konfirmasi.html

![13](https://user-images.githubusercontent.com/62322621/79172841-0a97df80-7e20-11ea-9917-a797620fa533.png)

13.lalu download folder https://github.com/faridsurya/restapi_codeigniter3 setelah itu extract pada xampp/htdocs dan ubah nama folder extract menjadi rest-api

![14](https://user-images.githubusercontent.com/62322621/79172847-0d92d000-7e20-11ea-8182-684e11ec2690.png)

14.selanjutnya buat api.service.ts dengan perinta ng g service api lalu codingan dibawah diisikan pada api.service.ts

![15](https://user-images.githubusercontent.com/62322621/79172863-213e3680-7e20-11ea-8135-5f8fa01df84d.png)

15.tambahkan codingan dibawah pada xampp\htdocs\rest-api\application\config\database.php

![16](https://user-images.githubusercontent.com/62322621/79173101-ce18b380-7e20-11ea-9f4e-c7ea05f1a946.png)

16.xampp\htdocs\rest-api\application\controllers\api.php tambahkan juga code seperti dibawah

![17](https://user-images.githubusercontent.com/62322621/79173107-d113a400-7e20-11ea-8fc1-0d6cd419c7c5.png)

![18](https://user-images.githubusercontent.com/62322621/79173143-e5f03780-7e20-11ea-96e9-5a650f0ac3a7.png)

17.lalu buatlah database buku_alamat dengan tabel alamat dan sesuaikan kolom seperti ini

![19](https://user-images.githubusercontent.com/62322621/79173752-b17d7b00-7e22-11ea-8afe-cb0ca4398634.png)

18.jalankan perintah ng build --base-href ./ dan pindahkan folder dist ke xampp/htdocs, ubah nama folder dist menjadi buku-alamat agar bisa dijalan dibrowser

![20](https://user-images.githubusercontent.com/62322621/79173897-2a7cd280-7e23-11ea-8869-46955d0725dd.png)

![21](https://user-images.githubusercontent.com/62322621/79173904-3072b380-7e23-11ea-9ac7-6529969b9306.png)

19.hasil network pada browser

![22](https://user-images.githubusercontent.com/62322621/79173914-35376780-7e23-11ea-8f9e-beb243d46ede.png)

