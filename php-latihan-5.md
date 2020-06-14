langkah membuat biodata mahasiswa

1.aktifkan xampp terlebih dahulu

![Capture](https://user-images.githubusercontent.com/62322621/84596911-92cf4b00-ae8a-11ea-9cb1-fd60168d079f.PNG)

2 tuliskan kode html untuk formmhs.html dan save

<html>
<body>
<b><center>Muhammad Alrizki</center></b>
<b><center>(1800016139)</center></b>
<BR> 
<b><center>TEKWEB LANJUT KELAS B </center></b>
<b><center>PRAKTIKUM TEKWEB E</center>
<BR>
<BR>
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

3.kemudian buatlah file php nya kodenya:

<html>
<head>
<title>Output</title>
</head>

<body>
<b><center>Muhammad Alrizki</center></b>
<b><center>1800016139</center></b>
<BR> 
<b><center>TEKWEB LANJUT KELAS B </center></b>
<b><center>PRAKTIKUM TEKWEB F</center>
<BR>
<BR>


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

