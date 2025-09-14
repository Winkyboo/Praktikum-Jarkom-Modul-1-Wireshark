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

  `Tidak menggunakan filter apapun`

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

  `Tidak menggunakan filter apapun/`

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

  `put your flag here`

> a. Apa perintah pertama yang ditulis client pada koneksi telnet?

> _a. What is the first command that client wrote on telnet connection?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> b. Apa nama file .txt di server (ditulis bersama ekstensinya)?

> _b. What is the name of .txt file on the server (write with the extension)?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> c. Apa kata pertama dari frasa yang dimasukkan client ke dalam file sebelumnya?

> _c. What is the first word that the client inserted into the previous file?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

## Task 5

- Flag

  `put your flag here`

> a. Berapa banyak packet berbasis HTTP yang terekam pada file pcapng?

> _a. How many HTTP packets are recorded in the pcapng file?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> b. Ada berapa HTTP packet yang berupa response?

> _b. How many response HTTP packets are recorded in the traffic?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> c. Ada berapa paket berbasis HTTP yang berhasil?

> _c. How many HTTP packets that succeed?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> d. Apa alamat IP dari client HTTP yang tersambung lokal dengan mesin lain?

> _d. What is the client HTTP IP Address in connection with other local machine?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

## Task 6

- Flag

  `put your flag here`

> a. Apakah kamu menemukan fake flag? Tuliskan seluruhnya!

> _a. Did you find the fake flag? Write it whole!_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> b. Tuliskan username dan password yang tertulis! (format username:password)

> _b. Write the written username and password! (format username:password)_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

## Task 7

- Flag

  `put your flag here`

> Apa nama gambar yang direquest oleh client? (tulis dengan ekstensinya)

> _What is the image that is being requested by the client? (write with its extension)_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

## Task 8

- Flag

  `put your flag here`

> a. Berapa banyak packet berbasis FTP yang terekam pada file pcapng? (with the data)

> _a. How many FTP packets are recorded in the pcapng file? (with the data)_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> b. Apa username dan password client di koneksi FTP? (tulis dalam format username:password)

> _b. What is the client's username and password in FTP connection? (write in following format username:password)_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> c. What is the client's command for showing server directory that was sent on request packet?

> _c. Apa command client untuk melihat direktori server yang dikirimkan dalam request packet?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

## Task 9

- Flag

  `put your flag here`

> a. Apa alamat IP dari FTP server?

> _a. What is the FTP server IP Address?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> b. Berapa banyak file yang ada dalam direktori FTP server?

> _b. How many files are there inside the FTP server directory?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> c. Apa nama dari file yang digunakan dalam page.html? (tulis lengkap namanya beserta ekstensinya dan dipisahkan dengan koma ',')

> _c. What are the filenames used in the page.html? (write the filebames with their extensions and separate them with comma ',')_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

## Task 10

- Flag

  `put your flag here`

> a. Apa nama file yang mengandung string terencode?

> _a. What is the filename that contains encoded string?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> b. Apa nama file hasil copy file sebelumnya?

> _b. What is the filename of the previous file copy?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

> c. What is the decoded string from the previous file?

> _c. Apa decoded string dari file tersebut?_

**Answer:** `put your answer here`

- Filter expression

  `put your filter here (if any)`

- Explanation

  `put your explanation here`

- Output result

  `put your output result here`

  <br>
  <br>

## Summary

## Problems
