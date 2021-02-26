Rumus Excel Left, Mid, dan Right adalah fungsi teks yang paling sering digunakan untuk melakukan manipulasi data string (teks). Ketiga rumus tersebut termasuk kedalam fungsi teks (teks function) pada Ms. Excel. Berikut penjelasan, cara menggunakan dan contohnya.

* LEFT mengambil karakter atau beberapa karakter paling kiri dalam suatu sel yang memuat string (teks)
* MID mengambil karakter atau beberapa karakter tengah dari sautu sel yang memuat string (teks)
* RIGHT megambil karakter atau beberapa karakter paling kanan dari suatu sel yang memuat string (teks)

### Rumus LEFT

Rumus Excel Left merupakan fungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter yang berada paling kiri dalam suatu sel yang memuat string (teks). Berikut sistematika penulisannya :

> **=LEFT(text,[num_chars])**

* Syntax **LEFT** digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter paling kiri
* **text** adalah teks yang diketik langsung, referensi sel, maupun teks hasil sebuah rumus Excel yang ingin diambil sebagian karakternya yang dimulai dari yang paling kiri
* **[num_chars]** adalah banyaknya karakter yang diambil berupa nilai bilangin bulat

**Contoh Rumus Excel LEFT Menggunakan Teks dari Sel Lain**

![](https://1.bp.blogspot.com/-BLPK_N3fGZg/YDkiHxE8HRI/AAAAAAAABKI/Y9QOssG2Ch4w2H-HTGqHe0Z6KAqP1HDYwCLcBGAsYHQ/s697/Screenshot_1.png)

Hal yang perlu diperhatikan :

* Ketika menggunakan fungsi left untuk mengambil sejumlah karakter string pastikan jumlah karakter bernilai lebih besar dari nol (tidak bernilai negatif), karena jika bernilai negatif maka keluaran akan mengahasilkan pesan kesalahan berupa #VALUE! (Perhatikan NO2)
* Jika jumlah karakter dikosongkan, maka dapat diasumsikan sebagai 1 (Perhatikan NO4)
* Jika jumlah karakter lebih besar dari panjang teks, maka fungsi left akan mengambil seluruh string yang ada (Perhatikan NO6)

### Rumus MID

Rumus Excel MID adalah fungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter tengah dari suatu sel yang memuat string (teks). Berikut sistematika penulisannya :

> **=MID(text,start_num,num_chars)**

* Syntax **MID** digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter tengah
* **teks** adalah teks yang diketik langsung, referensi sel, maupun teks hasil buatan rumus excel yang ingin diambil sebagian karakternya
* **start_num** adalah nilai index karakter awal, index karakter dimulai dari angka 1, misalnya : "EXCEL" dengan index1=E, 2=X, 3=C, 4=E dan 5=L
* **num-chars** merupakan banyaknya karakter yang diambil berupa nilai bilangan bulat

**Contoh Rumus Excel MID Menggunakan Teks dari Sel Lain**

![](https://1.bp.blogspot.com/-GjhO9bHIhsY/YDkk9LZjVgI/AAAAAAAABKQ/egOAR81b0AMYTVy_ny67fpEuoOwGqXryQCLcBGAsYHQ/s693/Screenshot_2.png)

Hal yang perlu diperhatikan :

* Jika awal karakter lebih besar dari pada panjang teks, maka fungsi MID akan mengeluarkan teks kosong (Perhatikan NO6)
* Jika awal karakter lebih kecil dari pada panjang teks, namun jumlah karakter melebihi panjang teks, maka fungsi MID akan mengeluarkan karakter dari karakter awal hingga ujung teks (Perhatikan NO2)
* Jika awal karakter atau jumlah karakter lebih kecil dari 1, maka fungsi MID akan memberikan keluaran nilai kesalahan #VALUE! (Perhatikan NO3)

### Rumus RIGHT

Rumus RIGHT adalah fungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter yang berada dipaling kanan dari suatu sel yang memuat string (teks). Berikut sistematika penulisannya :

> **=RIGHT(text,[num_chars])**

* Syntax **RIGHT** digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter paling kanan
* **text** adalah teks yang diketik langsung, referensi sel, maupun teks hasil sebuah rumus Excel yang ingin diambil sebagian karakternya yang dimulai dari yang paling kanan
* **[num_chars]** adalah banyaknya karakter yang diambil berupa nilai bilangan bulat

**Contoh Rumus Excel RIGHT Menggunakan Teks dari Sel Lain**

![](https://1.bp.blogspot.com/-j5HTZuBESEk/YDkm3aIYt5I/AAAAAAAABKY/kBmm4EPNTTwo7IrSDUuCW9XP3LBWh9RnACLcBGAsYHQ/s710/Screenshot_3.png)

Hal yang harus diperhatikan :

* Jumlah karakter fungsi right harus lebih besar dari pada nol
* Jika jumlah karakter kosong, maka dapat diasumsikan sebagai 1 atau hanya akan diambil 1 karakter dari paling kanan (Perhatikan NO4)
* Jika jumlah karakter bernilai 0, maka akan diberikan keluaran teks kosong (Perhatikan NO3)
* Jika jumlah karakter lebih besar dari panjang teks, maka fungsi RIGHT akan memberikan keluaran seluruh string (Perhatikan NO6)

**Contoh Perhitungan / Pembacaan**

![](https://1.bp.blogspot.com/-muxlVkyndh4/YDknpe6CroI/AAAAAAAABKg/6P_-zwVOVq8IQRzBDl7053BvKxaK-w4sACLcBGAsYHQ/s972/Screenshot_4.png)