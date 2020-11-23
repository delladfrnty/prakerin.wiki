1. Login lah terlebih dahulu pada debian kalian masing - masing

![](https://1.bp.blogspot.com/-oI2x0YKG2H4/X7vGVYkkcqI/AAAAAAAAA2M/0HfWDWhGdc0uWfBTs9vIRbrhCo610_YQwCLcBGAsYHQ/s636/Screenshot_1.png)

2. Pastikan apakah jaringan telah tersambung atau belum dengan menggunakan perintah ping google.com

![](https://1.bp.blogspot.com/-Ug0uAe_OKYc/X7vGVTLHuhI/AAAAAAAAA2U/gi-OkEM7KkIUqAVB-CwTP5Iz9cYhAYY5wCLcBGAsYHQ/s757/Screenshot_2.png)

3. Kemudian install packet apache web server dengan menggunakan perintah apt install apache2 -y

![](https://1.bp.blogspot.com/-NZwtaJsAqvg/X7vGVc8Se-I/AAAAAAAAA2Q/MvLlx8UPq6EHQJvzk0e0GTn6ME-NdhrhgCLcBGAsYHQ/s761/Screenshot_3.png)

Tunggu sampai installasi selesai

![](https://1.bp.blogspot.com/-gmTbsAopciQ/X7vGWRNCGTI/AAAAAAAAA2Y/43DzCdo_THQhgxApMQ5FzDVSKhGa8vJBQCLcBGAsYHQ/s797/Screenshot_4.png)

4. Setelah installasi selesai kita masukkan perintah systemctl status apache2 untuk mengecek status apakah sudah siap atau belum untuk melakukan koneksi

![](https://1.bp.blogspot.com/-knHKQTwmZHk/X7vHfDsVKMI/AAAAAAAAA20/53p8Urq4FtI8UdMkCiO-hyyfiGSZbgeYwCLcBGAsYHQ/s802/Screenshot_7.png)

5. Kemudian bukalah browser lalu ketik alamat IP Server kalian, untuk memverifikasi bahwa semuanya berfungsi dengan benar. Dan lihat hasilnya jika seperti pada gambar dibawah maka kita akan dibawa ke halaman awal default apache

![](https://1.bp.blogspot.com/-nDkVwDE7Moc/X7vHfN-jK4I/AAAAAAAAA24/Bx9-O6pI08EkdCW2pCvZs4bNin7H_i3cwCLcBGAsYHQ/s1365/Screenshot_8.png)

6. Setelah itu masuk kedalam folder apache degan perintah cd /etc/apache2, dan masukkan perintah ls -lah untuk menampilkan seluruh file yang berada pada folder tersebut

![](https://1.bp.blogspot.com/-7-3jxtRKcus/X7vHgLR8ktI/AAAAAAAAA28/dsLRIuXHPJA5S_0UeKbHy0mv07sik0PwgCLcBGAsYHQ/s628/Screenshot_9.png)

7. Masuk juga kedalam folder yang lainnya dengan perintah cd sites-available dan gunakan perintah ls -lah untuk menampilkan seluruh file yang ada didalam nya

![](https://1.bp.blogspot.com/-YOmO9RWq-ec/X7vHfJWkLuI/AAAAAAAAA2w/A4eem84AeeogCypJdeSaI2DbuNQ9nJ0XQCLcBGAsYHQ/s610/Screenshot_10.png)

8. Lalu masukkan perintah less 000-default.conf untuk menampilkan konten file atau output dari suatu perintah dalam halaman 000-default.conf

![](https://1.bp.blogspot.com/-vt71rNEIrjo/X7vJ34UyYQI/AAAAAAAAA3Y/mMPhvjbjMEUUeOHtpb-1u6vbcJu2OAGIQCLcBGAsYHQ/s757/Screenshot_11.png)

9. Dan masukkan perintah less default-ssl.conf untuk menampilkan konten file atau output dari suatu perintah dalam halaman default-ssl.conf

![](https://1.bp.blogspot.com/-MqBH_Z_I2tQ/X7vJ3tjzl1I/AAAAAAAAA3Q/7mePsRknzY8Fql63NXPB_mVWVGLBgPrWwCLcBGAsYHQ/s633/Screenshot_12.png)

Dan seperti ini tampilannya

![](https://1.bp.blogspot.com/-9Ye5CPy0vek/X7vJ332neoI/AAAAAAAAA3U/uwVArOlUDQ4j-PAVELqq9RDuvB9m3m1NgCLcBGAsYHQ/s798/Screenshot_13.png)

10. Kita keluar dari folder sites-available dengan perintah cd .. dan masukkan perintah ls -lah untuk menampilkan seluruh file

![](https://1.bp.blogspot.com/-15BHuHVkaBQ/X7vJ4i4Ab0I/AAAAAAAAA3c/iDxgams4Z1kEMN6rFbPv4C_F1LnHiG7dwCLcBGAsYHQ/s760/Screenshot_14.png)

11. Masuklah kedalam folder sites-enbaled dengan menggunakan perintah cd sites-enabled dan gunakan perintah ls -lah untuk menampilkan seluruh file yang terdapat dalam folder tersebut

![](https://1.bp.blogspot.com/-xUQynpW0qi4/X7vK44E6JUI/AAAAAAAAA3s/JfhJA1_659EodP7Nvvqn14LhkgVve-chwCLcBGAsYHQ/s783/Screenshot_15.png)

12. Lihat isi file 000-default.conf dengan menggunakan perintah cat 000-default.conf

![](https://1.bp.blogspot.com/-ccEF79aVugI/X7vK5AjNxRI/AAAAAAAAA3w/WCF2XY8MGWgv4jSfwrYHfo05iCeRUbHzACLcBGAsYHQ/s775/Screenshot_16.png)