Rumus CountIFadalah fungsi yang ada pada Ms. Excel yang digunakan untuk menghitung berapa banyak data menggunakan kriteria / syarat / kondisi yang dapat ditentukan sendiri

**> =COUNTIF(RANGE, CRITERIA)**

* **RANGE** merupakan sekolompok cell yang akan dihitung jumlah datanya
* **CRITERIA** merupakan kriteria / syarat / kondisi yang ditentukan, atau bisa juga disebut sebagai syarat data yang akan dihitung jumlahnya

**Contoh :**

![](https://1.bp.blogspot.com/-Cid8JQdsVpU/YDqLhegQkJI/AAAAAAAABK4/Mu2_mIXwfqUF7LGyGfP3pzbxPeaIeletQCLcBGAsYHQ/s647/Screenshot_7.png)

* **=COUNTIF(C5:C11,80)** rumus tersebut digunakan untuk menghitung jumlah cell pada range C5:C11 yang isinya bernilai 80
* **=COUNTIF(C5,C11,">80")** rumus tersebut digunakan untuk menghitung jumlah cell pada range C5:C11 yang isinya bernilai lebih dari 80
* **=COUNTIF(C5:C11,"<80")** rumus tersebut digunakan untuk menghitung jumlah cell pada range C5:C11 yang isinya bernilai kurang dari 80

Note : Saat mengunakan rumus COUNTIF, kriteria teks atau kriteria apapun yang mencakup simbol ekspresi logika atau matematika harus disertakan dalam **tanda kutip ganda ("...")**. Jika kriteria adalah numerik, maka tanda kutip ganda tidak diperlukan 
