**Konfigurasi Virtual Host**

1. Setting terlebih dahulu network pada adapter 1 dan 2 dengan **Bridged Adapter**

![](https://1.bp.blogspot.com/-GMv29kyap9A/X7_OikYjDmI/AAAAAAAAA4A/FSjtQ-IqKOs9aEaG5Tgk2yNSDXM5JqghQCLcBGAsYHQ/s744/Screenshot_48.png)

2. Login terlebih dahulu pada debian kalian

![](https://1.bp.blogspot.com/-1COqljFfflY/X7_PGqIryNI/AAAAAAAAA4I/uxRyEXTt0w4dZ6bYz-hPxqVv7ueRkmS6wCLcBGAsYHQ/s636/Screenshot_1.png)

3. Masukkan perintah **ifconfig** untuk melihat settingan IP Address pada server

![](https://1.bp.blogspot.com/-bEYQFoAvbrw/X7_Q5QV1hHI/AAAAAAAAA4U/lKH3lV1DVxQsgfEUI8YBwVviiOvxNYvRACLcBGAsYHQ/s757/Screenshot_49.png)

4. Kemudian kita install lynx dengan perintah **apt install lynx**

![](https://1.bp.blogspot.com/-hfRwBLwERVY/X7_Rg95P78I/AAAAAAAAA4c/Q104Fcm2pGM1cbN3SoJxPGfzvh2LDmcPACLcBGAsYHQ/s705/Screenshot_37.png)

5. Setelah itu buatlah folder dengan perintah **mkdir -p /var/www/namafolder.com/public_html**

![](https://1.bp.blogspot.com/-XZULdg039Xc/X7_R8kQovcI/AAAAAAAAA4k/g_vNJyo5gzw2a_SacEzLoqLYebRrpzqXACLcBGAsYHQ/s656/Screenshot_18.png)

6. Kita ubah hak akses /var/www menjadi 755 dengan menggunakan perintah **chmod -R 755 /var/www**

![](https://1.bp.blogspot.com/-A-ttMNito2c/X7_SULBTfyI/AAAAAAAAA4s/CuNBsBM9sgYN5FaK87c6X6nrwkc_dEPjQCLcBGAsYHQ/s510/Screenshot_19.png)

7. Masukkan perintah **cd /var/www/namafolder.com/public_html** untuk masuk kedalam folder yang telah kita buat sebelumnya

![](https://1.bp.blogspot.com/-yXAtA7DYPXM/X7_Sz70k31I/AAAAAAAAA40/3XsxFInvhrgAFAIj7TufY7yPjonKKicqgCLcBGAsYHQ/s627/Screenshot_20.png)

8. Lalu buat file dengan perintah **touch namafile.html**

![](https://1.bp.blogspot.com/-D1IREz1OMug/X7_TG-vzuPI/AAAAAAAAA48/Ipmftgdl1DIJn60R6DyKd0wg4djjQl2zwCLcBGAsYHQ/s629/Screenshot_21.png)

9. Masukkan kedalam file tersebut dengan perintah **nano namafile.html**

![](https://1.bp.blogspot.com/-89JBuokmGn8/X7_Ta_QOEUI/AAAAAAAAA5E/7ZC0zhXSUH4EhoutnWaWT9ILcytTS_KwwCLcBGAsYHQ/s571/Screenshot_22.png)

10. Gunakan tag html untuk membuat teks, masukkan perintah **<h1> kalimat apa saja yang ingin kalian ketik </h1>**

![](https://1.bp.blogspot.com/-k6X2q2EhKDQ/X7_UOYYocjI/AAAAAAAAA5Q/XYNKieBqIsAn7l6dki6Z1NK8EQBR7LkLwCLcBGAsYHQ/s803/Screenshot_50.png)

11. Keluarlah dari folder tersebut dengan perintah **cd ..**

![](https://1.bp.blogspot.com/-d3TWp2R0JQs/X7_UlVhCP7I/AAAAAAAAA5Y/g2VAbCCdZMcINXS_okpmYGIU7eBD4-dVQCLcBGAsYHQ/s498/Screenshot_24.png)

12. Kita masuk kedalam folder yang lain menggunakan perintah **cd namafolder**

![](https://1.bp.blogspot.com/-pYgUjRzhxe0/X7_U4hn7mfI/AAAAAAAAA5g/ZeHjOgHyRpwg756PrSgUW3ocx95LjtTpACLcBGAsYHQ/s547/Screenshot_25.png)

13. Bukalah file yang telah kita buat sebelumnya dengan perintah **nano index.html**

![](https://1.bp.blogspot.com/-1hC2YFE_-ZE/X7_VKr4sopI/AAAAAAAAA5o/p9YYR9yg558c7mW8n2xqtGOxRtEjH6-qQCLcBGAsYHQ/s596/Screenshot_26.png)

14. Gunakan tag html untuk membuat teks, masukkan perintah **<h1> kalimat apa saja yang kalian inginkan </h1>**

![](https://1.bp.blogspot.com/-OzHxj5a0fCw/X7_VzUKm_gI/AAAAAAAAA5w/cTKNHyt6ie44wHvLw0kwD69HoQruWgqcQCLcBGAsYHQ/s799/Screenshot_51.png)

15. Masukkan kedalam folder dengan perintah **cd /etc/apache2** dan kedalam folder yang lainnya juga dengan perintah **cd sites-available**

![](https://1.bp.blogspot.com/-oeu9emhieQc/X7_WQuLjegI/AAAAAAAAA54/KQsJRQt3Ju0IfqBXEgl6NpdCu5nwt4BCQCLcBGAsYHQ/s716/Screenshot_28.png)

16. Setelah itu kita salin file 000-default.conf ke file kita dengan menggunakan perintah **cp 000-default.conf namafile**

![](https://1.bp.blogspot.com/-GiBS12W_1UU/X7_Wo7YzMBI/AAAAAAAAA6E/GPIGY_T_kZkTJrHl99VyBUSkg2Avs06QQCLcBGAsYHQ/s685/Screenshot_29.png)

17. Lalu buka file yang telah dibuat sebelumnya dengan perintah **nano namafile.com**

![](https://1.bp.blogspot.com/-UnLzIggAVWE/X7_XLHZImwI/AAAAAAAAA6M/kt_hr0wA9eE1xpma0KDke6R3nzGigzlqACLcBGAsYHQ/s579/Screenshot_30.png)

18. Edit lah file seperti seperti pada gambar dibawah ini, jika sudah save dengan tekan **ctrl+x --> y --> enter**

![](https://1.bp.blogspot.com/-XLEqrVtzCzU/X7_ZX2Sh45I/AAAAAAAAA6Y/1E0glbTwDIYJ5cKCCLLUECeonGmyL_znQCLcBGAsYHQ/s802/Screenshot_52.png)

19. Gunakan perintah **cp (file yang ingin dicopy) (file yang dituju)** untuk mengcopy folder 1 ke folder 2

![](https://1.bp.blogspot.com/-zHrDtS_LA38/X7_ZyeBXjII/AAAAAAAAA6g/oCx0w55tLZ4GDGuX7m9aObODAi52j7CdwCLcBGAsYHQ/s637/Screenshot_32.png)


20. Masuk ke dalam file yang kedua yang telah kalian buat sebelumnya dengan perintah **nano namafile.conf**

![](https://1.bp.blogspot.com/-rF6zoRCC6X0/X7_aK0vVWmI/AAAAAAAAA6s/lnm1VaFiuyU3iw2BlVgJrRnjqjC8c2fkQCLcBGAsYHQ/s540/Screenshot_33.png)

21. Edit file tersebut seperti pada gambar dibawah ini, jika sudah save dengan **ctrl+x --> y --> enter**

![](https://1.bp.blogspot.com/-UuTr9TcY3E4/X7_a0xnI70I/AAAAAAAAA68/sU8N8HJc5G4fT472I6pxAjksNiqgoO6dwCLcBGAsYHQ/s800/Screenshot_53.png)

22. Kita aktifkan virtal hostnya dengan perintah **a2ensite namafile.conf**

![](https://1.bp.blogspot.com/-fr3yTggasVA/X7_bW_Rc82I/AAAAAAAAA7E/1HKLcUuvl4QDIwB1u--3pomsq7aW9kJuwCLcBGAsYHQ/s668/Screenshot_36.png)

23. Buka file /etc/hosts dengan menggunakan perintah **nano /etc/hosts**, lalu masukkan IP Address server dan nama domainnya, jika sudah tekan **ctrl+x --> y --> enter**

![](https://1.bp.blogspot.com/-xQRZlFjSoqw/X7_c3THgLUI/AAAAAAAAA7Q/hp_RQo1zEVU-s3JS99A0EMn_0gPRRSQXACLcBGAsYHQ/s799/Screenshot_54.png)

24. Muat ulang apache2ny dengan perintah **systemctl reload apache2**

![](https://1.bp.blogspot.com/-s7sTpGyG_H8/X7_eA9H4-XI/AAAAAAAAA7w/ThaO3d3lExs94xDJ5mS4QoUUJtDnulgaQCLcBGAsYHQ/s592/Screenshot_38.png)

**Test dengan lynx**

1. Masukkalah kedalam lynx kalian dengan perintah **lynx servername**

![](https://1.bp.blogspot.com/-zxic2YVMWAs/X7_dnDZKiPI/AAAAAAAAA7Y/ghwwnxCC28AS43gk6dMAvOi_6SejPmblwCLcBGAsYHQ/s542/Screenshot_39.png)

2. Seperti inilah tampilannya, jika ingin keluar kalian bisa **tekan Q --> Y**

![](https://1.bp.blogspot.com/-9XavwT2m-tM/X7_e7f9eapI/AAAAAAAAA8A/ydAaUlPYTC0lcayM4ygUu62jR8-HURaBQCLcBGAsYHQ/s803/Screenshot_47.png)

3. Masukkalah kedalam lynx kalian dengan perintah **lynx servername**

![](https://1.bp.blogspot.com/-hX6jX13rRgo/X7_fZIvoOSI/AAAAAAAAA8M/H8ggKuVVbNEtvStLEeLgihicM4SoLU0YACLcBGAsYHQ/s516/Screenshot_55.png)

4. Seperti inilah tampilannya, jika ingin keluar kalian bisa tekan **Q --> Y**

![](https://1.bp.blogspot.com/--MxOquRcxwM/X7_flRmPhHI/AAAAAAAAA8Q/CeNiJEOtzFAkHqu78xbiPTT3W4i2whjlgCLcBGAsYHQ/s801/Screenshot_46.png)
