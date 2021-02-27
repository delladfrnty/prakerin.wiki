Rumus fungsi SUMIF merupakan gabungan dari 2 fungsi Excel yaitu SUM dan IF. SUM berguna untuk melakukan penjumlahan dan IF berguna untuk menentukan kondisi TRUE dan FALSE. Rumus SUMIF digunakan untuk melakukan penjumlahan dengan kriteria tertentu. Kalian dapat menggunakan rumus SUMIF untuk menentukan nilai rentang yang memenuhi kriteria yang telah ditentukan

> **=SUMIF(RANGE,CRITERIA,[SUM_RANGE])**

* **RANGE** merupakan rentang sel yang akan kamu evaluasi menurut kriteria. Sel disetiap rentang harus merupakan angka, atau nama, array, atau referensi yang berisi angka. Rentang yang dipilih dapat berisi tanggal dalam format Excel standar
* **CRITERIA** dalam bentuk angka, ekspresi, referensi sel, teks atau fungsi yang menentukan sel mana yang akan ditambahkan. Kriteria tes atau kriteria apapun yang mencakup simbol logika atau matematika harus disertakan dalam tanda kutip ganda ("..."). Jika kriteria adalah numerik, maka tanda kutip ganda tidak dibutuhkan
* **SUM_RANGE** (OPTIONAL) merupakan sel aktual yang ditambahkan, jika kamu ingin menambahkan sel yang lain dari yang sudah ditentukan dalam argumen rentang. Jika argumen SUM_RANGE, range(sel yang sama dimana kriteria ditetapkan)

**Contoh :**

![](https://1.bp.blogspot.com/-jRE4B6GzHI0/YDqI35PAK8I/AAAAAAAABKw/d4g5-EkczsMIrikFqzAI8XCuwNAZ1OhOACLcBGAsYHQ/s769/Screenshot_8.png)

* **=SUMIF(B5:B11,100)** rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai 100 pada range B5:B11
* **=SUMIF(B5:B11,">100")** rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai lebih dari 100 pada range B2:B11

_**Angka yang lebih dari 100 pada range B5:B11 adalah 200+300+200 = 700**_

* **=SUMIF(B5:B11,"<100")** rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai kurang dari 100 pada range B5:B11

_**Angka yang kurang dari 100 pada range B5:B11 adalah 50+50 = 100**_
