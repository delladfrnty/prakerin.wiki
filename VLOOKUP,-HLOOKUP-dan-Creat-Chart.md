![](https://1.bp.blogspot.com/-fNcX2EYFsgk/YCuLfSOSdkI/AAAAAAAAA-4/plyjtBjkA9grbNa_vyVnvidWmoFr5FRqACLcBGAsYHQ/s236/Excel-Logo.jpg)


**VLOOKUP**

 VLOOKUP digunakan untuk menampilkan data dari sebuah tabel yang disusun dalam format vertikal.

Bentuk penulisan fungsinya yaitu :

=VLOOKUP(lookup_value,table_array.colom_index_num) atau bisa juga dibaca 

=Vlookup(nilai kunci,letak table,nomor kolom)

**HLOOKUP**

 HLOOKUP adalah fungsi yang digunakan untuk mengambil suatu nilai dari tabel lain yang akan dijadikan referensi dengan membaca data secara horisontal.

Bentuk penulisan fungsinya yaitu :

=HLOOKUP(lookup_value,table_array,row_index_num) atau bisa juga dibaca 

=HLOOKUP(nilai kunci,letaktabel,nomor baris)

**Contoh Soal VLOOKUP dan HLOOKUP**

Bukalah Ms. Office Excel anda lalu ketikkan soal dibawah ini :

![](https://1.bp.blogspot.com/-cW6iwt4H9kQ/YCvd4-slroI/AAAAAAAAA_Q/D6HkEZSu3o0_dfPnUwZza0fCQQ5rwmlygCLcBGAsYHQ/s735/Screenshot_1.png)

**1. Menghitung Gaji Pokok**

    Untuk menghitung gaji pokok gunakan fungsi vlookup di sel D5. Setelah mengisi formula disel D5, copy formula atau drag hingga sel D9. Bentuk penulisan fungsinya sama dengan yang telah dijelaskan sebelumnya, yaitu **=VLOOKUP(lookup_table, table_array, col_index_num)**

* **lookup_value**, diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data. 
* **table_ array** merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu yang akan dibaca
* **col_index_num**, nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri

Rumus untuk penulisan di sel D5 **=VLOOKUP(B5,B15:E17,2)** kemudian copy hingga sel D9

![](https://1.bp.blogspot.com/-d2fjUnbOiOs/YCvd5dSqz1I/AAAAAAAAA_Y/iZ2LxDU_8OoaaTvy63lvJyClHnrlxsEnQCLcBGAsYHQ/s728/Screenshot_2.png)

**2. Menghitung Tunjangan**

    Untuk menghitung tunjangan gunakan fungsi VLOOKUP di sel E5. Setelah mengisi formula di sel E5, copy formula atau drag hingga sel E9.

Rumus untuk penulisan di E5 **=VLOOKUP(B5,B15:E17,3)** kemudian copy hingga sel E9

![](https://1.bp.blogspot.com/-JCIjIYxVD8w/YCvd5BLPSGI/AAAAAAAAA_U/rO1UiReNg6k-rJi4dM-Ma0EsrT2bwBJAQCLcBGAsYHQ/s736/Screenshot_3.png)

**3. Menghitung Transportasi**

    Gunakan fungsi VLOOKUP di sel F5. Setelah mengisi formula di sel F5, copy formula atau drag hingga F9.

Rumus untuk penulisan di sel F5 **=VLOOKUP(B5,B15:E17,4)** kemudian copy hingga sel F9

![](https://1.bp.blogspot.com/-kDAnhsdsh4I/YCvd6J29AhI/AAAAAAAAA_c/9lvKYfJ1Dd8FjdGC2i9IY5IZtWzQaYdRgCLcBGAsYHQ/s730/Screenshot_4.png)

**4. Menghitung Total Gaji**

    Untuk menghitung total gaji gunakan fungsi SUM di sel G5, penulisan rumusnya **=SUM(D5:F5)**. Setelah mengisi formula disel G5, copy formula atau drag hingga sel G9.

Rumus penulisn untuk sel G5 **=SUM(D5:F5)** atau **=D5+E5+F5** kemudian copy hingga sel G9

![](https://1.bp.blogspot.com/-yg1ybCfsn8Q/YCvlfe9efdI/AAAAAAAAA_8/HvpEx3zj-pg1BdPfZCzPQxKn2srojiXqwCLcBGAsYHQ/s731/Screenshot_5.png)

**5. Menghitung Pajak**

    Untuk menghitung pajak gunakan fungsi HLOOKUP disel H5, copy formula atau drag hingga sel H9

Rumus untuk penulisan di sel H5 **=HLOOKUP(B5,G14:I15,2)*D5** kemudian copy hingga sel H9

![](https://1.bp.blogspot.com/-wAqw7_lGRXQ/YCvlfXQHgTI/AAAAAAAABAA/WG_YzjnBXUYRDpQGp525hgse6iJd58pJQCLcBGAsYHQ/s759/Screenshot_6.png)

**6. Menghitung Gaji Bersih**

    Untuk menghitung gaji bersih, gunakan fungsi SUM di sel I5, kemudian copy formula atau drag hingga sel I9.

Rumus penulisan untuk sel I5 **=SUM(G5-H5)** atau dengan **=G5-H5** kemudian copy hingga sel I9

![](https://1.bp.blogspot.com/-FBEaSCULMU4/YCvlfWgnAiI/AAAAAAAAA_4/JGj89ouJg3UxtsSSbESdGQAZWGVoQRXrACLcBGAsYHQ/s737/Screenshot_7.png)

**7. Menghitung Total**

    Langkah perhitungan terakhir adalah menghitung total masing - masing bagian yang telah dikerjakan sebelumnya, dengan menggunakan fungsi SUM pada sel D10

Rumus penulisan untuk :
**sel D10 =SUM(D5:D9)**
**sel E10 =SUM(E5:E9)**
**sel F10 =SUM(F5:F9)**
**sel G10 =SUM(G5:G9)**
**sel H10 =SUM(H5:H9)**
**sel I10 =SUM(I5:I9)**

![](https://1.bp.blogspot.com/-7lzRIBE5MLc/YCvlgLpFekI/AAAAAAAABAE/GN4Y0K3iDDARiAcJhNzNeaF2F-5avJADACLcBGAsYHQ/s729/Screenshot_8.png)

Hasilnya :

![](https://1.bp.blogspot.com/-XBHZZOWP5fY/YCvsHmEmRvI/AAAAAAAABAw/7rssB6fJXv8domQlfOMxOYMiNA8hpa3MACLcBGAsYHQ/s729/Screenshot_9.png)

**Create Chart**
    
    1. Select dari sel **B3** hingga **I10**
    2. Buka tools **insert**
    3. Pilih icon **Recommended Charts**

![](https://1.bp.blogspot.com/-0RuwD7rfoMw/YCvsGmJlgpI/AAAAAAAABAs/RQIkojP43Y0WjmcZ2daeNvJfeD1Mev9pQCLcBGAsYHQ/s774/Screenshot_10.png)

 4. Pilihlah charts yang kalian inginkan, jika sudah klik "OK"

![](https://1.bp.blogspot.com/-3iJOIlshOeQ/YCvsGi0eGvI/AAAAAAAABAk/RxFZ6YWB41ES9Lz-DT03po1F3MS-bxZDgCLcBGAsYHQ/s635/Screenshot_11.png)

5. Kalian bisa memilih design untuk chart kalian sesuai dengan yang kalian inginkan pada tools design

![](https://1.bp.blogspot.com/-lMBqab2s37U/YCvsGgxL6oI/AAAAAAAABAo/aDL4wVCj-vcuRK-NPsAa-vf9-Qwt_0d3wCLcBGAsYHQ/s1163/Screenshot_12.png)

6. Dan inilah hasilnya

![](https://1.bp.blogspot.com/-fq1eFt-stSg/YCvumNMt7yI/AAAAAAAABBQ/bMXapTEiPu8BbVMUJ5diVP4Qpp3pIg45wCLcBGAsYHQ/s1302/Screenshot_13.png)