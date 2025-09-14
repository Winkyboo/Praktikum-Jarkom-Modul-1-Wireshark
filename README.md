[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/tPVgLsdF)
| Name | NRP | Class |
| ---- | --- | ----- |
| Willy Marcelius  | 5025241096 | Jaringan Komputer C   |

## Task 1

- Flag

  `JARKOM25{Ja0G_Bbbb4ng3t_S1_CI90KEYB3GTLK4TPE96967I55G44LL0xl0vel12k5bbtrqur3ol1me652gbb3_077626e655236e0a0b34308786b5a395}
`

> a. Berapa banyak packet yang terekam pada file pcapng?

> _a. How many packets are recorded in the pcapng file?_

**Answer:** `9596`

- Filter expression

  `Tidak menggunakan filter apapun.`

- Explanation

  `Soal ini tidak memerlukan filter apapun karena total packet yang terekam pada file pcapng sudah terlihat di bagian kanan bawah wireshark`
  
  ![WhatsApp Image 2025-09-14 at 01 20 55_022b803e](https://github.com/user-attachments/assets/e1407d21-b642-4fe7-aa70-363bc71364c4)


- Output result

  ![WhatsApp Image 2025-09-12 at 19 44 50_d6884417](https://github.com/user-attachments/assets/403facd2-aa1c-4a55-981d-c9c462db5968)

<br>
<br>

> b. Ada berapa jenis protocol (total) yang terekam pada traffic?

> _b. How many types of protocol (totals) are recorded in the traffic?_

**Answer:** `12`

- Filter expression

  `Tidak menggunakan filter apapun.`

- Explanation

  `Pada soal ini tidak diperlukan filter apapun, dikarenakan total banyaknya jenis protocol dapat kita temukan langsung pada bagian statistics -> protocol hierarchy. Dapat dihitung jumlah protocol yang terdapat ada 12.`

  ![WhatsApp Image 2025-09-14 at 01 41 42_c50ac4ca](https://github.com/user-attachments/assets/c906140e-69ee-4fbc-a9ac-b76285e643a1)


- Output result

  ![WhatsApp Image 2025-09-12 at 19 44 50_d6884417](https://github.com/user-attachments/assets/403facd2-aa1c-4a55-981d-c9c462db5968)

<br>
<br>

> c. Ada berapa jenis protocol berbasis TCP yang terekam pada traffic?

> _c. How many types of TCP-based applications protocol are recorded in the traffic?_

**Answer:** `8`

- Filter expression

  `Tidak menggunakan filter apapun.`

- Explanation

  `Pada soal ini tidak diperlukan filter apapun, dikarenakan total banyaknya jenis protocol berbasis TCP dapat kita temukan langsung pada bagian statistics -> protocol hierarchy. Dapat dihitung jumlah protocol yang terdapat ada 8.`

  ![WhatsApp Image 2025-09-14 at 01 47 10_40d48307](https://github.com/user-attachments/assets/9a176fc7-bb86-4c5b-8041-f6e786a5ff3e)


- Output result

  ![WhatsApp Image 2025-09-12 at 19 44 50_d6884417](https://github.com/user-attachments/assets/403facd2-aa1c-4a55-981d-c9c462db5968)

  <br>
  <br>

> d. Ada berapa banyak packet dengan protokol TCP murni yang terekam pada traffic (tanpa data)?

> _d. How many packets with pure TCP protocol are recorded in the traffic (without data)?_

**Answer:** `3223`

- Filter expression

  `tcp && !http && !vnc && !ftp && !udp && !hipercontracer && !data && !telnet && !thrift && !sigcomp`

- Explanation

  `Karena pada soal hanya diminta packet dengan protokol TCP murni, saya menggunakan ekspresi filter seperti di atas, yang bertujuan hanya menampilkan packet berbasis protokol tcp, dengan me-negasikan protokol berbasis lainnya.`

  ![WhatsApp Image 2025-09-14 at 01 56 10_5a43873d](https://github.com/user-attachments/assets/3967be71-0a77-4fa5-ae8f-c76902f7ad8c)


- Output result

  ![WhatsApp Image 2025-09-12 at 19 44 50_d6884417](https://github.com/user-attachments/assets/403facd2-aa1c-4a55-981d-c9c462db5968)

## Task 2

- Flag

  `JARKOM25{N1c3_0ne_b4nggg_ZEVZOHNNKGyuMM13ycshjambgznejfpvfrgnsc3r4t0ps15539622158338777360_62edc497ece0c9b000694a1e38a7f604}`

> a. Berapa banyak packet berhasil yang berbasis murni TCP dan memiliki flag [ACK]?

> _a. How many packets succeed that are pure TCP based and have [ACK] flag?_

**Answer:** `3209`

- Filter expression

  `tcp && !http && !vnc && !ftp && !udp && !hipercontracer && !data && !telnet && !thrift && !sigcomp && tcp.flags.ack == 1 && !tcp.analysis.flags`

- Explanation

  `Karena pada soal hanya diminta packet dengan protokol TCP murni, saya menggunakan ekspresi filter seperti di atas, yang bertujuan hanya menampilkan packet berbasis protokol tcp, dengan me-negasikan protokol berbasis lainnya. Selain itu untuk menampilkan packet yang juga memiliki flag [ACK], dapat menggunakan command tcp.flags.ack == 1 dan kita dapat menggunakan command !tcp.analysis.flags supaya yang muncul hanyalah packet yang berhasil dan tidak error`

  ![WhatsApp Image 2025-09-14 at 02 08 46_30e04d7b](https://github.com/user-attachments/assets/41022692-c3f8-434b-91a9-37a59e02c814)


- Output result

  <img width="2826" height="612" alt="image" src="https://github.com/user-attachments/assets/f16d2b39-629a-473d-9efa-22a687c4d7cd" />


  <br>
  <br>

> b. Berapa banyak packet berhasil yang berbasis murni TCP yang hanya memiliki flag [ACK]?

> _b. How many packets succeed that are pure TCP based and have only [ACK] flag?_

**Answer:** `3172`

- Filter expression

  `tcp && !http && !vnc && !ftp && !udp && !hipercontracer && !data && !telnet && !thrift && !sigcomp && tcp.flags.ack == 1 && !tcp.analysis.flags && tcp.flags.cwr == 0 && tcp.flags.syn == 0 && tcp.flags.fin == 0 && tcp.flags.push == 0 && tcp.flags.res == 0 && tcp.flags.reset == 0`

- Explanation

  `Mirip seperti soal sebelumnya, saya menggunakan ekspresi filter seperti di atas, yang bertujuan hanya menampilkan packet berbasis protokol tcp, dengan me-negasikan protokol berbasis lainnya. Selain itu untuk menampilkan packet yang juga memiliki flag [ACK], dapat menggunakan command tcp.flags.ack == 1 dan kita dapat menggunakan command !tcp.analysis.flags supaya yang muncul hanyalah packet yang berhasil dan tidak error. Akan tetapi, karena pada soal ini diminta yang hanya memiliki flag [ACK], saya menegaskan command dengan membuat kondisi false untuk flags selain ack.`

  ![WhatsApp Image 2025-09-14 at 11 32 51_e59a1386](https://github.com/user-attachments/assets/6fc2a4cc-e841-4713-aef0-13d74a26d036)


  

- Output result

  <img width="2826" height="612" alt="image" src="https://github.com/user-attachments/assets/f16d2b39-629a-473d-9efa-22a687c4d7cd" />

  <br>
  <br>

> c. Berapa banyak packet berhasil yang berbasis murni TCP dan memiliki flag selain hanya [ACK]?

> _c. How many packets succeed that are pure TCP based and contain flags other than just [ACK] flag?_

**Answer:** `49`

- Filter expression

  `tcp && !http && !vnc && !ftp && !udp && !hipercontracer && !data && !telnet && !thrift && !sigcomp && !tcp.analysis.flags && !(tcp.flags.ack == 1  && tcp.flags.cwr == 0 && tcp.flags.syn == 0 && tcp.flags.fin == 0 && tcp.flags.push == 0 && tcp.flags.res == 0 && tcp.flags.reset == 0)`

- Explanation

  `Soal kali ini merupakan kondisi yang berbalik dengan soal sebelumnya. saya menggunakan ekspresi filter seperti di atas, yang bertujuan hanya menampilkan packet berbasis protokol tcp, dengan me-negasikan protokol berbasis lainnya. Selain itu kita dapat menggunakan command !tcp.analysis.flags supaya yang muncul hanyalah packet yang berhasil dan tidak error. Akan tetapi karena pada soal ini diminta packet yang memiliki flag SELAIN hanya [ACK] Saya membuat kondisi yang negasi atau kebalikan dari filter sebelumnya. Artinya, filter ini menolak packet yang hanya [ACK], sehingga yang muncul adalah packet yang memiliki flag lain selain hanya [ACK]. Bisa juga packet yang tidak mengandung [ACK] sama sekali tapi punya flag lainnya.`

  ![WhatsApp Image 2025-09-14 at 11 47 37_8e56cb19](https://github.com/user-attachments/assets/6ae0a8d3-7f00-4d5e-b527-8553588319a6)


- Output result

  <img width="2826" height="612" alt="image" src="https://github.com/user-attachments/assets/f16d2b39-629a-473d-9efa-22a687c4d7cd" />

  <br>
  <br>

## Task 3

- Flag

  `JARKOM25{W0w_Y0uU_h4V33e_d0n3_444_90od_j0bB_RZ543g0dl1k3iu1jvoxfrdvvmxzuafhton_48df19d1a377c3aaad4e55005d4a778c}`

> a. Pada port berapa client telnet terbuka?

> _a. In what port is the telnet client open?_

**Answer:** `54184`

- Filter expression

  `telnet`

- Explanation

  `Untuk soal ini saya menggunakan filter di atas supaya packet yang muncul berbasis telnet. Lalu port client yang terbuka dapat langsung terlihat di bagian kiri bawah, pada bagian dst port`

  ![WhatsApp Image 2025-09-14 at 11 57 14_9bd5f1af](https://github.com/user-attachments/assets/2365937d-438f-4d66-9444-82852ff68b9a)


- Output result

  ![WhatsApp Image 2025-09-12 at 21 20 26_b12a3610](https://github.com/user-attachments/assets/8cfce819-93ad-4caa-86a3-cd597d63c142)


  <br>
  <br>

> b. Berapa byte file response yang dikirim dari server?

> _b. How many bytes of the response files are sent from the server?_

**Answer:** `1449`

- Filter expression

  `telnet && ip.src == 172.16.16.102`

- Explanation

  `Pada soal ini saya menggunakan filter telnet yang bertujuan untuk menampilkan packet yang berbasis protocol telnet. Saya juga menambahkan ip.src == 172.16.16.102 yang merupakan IP source, hal ini dikarenakan soal meminta file response yang dikirim dari server, maka fokusnya adalah pada paket yang keluar dari server (IP source). Setelah menggunakan filter ini, byte file response dapat dilihat pada bagian Statistics -> Protocol Hierarchy dan jawaban dapat terlihat pada bagian end bytes protocol Telnet.`

  ![WhatsApp Image 2025-09-14 at 12 08 01_3ed545de](https://github.com/user-attachments/assets/ae684e28-9347-4668-8ea4-51764a0466fc)

- Output result

  ![WhatsApp Image 2025-09-12 at 21 20 26_b12a3610](https://github.com/user-attachments/assets/8cfce819-93ad-4caa-86a3-cd597d63c142)

  


  <br>
  <br>

> c. Apa username yang digunakan client telnet untuk berhubungan dengan server?

> _c. What telnet client's username is used to connect with the server?_

**Answer:** `jovyan`

- Filter expression

  `telnet`

- Explanation

  `Saya menggunakan filter telnet supaya packet yang muncul adalah yang berbasis protocol telnet. Lalu, saya klik kanan pada salah satu packet -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya, terlihat pada bagian last login bahwa username yang digunakan client adalah "jovyan".`

  ![WhatsApp Image 2025-09-14 at 12 21 46_9d157c26](https://github.com/user-attachments/assets/b9aec755-e938-4858-bd17-2a1acc26b30a)


- Output result

  ![WhatsApp Image 2025-09-12 at 21 20 26_b12a3610](https://github.com/user-attachments/assets/8cfce819-93ad-4caa-86a3-cd597d63c142)

  <br>
  <br>

> d. Apa password client telnet?

> _d. What is the telnet client's password?_

**Answer:** `123`

- Filter expression

  `telnet`

- Explanation

  `Sama seperti filter sebelumnya, saya menggunakan filter telnet supaya packet yang muncul adalah yang berbasis protocol telnet. Lalu, saya klik kanan pada salah satu packet -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya, terlihat pada bagian password bahwa password client adalah "123".`

  ![WhatsApp Image 2025-09-14 at 12 26 40_3644b808](https://github.com/user-attachments/assets/a71467e2-2825-423f-96b9-59c43fd563c5)


- Output result

  ![WhatsApp Image 2025-09-12 at 21 20 26_b12a3610](https://github.com/user-attachments/assets/8cfce819-93ad-4caa-86a3-cd597d63c142)

  <br>
  <br>

## Task 4

- Flag

  `JARKOM25{G04t__a4n4liz333er_X0O7HXH5UEOPJDFE2L5Sfr0g34n758wgfqwfk71r3ys0643420545_1a482f90b241a4f499cec9e30c504314}`

> a. Apa perintah pertama yang ditulis client pada koneksi telnet?

> _a. What is the first command that client wrote on telnet connection?_

**Answer:** `echo`

- Filter expression

  `telnet`

- Explanation

  `Saya menggunakan filter telnet supaya packet yang muncul adalah yang berbasis protocol telnet. Lalu, saya klik kanan pada salah satu packet -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya, terlihat pada bahwa client menjalankan perintah "echo".`

  ![WhatsApp Image 2025-09-14 at 14 50 28_97579ed7](https://github.com/user-attachments/assets/4adf2913-6819-4f69-85ce-e61178ceb65a)


- Output result

  ![WhatsApp Image 2025-09-13 at 12 48 25_a3825b97](https://github.com/user-attachments/assets/143a0c26-ceec-4d28-b570-ab117dc30cbc)


  <br>
  <br>

> b. Apa nama file .txt di server (ditulis bersama ekstensinya)?

> _b. What is the name of .txt file on the server (write with the extension)?_

**Answer:** `test.txt`

- Filter expression

  `telnet`

- Explanation

  `Saya menggunakan filter telnet supaya packet yang muncul adalah yang berbasis protocol telnet. Lalu, saya klik kanan pada salah satu packet -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya, scroll ke bawah sampai terlihat ada file yang bernama test.txt`

  ![WhatsApp Image 2025-09-14 at 14 54 56_65d7e189](https://github.com/user-attachments/assets/b0726fc0-3525-43d8-ba50-076bc74e416d)


- Output result

  ![WhatsApp Image 2025-09-13 at 12 48 25_a3825b97](https://github.com/user-attachments/assets/86ab8de5-7a41-491f-a299-d488050b3325)


  <br>
  <br>

> c. Apa kata pertama dari frasa yang dimasukkan client ke dalam file sebelumnya?

> _c. What is the first word that the client inserted into the previous file?_

**Answer:** `Jarkom`

- Filter expression

  `telnet`

- Explanation

  `Saya menggunakan filter telnet supaya packet yang muncul adalah yang berbasis protocol telnet. Lalu, saya klik kanan pada salah satu packet -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya, scroll ke bawah sampai terlihat ada frasa bertuliskan "Jarkom gampang". Karena pada soal hanya diminta kata pertama, maka jawaban yang diambil adalah "Jarkom".`

  ![WhatsApp Image 2025-09-14 at 15 05 42_b334f378](https://github.com/user-attachments/assets/112e7b14-0a00-4b38-a4b6-c873093418f3)


- Output result

  ![WhatsApp Image 2025-09-13 at 12 48 25_a3825b97](https://github.com/user-attachments/assets/cc15b105-2618-4f8f-930a-89ac7e8ac6cc)


  <br>
  <br>

## Task 5

- Flag

  `JARKOM25{n4il0ng_m1lk_dr4g000n_3EG30GP3LOVNBTBM1A43YH4URRXE4Bcr0cif2s9otnw4m0xg5wm2mpb438_11d8ca4ae31167c0711e3f4ee9dc3c57}`

> a. Berapa banyak packet berbasis HTTP yang terekam pada file pcapng?

> _a. How many HTTP packets are recorded in the pcapng file?_

**Answer:** `298`

- Filter expression

  `http`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi http supaya packet yang ditampilkan adalah packet yang berbasis HTTP. Setelah itu, jumlah banyaknya packet dapat terlihat di kanan bawah wireshark.`

  <img width="3840" height="2400" alt="image" src="https://github.com/user-attachments/assets/678619dc-f3ea-4c50-b3d1-9b92ba1c0237" />


- Output result

  ![WhatsApp Image 2025-09-13 at 13 26 52_130de1f5](https://github.com/user-attachments/assets/b12c9370-650e-4f5b-bd4d-f5eb36b0fecc)


  <br>
  <br>

> b. Ada berapa HTTP packet yang berupa response?

> _b. How many response HTTP packets are recorded in the traffic?_

**Answer:** `149`

- Filter expression

  `http.response`

- Explanation

  `Mirip seperti sebelumnya, tapi karena pada soal ini hanya diminta HTTP packet yang berupa response, saya menggunakan filter http.response, filter ini akan menampilkan packet berbasis protocol HTTP yang berupa response. Total banyak packet dapat dilihat di sebelah kanan bawah wireshark`

  ![WhatsApp Image 2025-09-14 at 15 21 39_fdff1964](https://github.com/user-attachments/assets/b417fc86-f917-43b7-af33-f762ab4684c6)


- Output result

  ![WhatsApp Image 2025-09-13 at 13 26 52_130de1f5](https://github.com/user-attachments/assets/b12c9370-650e-4f5b-bd4d-f5eb36b0fecc)

  <br>
  <br>

> c. Ada berapa paket berbasis HTTP yang berhasil?

> _c. How many HTTP packets that succeed?_

**Answer:** `296`

- Filter expression

  `http && !tcp.analysis.flags`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi http supaya packet yang ditampilkan adalah packet yang berbasis HTTP. Saya juga menambahkan ekspresi !tcp.analysis.flags yang bertujuan untuk menampilkan packet yang berhasil saja dan tidak error. Ekspresi yang serupa yang saya pakai di soal task nomor 2. Total banyaknya packet yang berhasil dapat dilihat di bagian kanan bawah pada wireshark.`

  ![WhatsApp Image 2025-09-14 at 15 26 48_29b419c9](https://github.com/user-attachments/assets/51fa468c-43c5-458c-bdf5-a0f790e9a1c1)


  

- Output result

  ![WhatsApp Image 2025-09-13 at 13 26 52_130de1f5](https://github.com/user-attachments/assets/b12c9370-650e-4f5b-bd4d-f5eb36b0fecc)

  <br>
  <br>

> d. Apa alamat IP dari client HTTP yang tersambung lokal dengan mesin lain?

> _d. What is the client HTTP IP Address in connection with other local machine?_

**Answer:** `172.16.16.101`

- Filter expression

  `http`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi http supaya packet yang ditampilkan adalah packet yang berbasis HTTP. Setelah itu pada traffic, dapat dilihat packet yang protocolnya adalah HTTP/JSON. IP dari client inilah yang tersambung lokal dengan mesin lain.`

  <img width="2345" height="455" alt="image" src="https://github.com/user-attachments/assets/13ad6f6a-6ad4-4579-a52b-795a7d32c56c" />


- Output result

  ![WhatsApp Image 2025-09-13 at 13 26 52_130de1f5](https://github.com/user-attachments/assets/b12c9370-650e-4f5b-bd4d-f5eb36b0fecc)

  <br>
  <br>

## Task 6

- Flag

  `JARKOM25{br0mb44rdin0u_Cr0ccc0c0c0cdi1l10l_9497711866awaesaf6x3ry02jxsh1n0buJHYAZFCXLUU8SPP_eb93e015737488400f9da3a66b265f12}`

> a. Apakah kamu menemukan fake flag? Tuliskan seluruhnya!

> _a. Did you find the fake flag? Write it whole!_

**Answer:** `FakeFlag{JarkomGampang}`

- Filter expression

  `http contains "flag"`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi http supaya packet yang ditampilkan adalah packet yang berbasis HTTP. Saya juga menambahkan contains "flag" yang berguna untuk menyaring packet berdasarkan keberadaan string "flag". Setelah itu, klik kanan pada packet -> Follow -> HTTP Stream untuk melihat isi packet. Di dalamnya, dapat dilihat "FakeFlag{JarkomGampang}".`

  <img width="1040" height="736" alt="image" src="https://github.com/user-attachments/assets/53b4bab2-b9fe-4717-a816-2a9914e3be97" />


- Output result

  ![WhatsApp Image 2025-09-13 at 13 35 17_92b5fcf2](https://github.com/user-attachments/assets/da5e1e54-5745-482b-b0cc-0eeaba1a73d7)


  <br>
  <br>

> b. Tuliskan username dan password yang tertulis! (format username:password)

> _b. Write the written username and password! (format username:password)_

**Answer:** `Rey:123 `

- Filter expression

  `http contains "pass"`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi http supaya packet yang ditampilkan adalah packet yang berbasis HTTP. Saya juga menambahkan contains "pass" yang berguna untuk menyaring packet berdasarkan keberadaan string "pass". Setelah itu, klik kanan pada packet -> Follow -> HTTP Stream untuk melihat isi packet. Di dalamnya, dapat dilihat username dan password yang tertulis.`

  <img width="1021" height="741" alt="image" src="https://github.com/user-attachments/assets/01b1bb0c-8c08-4623-9987-fdbe294efb94" />


- Output result

  ![WhatsApp Image 2025-09-13 at 13 35 17_92b5fcf2](https://github.com/user-attachments/assets/da5e1e54-5745-482b-b0cc-0eeaba1a73d7)

  <br>
  <br>

## Task 7

- Flag

  `JARKOM25{tr4l4lel0_tr1lil1_89sitc1ak6k3b0s0sPH9BK8O73LPTPNQ_73a58175590336df162102c491f55c82}`

> Apa nama gambar yang direquest oleh client? (tulis dengan ekstensinya)

> _What is the image that is being requested by the client? (write with its extension)_

**Answer:** `donalbebek.jpg`

- Filter expression

  `http contains "jpg"`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi http supaya packet yang ditampilkan adalah packet yang berbasis HTTP. Saya juga menambahkan contains "jpg" yang berguna untuk menyaring packet berdasarkan keberadaan string "jpg". Hal ini dikarenakan file gambar yang biasanya berekstensi "jpg".`
  
  <img width="2276" height="397" alt="image" src="https://github.com/user-attachments/assets/03201fde-9e71-459e-b41b-e6f9e45b183b" />

- Output result

  ![WhatsApp Image 2025-09-13 at 13 37 21_263aac89](https://github.com/user-attachments/assets/e72824d0-340a-4f6a-908a-919ab1132477)


  <br>
  <br>

## Task 8

- Flag

  `JARKOM25{y0u_4r3_s0_G00d_1n_F0r3nsic_RM7W47YA3ZPBRK5FJEG9K2GGPBWDYGx45y4n60gp1be2lmekziapved1taa7_1c4c2fe06f737271f00cda581f0ba35e}`

> a. Berapa banyak packet berbasis FTP yang terekam pada file pcapng? (with the data)

> _a. How many FTP packets are recorded in the pcapng file? (with the data)_

**Answer:** `81`

- Filter expression

  `ftp || ftp-data`

- Explanation

  `Saya menggunakan filter ftp untuk menampilkan packet yang berbasis protocol FTP. Saya juga menambahkan filter || ftp-data untuk menampilkan packet ftp yang berkhusus untuk transfer data, seperti yang diminta pada soal (with the data). Total banyaknya packet dapat dilihat di bagian kanan bawah pada wireshark.`

  ![WhatsApp Image 2025-09-14 at 19 17 15_6466b3a2](https://github.com/user-attachments/assets/8495344a-2d36-4378-8fd4-8596b342e409)

  

- Output result

  ![WhatsApp Image 2025-09-13 at 14 28 09_40b605a9](https://github.com/user-attachments/assets/20560d12-9858-46b3-a520-571c66e626e2)


  <br>
  <br>

> b. Apa username dan password client di koneksi FTP? (tulis dalam format username:password)

> _b. What is the client's username and password in FTP connection? (write in following format username:password)_

**Answer:** `rey:password123lingangu`

- Filter expression

  `ftp contains "pass"  || ftp contains "usr"`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi ftp supaya packet yang ditampilkan adalah packet yang berbasis protocol FTP. Saya juga menambahkan contains "pass" || ftp contains "usr" yang berguna untuk menyaring packet berdasarkan keberadaan string "pass" atau "usr". Setelah itu, klik kanan pada salah satu packet -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya, dapat dilihat username dan password yang tertulis.`

  <img width="1385" height="558" alt="image" src="https://github.com/user-attachments/assets/f957a98f-0c43-47b6-b6c2-47e53e1e329f" />


- Output result

  ![WhatsApp Image 2025-09-13 at 14 28 09_40b605a9](https://github.com/user-attachments/assets/20560d12-9858-46b3-a520-571c66e626e2)

  <br>
  <br>

> c. What is the client's command for showing server directory that was sent on request packet?

> _c. Apa command client untuk melihat direktori server yang dikirimkan dalam request packet?_

**Answer:** `LIST`

- Filter expression

  `ftp-data`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi di atas supaya packet yang ditampilkan berbasis protocol FTP khusus untuk transfer data. Dari data traffic yang muncul, klik kanan pada packet yang ada command "LIST" -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya dapat terlihat isi dari direktori server.`

  <img width="2156" height="499" alt="image" src="https://github.com/user-attachments/assets/dcd243b0-dce3-4615-b482-8ab7afb48ce4" />


- Output result

  ![WhatsApp Image 2025-09-13 at 14 28 09_40b605a9](https://github.com/user-attachments/assets/20560d12-9858-46b3-a520-571c66e626e2)

  <br>
  <br>

## Task 9

- Flag

  `JARKOM25{j4rk000000mmm_g4mpp4444n9999999_18102368018i41L4hqe9iap317b321k0ncol9VZ7Z12ARJJA0CL_c1e578bbec9bd242a973bb6e5cd29ab6}`

> a. Apa alamat IP dari FTP server?

> _a. What is the FTP server IP Address?_

**Answer:** `172.16.16.101`

- Filter expression

  `ftp`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi ftp supaya packet yang ditampilkan adalah packet yang berbasis protocol FTP. Lalu alamat IP dapat dilihat pada traffic server. Untuk packet yang bersifat response, maka IP server adalah IP source, tetapi apabila packet bersifat request, IP server adalah IP destination. Dalam konteks ini, alamat IP nya adalah 172.16.16.101`

  <img width="2236" height="712" alt="image" src="https://github.com/user-attachments/assets/f639b1b3-97e0-49b0-ac1d-36befe935037" />


  

- Output result

  <img width="2800" height="667" alt="image" src="https://github.com/user-attachments/assets/df94a266-59d8-4e1f-b9c7-5e76a649e766" />


  <br>
  <br>

> b. Berapa banyak file yang ada dalam direktori FTP server?

> _b. How many files are there inside the FTP server directory?_

**Answer:** `7`

- Filter expression

  `ftp-data`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi di atas supaya packet yang ditampilkan berbasis protocol FTP khusus untuk transfer data. Dari data traffic yang muncul, klik kanan pada packet yang ada command "LIST" -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya dapat terlihat isi dari direktori server. Ada 8 baris, yang baris paling atas adalah folder dan 7 lainnya adalah file.`

  <img width="1450" height="510" alt="image" src="https://github.com/user-attachments/assets/768957ee-6b62-446e-8c60-3a240740f6f2" />


- Output result

  <img width="2800" height="667" alt="image" src="https://github.com/user-attachments/assets/df94a266-59d8-4e1f-b9c7-5e76a649e766" />

  <br>
  <br>

> c. Apa nama dari file yang digunakan dalam page.html? (tulis lengkap namanya beserta ekstensinya dan dipisahkan dengan koma ',')

> _c. What are the filenames used in the page.html? (write the filebames with their extensions and separate them with comma ',')_

**Answer:** `pokijan.jpg,research_center.jpg`

- Filter expression

  `ftp-data`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi di atas supaya packet yang ditampilkan berbasis protocol FTP khusus untuk transfer data. Klik kanan pada packet yang ada page.html -> Follow -> TCP Stream untuk melihat isi packet. Di dalamnya dapat terlihat file yang digunakan dalam page.html.`

  <img width="1026" height="372" alt="image" src="https://github.com/user-attachments/assets/369de711-a3f9-4e70-9da3-279bd62bd484" />


  
- Output result

  <img width="2800" height="667" alt="image" src="https://github.com/user-attachments/assets/df94a266-59d8-4e1f-b9c7-5e76a649e766" />

  <br>
  <br>

## Task 10

- Flag

  `JARKOM25{f1nisssshs55s5s533s_l1n333ee333E3_13726299322910fhrueg27gh345215123123W2LE67HS7M9QWLH_f4205d430d55778716619b02428201b6}`

> a. Apa nama file yang mengandung string terencode?

> _a. What is the filename that contains encoded string?_

**Answer:** `secret.txt`

- Filter expression

  `ftp-data`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi di atas supaya packet yang ditampilkan berbasis protocol FTP khusus untuk transfer data. Karena soal menanyakan tentang string terencode, saya berspekulasi bahwa pasti string tersebut ada pada file yang berekstensi .txt, pada traffic, klik kanan pada packet yang ada file secret.txt -> Follow -> TCP Stream untuk melihat isi packet. Dapat terlihat di dalamnya ada string terencode.`

  <img width="2724" height="747" alt="image" src="https://github.com/user-attachments/assets/550fe337-6a72-413d-b68b-fc623fc03d39" />


- Output result

  ![WhatsApp Image 2025-09-13 at 14 48 08_f793aaed](https://github.com/user-attachments/assets/ee9c7e68-eaa5-4e6c-ab22-0dafb04c90e3)


  <br>
  <br>

> b. Apa nama file hasil copy file sebelumnya?

> _b. What is the filename of the previous file copy?_

**Answer:** `secret1.txt`

- Filter expression

  `ftp-data`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi di atas supaya packet yang ditampilkan berbasis protocol FTP khusus untuk transfer data. Dapat terlihat ada packet yang mengandung file secret.txt dan ada juga packet yang mengandung file secret1.txt. Ini sudah terlihat secara jelas, bahwa file secret1.txt adalah file hasil copy dari file secret.txt`

  <img width="2456" height="765" alt="image" src="https://github.com/user-attachments/assets/fa529260-1602-4a59-9666-7adbdc697dad" />


- Output result

  ![WhatsApp Image 2025-09-13 at 14 48 08_f793aaed](https://github.com/user-attachments/assets/ee9c7e68-eaa5-4e6c-ab22-0dafb04c90e3)

  <br>
  <br>

> c. What is the decoded string from the previous file?

> _c. Apa decoded string dari file tersebut?_

**Answer:** `Pada suatu hari Rey bertemu dengan Nailong the Milk Dragon. Ketika bertemu, Rey mengajarkan Nailong apa itu Jaringan Komputer. Nailong pun senang karena ternyata Jaringan Komputer itu gampang.`

- Filter expression

  `ftp-data`

- Explanation

  `Saya memfilterkannya menggunakan ekspresi di atas supaya packet yang ditampilkan berbasis protocol FTP khusus untuk transfer data. Dari soal sebelumnya, sudah diketahui bahwa file secret.txt yang mengandung string terencode. Klik kanan pada packet tersebut -> Follow -> TCP Stream untuk melihat isi packet. Copy stringnya, buka website https://dencode.com/string dan paste string pada tempat yang disediakan. Lihat pada bagian Base64, decoded stringnya ada pada bagian itu.`

  <img width="3618" height="1692" alt="image" src="https://github.com/user-attachments/assets/3ae3ff4a-6257-49eb-a6fd-18bbdcf93411" />


- Output result

  ![WhatsApp Image 2025-09-13 at 14 48 08_f793aaed](https://github.com/user-attachments/assets/ee9c7e68-eaa5-4e6c-ab22-0dafb04c90e3)

  <br>
  <br>

## Summary

Praktikum jarkom modul 1 Wireshark ini pada dasarnya bertujuan melatih kemampuan analisis lalu lintas data yang terjadi antara client dan server. Melalui penangkapan packet, saya belajar membedakan jenis protokol seperti HTTP, FTP, dan Telnet, serta menelusuri isi komunikasi untuk menemukan informasi penting seperti kredensial login, perintah yang dijalankan, hingga file yang ditransfer. Dari praktik ini, saya tidak hanya berlatih menggunakan filter dan fitur Follow Stream di Wireshark, tetapi juga mengasah keterampilan menghubungkan packets menjadi sebuah alur cerita yang utuh mengenai apa yang sedang berlangsung dalam komunikasi tersebut.

## Problems

Pada praktikum modul 1 ini masalah utama saya adalah ketidaktahuan saya dalam bagaimana cara mengakses soal menggunakan netcat. Saat saya bertanya tanya ke teman saya melalui chat pribadi tentang bagaimana cara mengakses soalnya, banyak yang menyarankan menggunakan wsl. Saya tidak pernah menginstall wsl sebelumnya, jadi pada saat itu juga saya install wsl. Proses penginstallan tidak berjalan mulus dan memakan waktu lama. Pada akhirnya, saya baru bisa mengakses soal jam 8 malam dan baru mulai mengerjakan di jam 8. Selain itu, saya sempat terkejut saat pertama kali melihat soalnya, hal ini dikarenakan saya yang belum familiar dengan CTF sebelumnya. Akan tetapi, saya dapat beradaptasi dengan cepat dan memahami alur cara pengerjaan praktikum.
