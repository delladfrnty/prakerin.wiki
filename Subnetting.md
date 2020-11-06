  Apa itu Subnetting ?

Subnetting adalah teknik memecah network (jaringan komputer) menjadi beberapa subnetwork yang lebih kecil. Subnetting hanya dapat dilakukan pada IP Address kelas A, kelas B an kelas C saja. Dan dengan teknik subnetting, maka suatu network dapat menciptakan beberapa network tambahan, tetapi hal itu syang nya bisa mengurangi jumlah maksimum host yang ada dalam setiap network tersebut

Berikut ini adalah beberapa contoh hasil dari data subnetmask default dengan menggunakan cara notasi desimal bertitik.

*Kelas alamat : Kelas A

Subnet mask (biner) : 11111111.00000000.00000000.00000000

Subnet mask (desimal) : 255.0.0.0

*Kelas alamat : Kelas B

Subnet mask (biner) : 11111111.11111111.00000000.00000000

Subnet mask (desimal ) : 255.255.0.0

*Kelas alamat : Kelas  C

Subnet mask (biner) : 11111111.11111111.11111111.00000000

Subnet mask (desimal) : 255.255.255.0

**Perhitungan IP Subnet**

Prefix                  Subnet mask 255.255.255.(256-jmlh IP)                  Jumlah Ip                   Jumlah host (Jumlah IP-2)

/24                                255.255.255.0                                  256                                   254

/25                               255.255.255.128                                 128                                   126

/26                               255.255.255.192                                  64                                    62

/27                               255.255.255.224                                  32                                    30
/28                               255.255.255.240                                  16                                    14
/29                               255.255.255.248                                   8                                     6
/30                               255.255.255.252                                   4                                     2
/31                               255.255.255.254                                   2                                     -
/32                               255.255.255.255                                   1                                     -

**Perhitungan Subnet**

Rumus menghitung jumlah IP Address dalam subnet mask

                                    **2'(32-n), dimana n = prefix subnet**

1.) 192.168.50.1/24
   2'(32-24) = 2'8 = 256 
   Seluruh host = 256 - 2 = 254 (1 untuk broadcast dan 1 untuk network)
   Network = 192.168.50.0
   Broadcast = 192.168.50.255
   Hostmin = 192.168.50.1
   Hostmax = 192.168.50.254
   Range IP yang aktif = 192.168.50.1 - 192.168.50.254
   Subnetmask = 255.255.255.(256-256)
                255.255.255.0


