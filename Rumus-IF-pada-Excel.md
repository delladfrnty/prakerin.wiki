### Rumus IF

Fungsi IF atau rumus IF adalah salah satu fungsi excel dalam kategori atau kelompok logical yang sering digunakan untuk melakukan uji logika tertentu pada rumus microsoft excel.

Rumus Excel IF akan menghasilkan sebuah nilai tertentu jika kondisi yang kita tentukan untuk dievaluasi terpenuhi (TRUE) dan akan menghasilkan nilai lainnya apabila uji logika atau kondisi itu terpenuhi (FALSE).

### IF Bertingkat

Rumus IF bertingkat yaitu dengan menggunakan IF Excel sebagai argument dari rumus IF lainnya. Fungsi ini sering juga disebut sebagai fungsi pengambilan keputusan, dimana kita menetapkan rule / aturan dalam menentukan nilai yang berbeda, sehingga nilai tersebut akan dikelompokkan sesuai dengan batasan yang telah ditentukan.

**Contoh Penggunaan Rumus IF Bertingkat :**

Jika rata - rata nilai siswa **lebih dari 89**, maka keterangan predikat **A**.
Jika rata - rata nilai siswa **lebih dari 79**, maka mendapatkan predikat **B**.
Jika rata - rata nilai siswa **lebih dari 69**, maka keterangan predikat **C**.
Jika rata - rata nilai siswa **lebih dari 59**, maka mendapatkan predikat **D**.
Jika rata - rata nilai siswa **kurang dari 59**, maka mendapatkan predikat **E**.

Bentuk penulisan rumus 
**=IF(J4>=0,IF(J4<=59,"E",IF(J4<=69,"D",IF(J4<=79,"C",IF(J4<=89,"B",IF(J4<=100,"A"))))))**. Jika sudah mendapatkan hasil lakukan drag dari sel K4 hingga K14

![](https://1.bp.blogspot.com/-BngnpUzyrmk/YDRbg4GdbQI/AAAAAAAABEM/5afiNRfcENkaVayv4hCHAwEPRTWnDZvdACLcBGAsYHQ/s1237/Screenshot_14.png)

Hasilnya...

![](https://1.bp.blogspot.com/-tAkP_UnJyl8/YDRdacTxOuI/AAAAAAAABEY/LtOcVFSzEYcZIgDu90mXvH_k3rF-c9UswCLcBGAsYHQ/s1236/Screenshot_15.png)

### IF Ganda / Multi

Rumus IF ganda / multi adalah jenis rumus logika IF yang terdiri dari 2 atau lebih IF dalam penulisan rumus.

**Catatan :**

1. Penggunaan rumus excel IF ganda harus ditutup dengan tanda kurung

2. Tanda kurung harus disesuaikan dengan jumlah IF yang ditulis dalam rumus

3. Penggunaan rumus IF ganda bisa dioperasikan sampai 8 IF (8 syarat 9 pilihan)

4. Jika data yang dimasukkan berupa teks maka harus ditulis diantara tanda kutip

**Contoh penggunaan rumus IF ganda :**

* Jika rata-rata nilai siswa lebih dari 80, maka keterangan predikat baik
* Jika rata-rata nilai siswa lebih dari 78, maka keterangan predikat cukup
* Jika rata-rata nilai siswa kurang dari 78, maka keterangan predikat kurang

Bentuk penulisan rumus : **=IF(J4>80,"BAIK",IF(J4>78,"CUKUP","KURANG"))** jika sudah, lakukan drag dari K4 hingga K14

![](https://1.bp.blogspot.com/-osjbLOg5K5w/YDReO1NoleI/AAAAAAAABEo/g4zLXsKWXXEPT2pwch-tS4T2tR5R2RaOACLcBGAsYHQ/s1327/Screenshot_16.png)

Contoh Hasilnya Seperti ini..

![](https://1.bp.blogspot.com/-M3nfZmlMxck/YDRhKelulUI/AAAAAAAABFI/Hr3X-YzeCDwum4fjTRsinZbYJBG0VMzUgCLcBGAsYHQ/s1238/Screenshot_18.png)