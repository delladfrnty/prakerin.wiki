1. Membuat user baru dengan menggunakan perintah **useradd**
    contoh : **useradd dellad**

    ![](https://lh3.googleusercontent.com/-kJF52DIJh7A/X6QvWeOztMI/AAAAAAAAAsc/OyWE6LaZSuYXMDCRPzG6oiWvqKZ-1XKSwCLcBGAsYHQ/image.png)

2. Lalu membuat group baru dengan perintah **groupadd**
    contoh : **groupadd direktur_adm_keuangan**

    ![](https://lh3.googleusercontent.com/-RCUjQgqN0XQ/X6Qv-h35GjI/AAAAAAAAAso/3YEsQp3r2mgU9HpVAHoQJLE8MaXDhzXCgCLcBGAsYHQ/image.png)

3. Kemudian membuat folder dengan perintah **mkdir**
    contoh : **mkdir manajer_keuangan**

    ![](https://lh3.googleusercontent.com/-FlGh7Ir-2l8/X6QwYnIzExI/AAAAAAAAAs0/fmIdUSrCJLE7rxamU6yAOdEvWMAVLLz1gCLcBGAsYHQ/image.png)

4. Setelah itu daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod -a namauser -d namafolder -G namagroup**
    contoh : **usermod -a dellad -d manajemen_keuangan -G direktur_adm_keuangan**

    ![](https://lh3.googleusercontent.com/-shbNqXFKR80/X6QxB1mhpvI/AAAAAAAAAs8/DK36_nm267IrP--dcZsx9qeB_Op3-65EwCLcBGAsYHQ/image.png)

5. Selanjutnya kita lihat daftar user dan group dengan perintah **cat /etc/apt/group**

    ![](https://lh3.googleusercontent.com/-6whK5rG46sU/X6QxbIfyGeI/AAAAAAAAAtE/JQbKhVhqMNIBNH5pJ70vf-RPIvlcg4LuQCLcBGAsYHQ/image.png)

Maka tampilannya seperti ini :

    ![](https://lh3.googleusercontent.com/-d5UJgC5CgRc/X6QyaVED2tI/AAAAAAAAAtM/ELfm7Dwk2Dw5KETwmEs9mTLcUajTquMLQCLcBGAsYHQ/image.png)