A.langkah membuat biodata mahasiswa

1.aktifkan xampp terlebih dahulu

![Capture](https://user-images.githubusercontent.com/62322621/84596911-92cf4b00-ae8a-11ea-9cb1-fd60168d079f.PNG)

2 tuliskan kode html untuk mhs.html dan save

![yuf](https://user-images.githubusercontent.com/62322621/84634480-14bb8480-af1c-11ea-9a4b-47a0d7774878.PNG)



<html>
<body>

<FORM ACTION ="output.php" method="POST">
NIM : <INPUT TYPE=TEXT NAME="NIM"> <BR> <BR>
Nama : <INPUT TYPE=TEXT NAME="NAMA"> <BR> <BR>
Jenis Kelamin : 
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Laki-laki"> Laki-laki 
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Perempuan"> Perempuan 
<BR> <BR>
Program Studi :
<SELECT NAME="PRODI" >
<OPTION VALUE="FISIKA">FISIKA
<OPTION VALUE="BIOLOGI">BIOLOGI
<OPTION VALUE="MATEMATIKA">MATEMATIKA
<OPTION VALUE="SISTEM INFORMASI">SISTEM INFORMASI
</SELECT>
<BR> <BR>
<INPUT TYPE=SUBMIT VALUE="Kirim"> <BR> 

</FORM>
</body>
</html>


dan gambarnya dibrowser akan seperti ini :

![rey](https://user-images.githubusercontent.com/62322621/84597379-d9727480-ae8d-11ea-9b64-10ac876f92f5.PNG)



3.kemudian buatlah file php nya kodenya:

![dok](https://user-images.githubusercontent.com/62322621/84634515-22710a00-af1c-11ea-8778-f0c790149075.PNG)


<html>
<head>
<title>Output</title>
</head>

<body>

<table border="1" align="center">
<tr>
     <td width="117">NIM</td>
     <td width="14">:</td>
     <td width="218"> <?php echo $_POST["NIM"] ?></td>
</tr>
<tr>
     <td>NAMA</td>
     <td>:</td>
     <td><?php echo $_POST["NAMA"]?></td>
</tr>
<tr>
     <td>Jenis Kelamin</td>
     <td>:</td>
     <td><?php echo $_POST["KELAMIN"]?></td>
</tr>
<tr>
     <td>Program Studi</td>
     <td>:</td>
     <td><?php echo $_POST["PRODI"]?></td>
</tr>
<tr>
     <td align="center" colspan="3"><a href="mhs.html">BACK </a></td>
</tr>
</table>
</body>
</html>

maka output dibrowser akan seperti ini:

![rou](https://user-images.githubusercontent.com/62322621/84597518-a086cf80-ae8e-11ea-93cd-a5bc2a09f6b8.PNG)

4.hubungkan html dengan php masukan biodata mhs

![rey](https://user-images.githubusercontent.com/62322621/84597379-d9727480-ae8d-11ea-9b64-10ac876f92f5.PNG)

5.kemudian kirim maka akan terhubung ke file php:

![rou](https://user-images.githubusercontent.com/62322621/84597518-a086cf80-ae8e-11ea-93cd-a5bc2a09f6b8.PNG)



B.biodata ke dua:

1.tuliskan kode html denga format formmhs.html dan save

![rihan](https://user-images.githubusercontent.com/62322621/84635348-4d0f9280-af1d-11ea-8929-0cf8fe956738.PNG)


<html>
<body>


<FORM ACTION ="mhs.php" method="POST">
NIM  : <INPUT TYPE=TEXT NAME="NIM"> <BR> <BR>
Nama : <INPUT TYPE=TEXT NAME="NAMA"> <BR> <BR>
Jenis Kelamin : 
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Laki-Laki"> Laki-Laki 
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Perempuan"> Perempuan 
<BR> <BR>
Alamat : <BR>
<TEXTAREA NAME="ALAMAT" ROWS=2 COLS=50> </TEXTAREA> <BR>
<BR>
Program Studi :
<SELECT NAME="PRODI" >
<OPTION VALUE="FISIKA">FISIKA
<OPTION VALUE="BIOLOGI">BIOLOGI
<OPTION VALUE="MATEMATIKA">MATEMATIKA
<OPTION VALUE="SISTEM INFORMASI">SISTEM INFORMASI
</SELECT>
<BR> <BR>
Bahasa Pemrograman Yang Dikuasai : <BR>
<INPUT TYPE=CHECKBOX NAME="PEMROGRAMAN" VALUE="PASCAL/DELPHI"> PASCAL/DELPHI <BR>
<INPUT TYPE=CHECKBOX NAME="PEMROGRAMAN" VALUE="C/C++"> C/C++ <BR>
<INPUT TYPE=CHECKBOX NAME="PEMROGRAMAN" VALUE="VISUAL BASIC"> Visual Basic <BR>
<BR>
<INPUT TYPE=SUBMIT VALUE="Kirim"><BR>

</FORM>
</body>
</html>

maka outputnya akan seperti ini:

![roi](https://user-images.githubusercontent.com/62322621/84597845-ce6d1380-ae90-11ea-859b-116d5bd5c0d1.PNG)

2.untuk form php tulis kode dan save:

![syah](https://user-images.githubusercontent.com/62322621/84635366-51d44680-af1d-11ea-827f-0dbdc32ae884.PNG)
![syahh](https://user-images.githubusercontent.com/62322621/84635392-5862be00-af1d-11ea-8cde-955d907195a2.PNG)


<html>
<body>


<table border="1" align="center">
<tr>
     <td width="117">NIM</td>
     <td width="14">:</td>
     <td width="218"> <?php echo $_POST["NIM"] ?></td>
</tr>
<tr>
     <td>NAMA</td>
     <td>:</td>
     <td><?php echo $_POST["NAMA"]?></td>
</tr>
<tr>
     <td>JENIS KELAMIN</td>
     <td>:</td>
     <td><?php echo $_POST["KELAMIN"]?></td>
</tr>
<tr>
     <td>ALAMAT</td>
     <td>:</td>
     <td><?php echo $_POST["ALAMAT"]?></td>
</tr>
<tr>
     <td>PROGRAM STUDI</td>
     <td>:</td>
     <td><?php echo $_POST["PRODI"]?></td>
</tr>
<tr>
     <td>BAHASA PEMROGRAMAN YANG DIKUASAI</td>
     <td>:</td>
     <td><?php echo $_POST["PEMROGRAMAN"]?></td>
     
</tr>
<tr>
     <td align="center" colspan="3"><a href="formmhs.html">BACK </a></td>
</tr>
</table>
</body>
</html>

dan uotputnya akan seperti ini:

![rokok](https://user-images.githubusercontent.com/62322621/84598061-2eb08500-ae92-11ea-8d03-ff2e9f32e223.PNG)

3.gabungkan html dengan php nya

![roi](https://user-images.githubusercontent.com/62322621/84597845-ce6d1380-ae90-11ea-859b-116d5bd5c0d1.PNG)

ketika klik kirim maka akan terhubung dengan php nya

![rokok](https://user-images.githubusercontent.com/62322621/84598061-2eb08500-ae92-11ea-8d03-ff2e9f32e223.PNG)


