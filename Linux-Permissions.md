Assalamu'alaikum Wr.Wb

Untuk kali ini, materi yang akan dipelajari adalah bagaimana cara mengganti permissions
pada file/folder dan owners (pemilik) melalui 'command line' disistem linux.
Ada 2 perintah dasar yang bisa kalian gunakan untuk melakukan hal tersebut, yaitu: Chmod' dan 'Chown"

Jadi didalam linux kita akan menemukan 3 jenis atau kelas yang berbeda, yaitu:

-  Owner : Pengguna yang membuat dan memiliki file / direktori

-  Group : Semua pengguna yang merupakan anggota dalam grup yang sama

-  Others : Semua pengguna lainnya dalam sistem yang bukan owner atau member dari sebuah group



**A . Chmod**

Chmod adalah perintah yang digunakan untuk merubah hak akses atau permissions dari suatu dile atau folder. Perintah chmod akan memungkinkan kita untuk mengganti permission file/folder. Kita akan belajar bagaimana cara melakukannya hanya dengan menyertakan nomor - nomor secara bersamaan. Setiap tipe permissions memiliki nomornya masing - masing 

R : Read : 4

W : Write : 2

X : Execute : 1

Pada dasarnya, kalian menjumlahkan angkanya tergantung pada tingkat izin yang ingin kalian berikan.

Nomor izinnya adalah:

0 = ---

1 = --x

2 = -w-

3 = -wx

4 = r-

5 = r-x

6 = rw-

7 = rwx

Sebagai contoh:

chmod 777 nama folder akan memberikan izin baca, tulis, dan eksekusi untuk semua orang.

chmod 700 foldername akan memberikan izin baca, tulis, dan eksekusi hanya untuk pengguna.

chmod 327 nama folder akan memberikan izin menulis dan mengeksekusi (3) untuk pengguna, w (2) untuk grup, dan membaca, menulis, dan mengeksekusi untuk pengguna.

 **Contoh :**

