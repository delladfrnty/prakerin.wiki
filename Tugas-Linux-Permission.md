 1. Buatlah user dengan divisinya masing - masing dan 5 file laporan disetiap foldernya, dengan permission yang tepat, sesuai user dan groupnya masing - masing, dengan chmod dan user (user, group. other atau ugo)



*Divisi 1 

Group : Manajer UX/UI

Folder : UI/UX

User : 5

*Divisi 2 

Group : Pantry

Folder : asisten OB/OG

User : 5

**A. Divisi 1**

1. Membuat user dengan perintah **useradd**

![](https://1.bp.blogspot.com/-Yoij_zfqdwI/X7Qc8V7oMkI/AAAAAAAAAxs/b-K_cidYoSoaKDyldZqMWHG0o22-ayAzQCLcBGAsYHQ/s581/Screenshot_1.png)

2. Membuat group dengan perintah **groupadd**
3. Membuat folder / direktori dengan perintah **mkdir**

![](https://1.bp.blogspot.com/-Gc_BeKGbaGA/X7Qc8VrgE0I/AAAAAAAAAxo/Tb51WN5bm5EWHVWqm5CdstVD4GmQZxEAQCLcBGAsYHQ/s594/Screenshot_2.png)

4. Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod - a namauser -d namafolder -G namagroup**

![](https://1.bp.blogspot.com/-LtvqE2rZmQg/X7Qc8VN1n6I/AAAAAAAAAxw/JiVtdyWlEDkC7IbBNABLTdgUP946N5G2gCLcBGAsYHQ/s714/Screenshot_3.png)

5. Lihatlah daftar group dan user dengan perintah **cat /etc/group** 

![](https://1.bp.blogspot.com/-oTHouykj6jk/X7Qc9XvixFI/AAAAAAAAAx0/_esytssHS_QnBVA5OfaYWu4tZoKaAxwdwCLcBGAsYHQ/s606/Screenshot_4.png)

![](https://1.bp.blogspot.com/-OpJ374IgxqY/X7QeXimWcTI/AAAAAAAAAyM/uttqrF5S6BEO-3IVEbEL1Xxyzmcz1cLPQCLcBGAsYHQ/s715/Screenshot_5.png)

6. Kemudian buatlah 5 file dalam folder tersebut dengan menggunakan perintah **touch**
7. Lalu lihatlah hasilnya dengan perintah **ls** 

![](https://1.bp.blogspot.com/-L6IbmbOvt8o/X7QeXh0aCHI/AAAAAAAAAyE/Zp2KsV24P_MNCZFlGkwn_Tjd8lT2LfokwCLcBGAsYHQ/s731/Screenshot_7.png)

8. Kita ubah permission file sebelumnya menggunakan perintah **chmod ugo+rwx namafile**
9. Kemudian cek dengan menggunakan perintah **ls-lah**

![](https://1.bp.blogspot.com/-_2ReSmjLUww/X7QeYqfkm7I/AAAAAAAAAyQ/xQ3qANyNj_gRHhLY0FDEWhFhsr2quLAdgCLcBGAsYHQ/s734/Screenshot_8.png)

10. Lalu kita akan mengubah kepemilikan file / folder ke user lain dengan perintah chown dan cek dengan perintah **ls -lah**

![](https://1.bp.blogspot.com/-_qpI_FodjAE/X7QfdHuIrxI/AAAAAAAAAyw/XsRWN5xKTFQrau65nHgJJS6_iKnQjwQiwCLcBGAsYHQ/s732/Screenshot_9.png)

11. Lakukan pengujian :
    - Masukkan perintah **su username**
    - Masukkan perintah **nano namafile**

![](https://1.bp.blogspot.com/-G_R6EGYxF9Q/X7QfcB-O58I/AAAAAAAAAyo/kLYzY6S2EWglIUFZxjC5laM6eEnRsxRoQCLcBGAsYHQ/s696/Screenshot_10.png)

12. Maka disitu terdapat pemberitahuan **'Directory '.' is not writable'**, berarti user nur tidak memiliki akses untuk menulis dan hanya user yang telah terdaftar saja yang bisa menulis

![](https://1.bp.blogspot.com/-ioFuEvYbcnk/X7Qfb0fAXaI/AAAAAAAAAyk/PCVOUfJu7SAIC0K_7ggSfHQUxs4NWhNvQCLcBGAsYHQ/s802/Screenshot_11.png)

13. Masukkan perintah **chgrp namagroup namafile** untuk mengubah kepemilikkan group terhadap file atau folder

![](https://1.bp.blogspot.com/-86tZVCqOkQE/X7Ql7LHEFiI/AAAAAAAAAz4/BuCExonac6keFjxzSH74RRBUCB_e-LL5wCLcBGAsYHQ/s706/Screenshot_21.png)

**B. Divis 2**

1. Membuat user dengan perintah **useradd**

![](https://1.bp.blogspot.com/-H5eG1TRqLV4/X7QfcJVMEXI/AAAAAAAAAys/C-VbHbNJ1-sXeP_1Uyx3wB7I0vMTZKN1gCLcBGAsYHQ/s675/Screenshot_12.png)

2. Membuat group dengan perintah **groupadd**
3. Membuat folder / direktori dengan perintah **mkdir**

![](https://1.bp.blogspot.com/-tdMn2O66JwQ/X7Qg5dmA0BI/AAAAAAAAAzE/pyNlQZ2vNpMt-rcFHfk7eU__PRwPIaPbgCLcBGAsYHQ/s571/Screenshot_13.png)

4. Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod - a namauser -d namafolder -G namagroup**

![](https://1.bp.blogspot.com/-kKdIyWG8LJA/X7Qg5pVjbdI/AAAAAAAAAzI/TZ_movKcFnc3v-m76-AIIlghNO8iLmh8gCLcBGAsYHQ/s733/Screenshot_14.png)

5. Lihatlah daftar group dan user dengan perintah **cat /etc/group**

![](https://1.bp.blogspot.com/-oTHouykj6jk/X7Qc9XvixFI/AAAAAAAAAx0/_esytssHS_QnBVA5OfaYWu4tZoKaAxwdwCLcBGAsYHQ/s606/Screenshot_4.png) 

![](https://1.bp.blogspot.com/-lOX9yZfn8SM/X7Qg53XaW9I/AAAAAAAAAzM/JQHt1An8VH0PgSWqmkE1hELsYp9dkBBOwCLcBGAsYHQ/s734/Screenshot_15.png)

6. Kemudian buatlah 5 file dalam folder tersebut dengan menggunakan perintah **touch**
7. Lalu lihatlah hasilnya dengan perintah **ls**

![](https://1.bp.blogspot.com/-_k-9mxFKnoo/X7Qg6eKqo_I/AAAAAAAAAzQ/rHDBdmSM4jYSLFIG2lwQk3V3PJugjH4sACLcBGAsYHQ/s734/Screenshot_16.png)

8. Kita ubah permission file **Laporan_Tr1.txt** dengan perintah **chmod u+x,g+w,o+x Laporan_Tr1.txt**
9. Kemudian cek dengan menggunakan perintah **ls -lah**

![](https://1.bp.blogspot.com/-KbyjzJLRrP8/X7QhAZq35_I/AAAAAAAAAzU/eUYTeIMGsTwZhAkt4_YoJcLXhBnNclkPgCLcBGAsYHQ/s733/Screenshot_17.png)

10. Lalu kita ubah kepemilikkan file / folder ke user lain dengan perintah **chown** dan cek dengan perintah **ls -lah**

![](https://1.bp.blogspot.com/-CIMyrW4-Jus/X7QhAVJsxkI/AAAAAAAAAzY/GqdRg5hvTsgdSJrjb8aIMyNkt5FeYo7sgCLcBGAsYHQ/s802/Screenshot_18.png)

11. Lakukan pengujian :
    - Masukkan perintah **su namauser**
    - Masukkan perintah **nano namafile**

![](https://1.bp.blogspot.com/-M5KBUKHWXf4/X7QhAQM_X1I/AAAAAAAAAzc/Xr6mxq-mn0wUXaNWcVl0bkCLY7qnq_SsACLcBGAsYHQ/s704/Screenshot_19.png)


12. Maka ada pemberitahuan bahwa **'File 'Laporan_Tr1.txt' is unwritable'**, yang berarti user icha tidak memiliki akses untuk menulis, kecuali user root memberi akses kepada user icha untuk menulis

![](https://1.bp.blogspot.com/--SoCZaVTflM/X7QhBR2l9TI/AAAAAAAAAzg/tN1_ZnoN5hM4zVsAj0OyDVELH1hb-lNEwCLcBGAsYHQ/s803/Screenshot_20.png)