   GitHub adalah sebauh situs yang menyediakan layanan hosting remote repository ( dengan menggunakan git ) sehingga anggota tim bisa saling bekerja sama dalam membangun sebuah program denan mudah. Cukup push untuk mensubmit dan fecth untuk mengunduh pemutakhiran. GitHub menawarkan paket gratis untuk Project Open Source dan uga komersial


Membuat file!!!

1. Login terlebih dahulu pada debian yang telah diinstall

![](https://1.bp.blogspot.com/-4ld_VWM_LEs/X7pVUMD313I/AAAAAAAAA0Q/o_7fKPfBEQg91GL8qURgUbrfamhnatfEQCLcBGAsYHQ/s657/Screenshot_12.png)

2. Ketik perintah mkdir untuk membuat folder / direktory baru

    Contoh : mkdir TrainingDella

![](https://1.bp.blogspot.com/-Pd3cI1Nd0lE/X7pVUEjuUxI/AAAAAAAAA0M/MdI6F6L7IGEokuGgz8z-a5fgIvS_dbyxACLcBGAsYHQ/s570/Screenshot_13.png)

3. Masuklah kedalam folder yang telah kalian buat dengan perintah cd namafolder/

    Contoh : cd TrainingDella/

![](https://1.bp.blogspot.com/-B1xwMyyuMQA/X7pVUPK5VnI/AAAAAAAAA0I/tTBcrnpFUMANLjnKFQjh9kRvhLwwJIIRQCLcBGAsYHQ/s652/Screenshot_14.png)

4. Buatlah file dengan menggunakan perintah touch

    Contoh : touch Report_Training.txt

![](https://1.bp.blogspot.com/-w44deAckj0E/X7pVVJyAnjI/AAAAAAAAA0U/gCN8WK6iCmcZMgSeGfjyqMshXV4vaB4hQCLcBGAsYHQ/s580/Screenshot_15.png)

5. Untuk menampilkan satu atau lebih data string kedalam internet, gunakan perintah echo
    Contoh : echo "ReportTKJ" > Report Training.txt

![](https://1.bp.blogspot.com/-GDCiKgvXfBI/X7pVVbNp4MI/AAAAAAAAA0Y/DC_iIz09fEMlzfiXHQjy8OtgBLBdtgr5gCLcBGAsYHQ/s668/Screenshot_16.png)

6. Membuat repository baru dengan perintah git init .

![](https://1.bp.blogspot.com/-4WDDSMnvwD0/X7pXvh1BwcI/AAAAAAAAA00/wIEEdeL_0d8Vv3ra6CCLK4qLYzESWILXwCLcBGAsYHQ/s641/Screenshot_17.png)

7. Tambahkan file kedalam index dengan menggunakan perintah git add .

![](https://1.bp.blogspot.com/-YN4qrPcz0QQ/X7pXvp-aw3I/AAAAAAAAA0w/ppcDtI15iJ4cOG3ASBRH2DWzNZ-W_-TUwCLcBGAsYHQ/s618/Screenshot_18.png)

8. Mari mengatur konfigurasi sesuai dengan keinginan pengguna, seperti menggunakan email, username, algoritma dan diff, format file, dll
    Contoh : git config --global user.email "delladefrianty.smkn1tkja19@gmail.com"

![](https://1.bp.blogspot.com/-MToEBpJXmjY/X7pXvqeU9xI/AAAAAAAAA04/irUWMo1sogIJG_f0f4dfB-qVmbQdZh_UQCLcBGAsYHQ/s804/Screenshot_19.png)

 Contoh : git config --global user.name "delladefrianty"

![](https://1.bp.blogspot.com/-zQ57Vrak8Zw/X7pXw-j0erI/AAAAAAAAA08/391uQunzB34l-ojKZKA52Q2xeSN14bZcwCLcBGAsYHQ/s757/Screenshot_20.png)

9. Agar user bisa menghubungkan repository local ke remote server gunakan perintah git remote add origin
    Contoh : git remote add origin (link GitHub kalian)

![](https://1.bp.blogspot.com/--zn46TK9SWE/X7pXxQv29yI/AAAAAAAAA1A/_vGItNXB0LM1K--jYNqj5K_L0sF5FrG0gCLcBGAsYHQ/s801/Screenshot_21.png)

10. Masukkan perintah git remote -v untuk menampilkan repository yang sedang dikonfigurasi

![](https://1.bp.blogspot.com/-95pQYpznu_s/X7pZ8RhfByI/AAAAAAAAA1c/JibpD6tBc3AREUc4RhngV-ujw9y7e6Z4QCLcBGAsYHQ/s561/Screenshot_22.png)

11. Gunakan perintah git commit untuk melakukan commit pada perubahan ke head. Ingat, bahwa perubahaan apapun yang dicommit tidak akan langsung ke remote repository
    Contoh : git commit -m "isi dengan keterangan untuk commit"

![](https://1.bp.blogspot.com/-B88oZ7eD80E/X7pZ8BiV-BI/AAAAAAAAA1Y/WS40pom8OUEfMU-ErBF-1ipmR3EO8ATxQCLcBGAsYHQ/s629/Screenshot_23.png)

12. Agar push mengirimkan perubahan kemaster branch dari remote repository yang berhubungan dengan direktori kerja kalian, gunakanlah perintah git push
    Contoh : git push origin master
    - Lalu masukkan username github
    - Dan password github kalian

![](https://1.bp.blogspot.com/-fCWhR4d1WA4/X7pZ8BswizI/AAAAAAAAA1U/xfMWWLv-GnABkJHosov-vu-HCXD0hThjgCLcBGAsYHQ/s658/Screenshot_24.png)

13. Untuk menampilkan daftar commits yang ada dibranch beserta detailnya, silahkan masukkan perintah git log

![](https://1.bp.blogspot.com/-8HF5b-sSpXk/X7pZ89_oyKI/AAAAAAAAA1g/ktctTN15D-gvcTXZ0HzgVMU550iGtmMTwCLcBGAsYHQ/s587/Screenshot_25.png)

14. Kemudian bukalah github pasa desktop kalian, jika pada branch telah terdapatfile yang telah kalian buat, maka Membuat File Baru di Repository GitHub kalian telah berhasil
   Github Account --> Code --> Main --> View All Branches

![](https://1.bp.blogspot.com/-9Ma8evWv-pg/X7pcDktxXeI/AAAAAAAAA18/oxzvBzAMOsUkhniORargKvOq5qdEzN4GQCLcBGAsYHQ/s1351/Screenshot_26.png)

Maka jika tampilannya seperti ini kalian telah berhasil.

![](https://1.bp.blogspot.com/-J-S5Al066GM/X7pcDtg_nXI/AAAAAAAAA14/BMoqNC5RHnMJ-jfi_XXSrsEhaR4xxTgzwCLcBGAsYHQ/s1347/Screenshot_27.png)