1. loginlah didebian linux kalian yang telah diinstall. Jika belum terinstall bisa kalian lihat tutorial nya [disini!](https://ddefrianty.blogspot.com/2020/07/administrasi-sistem-jaringan-asj.html). Masuk ke folder yang terdapat file yang telah kalian buat

Perintah : **cd namafolder/**

Contoh : **cd manajer_bisnis/**

lalu ketik perintah **ls -lah**, maka akan muncul seperi pada tampilan dibawah ini. Contoh disini kita akan mengubah permission nya menjadi 655 dengan cara sebagai berikut. 

![](https://1.bp.blogspot.com/-sx7Ja39yxrE/X61X-5nHW-I/AAAAAAAAAu0/QFEX1uiZzUEjsIiuxDqfek-O0UONFuc1ACLcBGAsYHQ/s646/Screenshot_18.png)

2. Ketik perintah **chmod 655 namafile.txt**
    Contoh : **chmod 655 Training_MB1.txt**
                   **chmod 655 Training_MB2.txt**
                   **chmod 655 Training_MB3.txt**
Kemudian ketik perintah **ls -lah** untuk mengeceknya, maka disitu telah berubah

![](https://1.bp.blogspot.com/-HUmecmurkeg/X61X-345QOI/AAAAAAAAAu4/JbkZOEtDATwWQqefNFbmSAGO81zKm-izwCLcBGAsYHQ/s654/Screenshot_19.png)

3. Kita beri contoh yang lain misal disini kita akan mengubah permission menjadi 543 maka kita ketik perintah seperti ini :

Perintah : **cd namafolder/**

Contoh : **cd manajer_HRD/**

Sebelum itu kita ketik **ls -lah** untuk mengecek terlebih dahulu

![](https://1.bp.blogspot.com/-kGAUrW9ltPw/X61pGcDGcvI/AAAAAAAAAvI/xdWqNae4r1cggHim1EgZAoDC0Q8cuP-WwCLcBGAsYHQ/s655/Screenshot_20.png)

4. Ketik perintah : **chmod 543 namafile.txt**
    Contoh :  **chmod 543 Training_HRD1.txt**
                    **chmod 543 Training_HRD2.txt**
                    **chmod 543 Training_HRD3.txt**
     
   Kemudian kita cek dengan perintah **ls -lah** 

![](https://1.bp.blogspot.com/-DXb0xMGy-mE/X61pGb0_5SI/AAAAAAAAAvE/7O0H4FVNKdwwLHk5yfD7UOh6DUEw1SF2gCLcBGAsYHQ/s655/Screenshot_21.png)

**B . Chown**

Chown adalah perintah dilinux yang bisa menguba kepemilikkan suatu file/folder ke user lain. Saat kita memiliki file (contoh : Training_MB1.txt , Training_MB2.txt , Training_MB3.txt) dan kita ingin membuat owner dan grup file ini menjadi sesuai yang kalian inginkan.

**Contoh :** 

1. Masuk kedalam folder yang terdapat file yang telah kalian buat

Perintah : **cd namafolder/**

Contoh : **cd manajer_bisnis/** 

Kemudian ketik perintah : **chown -R defri:defri /home/delladefrianty/manajer_bisnis**

Kemudian untuk pengecekkan ketik perintah **ls -lah** 

![](https://1.bp.blogspot.com/-yBXFDpljyYg/X61rySfV1ZI/AAAAAAAAAvg/RKiuqLpLD9Enx21ittC8F6nzhBJEGOGQQCLcBGAsYHQ/s801/Screenshot_43.png)

2. Selanjutnya kita lakukan pengujian untuk hak akses tersebut
    - Ketik perintah **su namauser** (untuk namauser ini kalian gunakan nama yang lain)
    - Ketik perintah **nano Training_MB1.txt** (nama file yang telah kalian buat) kemudian tekan **Enter**

![](https://1.bp.blogspot.com/-eDmnjYgb4nE/X61ryTKDahI/AAAAAAAAAvc/h4wDFRpAgJ06HeRViU0J83aXl7L6JmSRQCLcBGAsYHQ/s729/Screenshot_44.png)

3. Tampilan dibawah ini ada pemberitahuan bahwa **File 'Training_MB1.txt' is unwritable**
Jika ada pemberitahuan seperti itu maka artinnya kita tidak di berikan akses untuk menulis di dalam file tersebut. 
Kita coba untuk mengetik kalimat apa saja untuk file tersebut

![](https://1.bp.blogspot.com/-LepCbckpzPE/X61rzIFdIRI/AAAAAAAAAvk/kxMggkLRVnMqJ8fm2jPrSNreB1dNPNODACLcBGAsYHQ/s801/Screenshot_45.png)

Jika sudah tekan **Ctrl + O --> Ctrl + X --> Y**

4. Selanjutnya kita lihat apakah kalimat yang kita ketik tersebut muncul atau tidak dengan perintah **cat namafile.txt**
Contoh : **cat Training_MB1.txt**
Jika tampilan seperti dibawah ini maka permission 655 / -rw-r-x-r-x menandakan bahwa user / pemilik dapat membaca, menulis dan tidak dapat mengeksekusi. Group dapat membaca, tidak dapat menulis dan dapat mengekseusi. Other dapat membaca, tidak dapat menulis dan dapat mengeksekusi

![](https://1.bp.blogspot.com/-oJaUhMo-cL4/X61rzTpiw5I/AAAAAAAAAvo/QSlL4VXcVpE1f-G-42I4pwKIGiMLUbtgACLcBGAsYHQ/s328/Screenshot_46.png)

5. Contoh lainnya sebagai berikut. Masuk kedalam folder yang yang telah ada filenya yang sudah kalian buat. 
Perintah : **cd namafolder/**
Contoh : **cd manajer_keuangan/**
Kemudian ketik perintah : **chown -R dellad:dellad /home/delladefrianty/manajer_keuangan**
Lakukan pengecekkan dengan perintah **ls -lah** disitu tertulis permissionnya -rw------- yang mengartikan user / pemilik dapat membaca, menulis dan tidak dapat mengeksekusi. Group tidak dapat membaca, tidak dapat menulis dan tidak dapat mengeksekusi. Other tidak dapat membaca, tidak dapat menulis dan tidak dapat mengeksekusi

![](https://1.bp.blogspot.com/-52meyOUpNkg/X64E5qr7oOI/AAAAAAAAAwA/Hc4AX_ePDV4aIGIkaoUiCTRtaRMMJN_MACLcBGAsYHQ/s800/Screenshot_52.png)

6. Selanjutnya kita lakukan pengujian :
  - Ketik perintah **su namauser** (untuk namauser ini kalian gunakan nama yang lain)
  - Ketik perintah **nano Training_K1.txt** (nama file yang telah kalian buat) kemudian tekan **Enter**

![](https://1.bp.blogspot.com/-YBkGosXxgpo/X64GtMVR1AI/AAAAAAAAAwM/c-6ir3bFGao1ZmssPJnJzXTYEEdEzzcVgCLcBGAsYHQ/s666/Screenshot_65.png)

7. Disini ada pemberitahuan **'Error reading Training_K1.txt: Permission danied'** yang mengartikan bahwa permission denied,berarti tidak diberikan izin untuk user tersebut

![](https://1.bp.blogspot.com/-OSRKSaZiu9w/X64GtXxjnBI/AAAAAAAAAwQ/qyKsJKvO8Q4tjb1QAoI8Y2SLzzHuG3pKwCLcBGAsYHQ/s802/Screenshot_67.png)

Kita coba untuk mengetik kalimat apa saja, setelah tekan **Ctrl + O --> Ctrl + X --> Y** 

![](https://1.bp.blogspot.com/-yRN92fkcOaQ/X64H4fSRHSI/AAAAAAAAAwo/P_iAM-w3kzUQQw-6L2JtBEESbg7KyNirwCLcBGAsYHQ/s804/Screenshot_68.png)

8. Selanjutnya kita lihat apakah kalimat yang kita ketik tersebut muncul atau tidak dengan perintah **cat namafile.txt**
Contoh : **cat Training_K1.txt**
Jika tampilan seperti dibawah ini maka permission 600 / -rw-------- menandakan bahwa user / pemilik dapat membaca, menulis dan tidak dapat mengeksekusi. Group tidak dapat membaca, tidak dapat menulis dan tidak dapat mengeksekusi. Other tidak dapat membaca, tidak dapat menulis dan tidak dapat mengeksekusi

![](https://1.bp.blogspot.com/-Vgy8ik8AblI/X64GtYs-hkI/AAAAAAAAAwU/kxB94ZVYUA0ediQHCBDHPstlZu7AFyTUACLcBGAsYHQ/s488/Screenshot_66.png)

Pemberitahuan diatas menandakan bahwa user tersebut tidak diberikan izin

9. Contoh yang lain sebagai berikut. Masuk kedalam folder yang telah ada file yang pernah kalian buat
Perintah : **cd namafolder/**
Contoh : **cd manajer_pemasaran/**
Kemudian ketik perintah : **chown -R adiba:adiba /home/delladefrianty/manajer_pemasaran**
Kemudian ketik perintah **ls -lah** disitu tertulis permissions -rwxrwxrwx yang menandakan bahwa user / pemilik dapat membaca, menulis dan mengeksekusi. Group dapat membaca, menulis dan mengeksekusi. Other dapat membaca, menulis dan mengeksekusi

![](https://1.bp.blogspot.com/-hn0Z0BfwtKY/X64KFoSpbHI/AAAAAAAAAw0/6svpW2FmR5ERAVZ9k8s2-8PARgvg2TcegCLcBGAsYHQ/s803/Screenshot_56.png)

10.  Selanjutnya kita lakukan pengujian :
  - Ketik perintah **su namauser** (untuk namauser ini kalian gunakan nama yang lain)
  - Ketik perintah **nano Training_MPS1.txt** (nama file yang telah kalian buat) kemudian tekan **Enter**

![](https://1.bp.blogspot.com/-hHDXISkeR9g/X64LM_9i0tI/AAAAAAAAAxA/T_3ewV3TYcwQSnzve9xJENmmZZ5AWQX_ACLcBGAsYHQ/s724/Screenshot_69.png)

11. Kita ketik kalimat apa saja, jika sudha tekan **Ctrl + O --> Ctrl + X --> Y**

![](https://1.bp.blogspot.com/-LbwSYFB3L84/X64LM3_FUQI/AAAAAAAAAxI/-iituUIbp7oU0g4ncByTP1quMq3RbtLtgCLcBGAsYHQ/s800/Screenshot_71.png)

12. Kemudian kita lihat apakah kalimat yang kita ketik tersebut muncul atau tidak dengan perintah **cat namafile.txt**
Contoh : **cat Training_MPS1.txt**
Jika tampilan seperti dibawah ini maka permission 777 / -rwxrwxrwx yang menandakan bahwa user / pemilik dapat membaca, menulis dan mengeksekusi. Group dapat membaca, menulis dan mengekseusi. Other dapat membaca, menulis dan mengeksekusi

![](https://1.bp.blogspot.com/-oLrirBDFnew/X64LNwEPc7I/AAAAAAAAAxM/YmCneS_SstgtNa_0jhmMATnSWAJGGsOawCLcBGAsYHQ/s518/Screenshot_72.png)