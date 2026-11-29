---
title: "Menyusuri Jaringan FTTH: dari OLT di STO sampai ONT di Ruang Tamu"
date: 2026-11-16 10:00:00 +0700
categories: [Telekomunikasi, Jaringan, Serat Optik]
tags: [fiber optic, fttx, ftth, jaringan akses, modul praktikum]
image:
  path: /assets/img/posts/sko-2/cover.png
  alt: "Ilustrasi jaringan FTTH dari sentral hingga rumah pelanggan"
toc: true
---

Kalau Modul 1 menjawab pertanyaan *"apa itu serat optik"*, Modul 2 membawa kita ke pertanyaan berikutnya: **bagaimana sehelai kaca setipis rambut bisa sampai ke ruang tamu kita?**

Jawabannya bukan satu kabel panjang dari kantor pusat ke rumah. FTTH adalah rantai beberapa segmen, dengan perangkat aktif di kedua ujung dan tumpukan perangkat pasif di antaranya. Artikel ini merangkum **Modul 2 Praktikum Sistem Komunikasi Optik**: teknologi FTTX, arsitektur FTTH, perangkat dari OLT sampai ONT, serta pembagian segmen feeder, distribusi, drop, dan indoor.

---

## 🗺️ FTTX: satu istilah, banyak titik akhir

Jaringan ke rumah-rumah hari ini masih banyak yang memakai **fixed wireline berbahan tembaga**. Masalahnya klasik: tembaga tidak bisa memberikan bandwidth setinggi serat optik. Karena itu, jaringan akses perlahan pindah ke fiber optic.

**FTTX (Fiber to the X)** adalah istilah payung untuk beberapa arsitektur, tergantung sampai mana serat optik menjangkau pelanggan.

| Arsitektur | Fiber berhenti di | Sisa jalur |
| :--- | :--- | :--- |
| **FTTH** | Rumah pelanggan | Semua optik |
| **FTTB** | Gedung | Tembaga di gedung |
| **FTTC** | Curb (±30 m) | Tembaga, 8–24 pelanggan |
| **FTTP** | — | Payung FTTB + FTTH |

FTTC berhenti di titik distribusi (*curb*) sekitar 100 kaki — kira-kira 30 meter — dari pelanggan.

Singkatnya: **FTTH** = *Fiber to the Home*, **FTTB** = *Fiber to the Building*, **FTTC** = *Fiber to the Curb*, dan **FTTP** = *Fiber to the Premises*.

Perhatikan bahwa **FTTP bukan arsitektur tersendiri**. Ia adalah nama generik yang mencakup FTTB dan FTTH sekaligus.

> Semakin dekat fiber ke pelanggan, semakin besar bandwidth yang bisa diberikan — tetapi semakin banyak pula titik terminasi dan semakin mahal instalasinya. FTTC adalah kompromi klasik; FTTH adalah target akhirnya.
{: .prompt-info }

---

## 🏗️ Satu rantai, empat segmen

FTTH didefinisikan sebagai arsitektur jaringan optik **mulai dari sentral office (STO) hingga perangkat pelanggan**. Sama seperti jaringan akses tembaga, di dalamnya ada segmen-segmen catuan.

![Rantai lengkap jaringan FTTH dari STO sampai perangkat pengguna](/assets/img/posts/sko-2/01-ftth-end-to-end.svg)
_Rantai OLT → FTM/ODF → ODC → ODP → OTP → roset → ONT, dengan empat segmen catuan kabel di antaranya._

| Segmen | Catuan | Jalur | Core |
| :--- | :--- | :--- | :--- |
| **A** | Feeder | STO → ODC | 48–264 |
| **B** | Distribusi | ODC → ODP | 6–24 |
| **C** | Drop | ODP → OTP | 1–4 |
| **D** | Indoor | OTP → ONT | 1–2 |

Selain kabel, ada dua jenis perangkat yang harus dibedakan sejak awal:

- **Perangkat aktif** — butuh listrik dan melakukan konversi optik ↔ elektrik. Contohnya **OLT** di STO dan **ONT/ONU** di rumah pelanggan.
- **Perangkat pasif** — bekerja murni dengan pemanduan cahaya, tanpa listrik. Contohnya **ODC, ODP, splitter, OTP, roset**, dan seluruh kabel.

Gabungan semua perangkat pasif di antara OLT dan ONT disebut **ODN (Optical Distribution Network)**. Inilah yang membuat PON (*Passive Optical Network*) relatif murah dirawat: tidak ada elektronik yang perlu diberi daya di tengah jalan.

> "Pasif" bukan berarti "tidak perlu dilindungi". Justru karena tidak punya elektronik, kerusakan pada ODC atau ODP hanya bisa diketahui lewat pengukuran — misalnya OTDR di Modul 5.
{: .prompt-warning }

---

## 🧠 OLT: titik akhir di sisi penyedia

**OLT (Optical Line Termination)** adalah titik akhir layanan jaringan optik pasif di sisi penyedia. Ia berdiri di STO dan menjadi pintu masuk antara jaringan PON dengan layanan yang dijual provider.

OLT punya tiga fungsi utama:

1. **Mengubah sinyal elektrik menjadi sinyal optik** sebelum dikirim ke serat.
2. **Melakukan multiplexing**, menggabungkan layanan data, video, dan voice ke dalam satu jaringan akses.
3. **Menyediakan slot PON**, tempat port-port pelanggan diterminasi.

![Fungsi OLT sebagai antarmuka antara penyedia layanan dan jaringan PON](/assets/img/posts/sko-2/02-olt.svg)
_OLT mengubah listrik menjadi cahaya, memultipleks layanan, lalu mendistribusikannya ke port PON. NMS memantau perangkat ini dari sisi manajemen._

OLT juga menyediakan interface antara PON dan penyedia layanan — data, video, maupun voice/telepon. Di praktikum, perangkat ini biasanya dihubungkan ke **NMS (Network Management System)** untuk melihat status port, pelanggan, dan alarm.

> Analoginya: OLT adalah **pusat sortir** di ujung jalan tol. Semua paket dari berbagai layanan masuk ke sana, diubah ke "bahasa cahaya", lalu dikirim ke jalur yang sudah ditentukan.
{: .prompt-tip }

---

## 🗄️ Segmen A: dari OLT ke ODC

Segmen feeder adalah bagian dengan kapasitas core paling besar. Di ujung STO, sinyal dari OLT harus diterminasi dan diatur sebelum masuk ke kabel outdoor.

### FTM, ODF, dan FTB — tiga nama yang sering tertukar

**FTM (Fiber Termination Management)** adalah perangkat untuk terminasi, interkoneksi, dan *cross connect* fisik kabel optik — baik dari *Outside Plant* (OSP) maupun dari perangkat aktif. FTM juga menjadi tempat monitoring dan pengukuran serat.

Di dalam FTM ada beberapa lapisan:

| Komponen | Tugas |
| :--- | :--- |
| **ODF / FMS** | Rak/shelf: pegangan kabel, splitter, peralihan outdoor ↔ indoor |
| **FTB** | Panel adapter SC/UPC, pigtail, dan cassette |
| **Splice room** | Cassette berisi splice tray dan protection sleeve |
| **Panel splitter** | Panel 19" untuk terminasi splitter |
| **Terminal pentanahan** | Terminasi grounding ODF/FTM |

Spesifikasi ODF yang disebut modul:

- Tinggi rata-rata **2,2 m**.
- Mempunyai dudukan untuk FTB.
- Kapasitas minimum **7 fiber terminal box**.
- Kapasitas tiap FTB maksimal **144 port**.

FTB harus dilengkapi **pigtail** dan **cassette**, yaitu tempat terminasi *protection sleeve*. Splice room-nya harus punya **splice tray** untuk mengamankan sambungan fiber. Kalau ODF dilengkapi splitter, splitter harus sesuai **STEL L-050-2008 Versi 1** dan diterminasi di panel 19" khusus. Kalau tidak, harus tetap ada *splitter room* setara FTB.

![Hierarki FTM: rak ODF, panel FTB, cassette splice, splitter, dan grounding](/assets/img/posts/sko-2/03-ftm-odf.svg)
_Dari rak ODF turun ke panel FTB, lalu ke cassette splice dan panel splitter. Di sinilah kabel outdoor resmi berubah menjadi kabel indoor._

> Kesalahan umum: menyebut ODF dan FTM sebagai dua perangkat yang setara. Dalam modul ini, **ODF/FMS adalah bagian dari FTM** — FTM adalah payungnya.
{: .prompt-warning }

### Kabel feeder

Kabel feeder menyalurkan sinyal optik hasil konversi OLT. Tipe yang dipakai adalah **single mode G.652.D loose tube**, dengan kapasitas tergantung metode instalasi:

| Metode | Kapasitas |
| :--- | :--- |
| Kabel duct | 48–264 core |
| Kabel aerial | 48–96 core |
| Kabel duct keluar dari STO | minimal 144 core |

Ada dua cara pemasangan duct:

- **Duct konvensional** — kabel ditarik ke dalam pelindung duct dan pipa HDPE.
- **Micro duct** — kabel didorong dengan tekanan udara (*air blow system*). Ukuran yang dipakai untuk feeder adalah **10/8 mm** dan **12/10 mm**, dengan potongan hingga **7 way** (tube).

![Tiga opsi instalasi kabel feeder: duct konvensional, micro duct, dan aerial](/assets/img/posts/sko-2/04-kabel-feeder.svg)
_Kapasitas feeder ditentukan oleh metode instalasi. Semakin besar kebutuhan pelanggan di hilir, semakin besar pula core yang harus disiapkan di feeder._

### ODC: tempat feeder dipecah

**ODC (Optical Distribution Cabinet)** adalah perangkat pasif yang dipasang di luar STO (*outdoor*), atau di dalam ruangan/MDF (*indoor*). Fungsinya:

1. Titik terminasi ujung kabel feeder dan pangkal kabel distribusi.
2. Titik distribusi dari kapasitas besar (feeder) menjadi beberapa kabel kecil (distribusi).
3. Tempat splitter.
4. Tempat penyambungan.

![ODC memecah satu feeder besar menjadi beberapa kabel distribusi](/assets/img/posts/sko-2/05-odc.svg)
_Satu feeder masuk, beberapa distribusi keluar. Di dalamnya ada ruang splice dan ruang splitter._

Di sinilah "pohon" jaringan mulai bercabang. Satu kabel feeder dengan ratusan core tidak langsung menuju rumah; ia dipecah menjadi beberapa kabel distribusi berkapasitas 6–24 core.

---

## 🌳 Segmen B: dari ODC ke ODP

### Kabel distribusi

Kabel distribusi meneruskan sinyal dari ODC ke ODP. Tipe dan metode instalasinya sama dengan feeder — **single mode G.652.D** — hanya kapasitasnya lebih kecil, sekitar **6–24 core**:

| Metode | Kapasitas |
| :--- | :--- |
| Duct konvensional / HDPE | 12–24 core |
| Micro duct | 2–24 core |
| Aerial | 12–24 core |

Duct konvensional memakai 6 atau 24 tube; aerial memakai 6 tube untuk 12 core dan 12 tube untuk 24 core.

### ODP: titik distribusi terakhir sebelum rumah

**ODP (Optical Distribution Point)** juga perangkat pasif, dipasang *outdoor* atau *indoor*. Fungsinya:

1. Titik terminasi kabel distribusi dan pangkal kabel penanggal (*drop*).
2. Titik distribusi menjadi beberapa saluran drop.
3. Tempat splitter.
4. Tempat penyambungan.

Karena itu ODP harus punya **ruang splicing**, **ruang splitter**, dan sistem pertahanan. Kapasitasnya bervariasi: **8, 12, 16, 24, atau 48 port**.

Berdasarkan pemasangannya, ODP dibagi tiga tipe:

- **Wall / on pole** — dipasang di dinding atau di atas tiang.
- **Pedestal** — dipasang di permukaan tanah, untuk drop bawah tanah dengan pelindung pipa.
- **Closure** — paling fleksibel; bisa di bawah tanah maupun di atas tiang.

Splitter yang dipakai di ODP umumnya **1:8** atau **1:16**.

![ODP dengan splitter 1:8 dan delapan port drop](/assets/img/posts/sko-2/06-odp.svg)
_Satu kabel distribusi masuk, delapan pelanggan keluar. Rasio splitter inilah yang menentukan berapa rumah dilayani satu port distribusi._

> Splitter membagi cahaya, jadi setiap pelanggan menerima daya yang lebih kecil. Apakah daya itu masih cukup sampai ONT dihitung di **Modul 4: Power Link Budget**.
{: .prompt-info }

---

## 🧵 Segmen C: dari ODP ke rumah

### Kabel drop

Kabel drop meneruskan sinyal dari ODP ke ONT/ONU. Tipe yang dipakai adalah **G.657**, bukan G.652.D. Alasannya praktis: jalur drop di lapangan banyak belokan, jadi dibutuhkan kabel yang **tahan bending**.

Kapasitas kabel drop umumnya **1, 2, atau 4 core**. Berdasarkan tempat instalasinya:

1. Kabel drop dengan pelindung pipa **HH/Pit**.
2. Kabel drop **ABF (Air Blow Fiber)** dengan micro duct.
3. Kabel drop **aerial** dengan penggantung.

Konfigurasi kabel drop yang perlu diingat:

- Terminasi di ODP maupun OTP/roset bisa memakai **fusion connector** atau **fast connector**.
- Kabel drop aerial — 1 atau 2 core — memakai *barrier* atau penguat kabel dengan **messenger** di tengahnya.
- Kedalaman galian minimal **40 cm**, tetap memperhatikan regulasi setempat.
- Sistem micro duct **tidak disarankan** untuk drop.
- Sediakan core cadangan: **2 core** untuk distribusi 12 core, **4 core** untuk distribusi 24 core.

![Tiga jalur kabel drop dan terminasi di OTP](/assets/img/posts/sko-2/07-kabel-drop-otp.svg)
_Drop bisa lewat udara, duct, atau micro duct ABF. Di ujungnya, OTP menjadi titik tambat sekaligus peralihan dari kabel outdoor ke indoor._

### Anchoring optic

**Anchoring optic** adalah alat bantu untuk mengunci kabel pada bagian baja-nya. Biasanya dipakai pada terminasi dari ODC ke ODP, dan dipasang di tiang-tiang. Fungsinya sederhana tetapi krusial: menahan beban mekanis agar kabel tidak menggantung dan menarik titik sambungan.

### OTP: titik peralihan di dinding rumah

**OTP (Optical Terminal Premises)** berkapasitas **1, 2, atau 4 port**. Perangkat pasif ini dipasang di rumah pelanggan dan berfungsi sebagai:

1. Titik terminasi atau titik tambat akhir kabel drop.
2. Tempat sambungan core optik, sekaligus peralihan dari kabel outdoor ke kabel indoor.

Kalau pemasangan OTP tidak memungkinkan, kabel drop boleh ditarik langsung dari ODP ke roset.

---

## 🏠 Segmen D: di dalam rumah

### Kabel indoor

Kabel indoor meneruskan gelombang cahaya dari OTP ke roset/ONT. Tipenya juga **G.657 A/B**, karena jalur di dalam rumah penuh tikungan dan lekukan. Jumlah core yang dipakai biasanya hanya **1 atau 2 core**.

Ada lima cara instalasi:

1. Diklem di dinding bagian sudut antara plafon dan dinding.
2. Di atas plafon, dilindungi pipa PVC ukuran 20 mm.
3. Di dalam pipa conduit yang sudah disediakan saat pembangunan.
4. Memakai micro duct untuk kabel **Air Blown Fiber (ABF)**.
5. Di atas cable tray yang dilindungi pipa PVC 20 mm atau micro duct khusus building/HRB.

Poin 1 dan 2 umumnya untuk rumah/gedung yang sudah jadi. Poin 3 untuk yang masih dalam tahap pembangunan. Poin 4 dan 5 bisa dipakai untuk keduanya.

### Roset

**Roset** adalah perangkat pasif di dalam rumah yang menjadi titik terminasi akhir kabel fiber optik. Kapasitasnya biasanya **1 atau 2 port**.

Pengaturan di segmen pelanggan:

- Kabel drop dari ODP ke OTP dipasang di dinding luar rumah.
- Terminasi kabel drop dengan OTP dilakukan dengan **splicing**.
- Kabel drop bisa berupa aerial atau duct.
- Dari OTP ke roset memakai kabel indoor; terminasi di OTP dan roset juga dengan splicing.
- Kalau OTP tidak memungkinkan, drop ditarik langsung dari ODP ke roset.
- Dari roset ke ONT memakai **patchcord**.
- Roset bisa ditempatkan di dinding maupun di meja.

### ONT / ONU: ujung rantai

**ONU (Optical Network Unit)** dan **ONT (Optical Network Terminal)** adalah perangkat aktif (opto-elektrik) di sisi pelanggan. Di praktikum, kedua istilah ini sering dipakai bergantian. Fungsinya:

1. Mengubah sinyal optik menjadi sinyal elektrik.
2. Melakukan demultiplexing keluaran.
3. Menyediakan layanan telepon (voice), data/internet, dan ATV/IPTV.

![Instalasi indoor, roset, dan ONT di rumah pelanggan](/assets/img/posts/sko-2/08-indoor-roset-ont.svg)
_Dari OTP, kabel indoor masuk ke roset, lalu patchcord menuju ONT. ONT mengubah cahaya kembali menjadi listrik dan memecahnya menjadi layanan voice, data, dan IPTV._

> ONT tetap butuh adaptor listrik. Saat listrik rumah mati, sinyal optik masih datang, tetapi layanan ikut mati karena ONT tidak berdaya.
{: .prompt-warning }

---

## 🧰 Perangkat praktikum: siapa bekerja di mana

Daftar alat dan bahan Modul 2 sebenarnya adalah peta rantai yang baru saja kita susuri. Berikut padanannya:

| Perangkat / bahan | Posisi | Fungsi |
| :--- | :--- | :--- |
| **OLT** | STO | Elektrik → optik, multiplexing, slot PON |
| **NMS** | Manajemen | Memantau OLT |
| **ODN** | OLT–ONT | Payung jaringan pasif |
| **ODC** | A/B | Terminasi, splitter, splicing |
| **ODP** | B/C | Splitter dan port drop |
| **ONT / ONU** | D | Optik → elektrik, demux layanan |
| **Kabel feeder** | A | OLT → ODC |
| **Kabel distribusi** | B | ODC → ODP |
| **Kabel drop** | C | ODP → OTP/roset |
| **Anchoring optic** | C | Kunci kabel di tiang |
| **Roset** | D | Terminasi kabel indoor |
| **Splitter 1:2** | Latihan | Bagi sinyal jadi dua |
| **Splitter 1:8** | ODP | Bagi port jadi delapan |
| **Adapter LC** | ODF/ODP | Sambung konektor LC |
| **Patchcord SC–SC** | ODF/OTP | SC ke SC |
| **Patchcord SC–FC** | Alat ukur | SC ke FC |

> Splitter 1:2 di daftar alat biasanya dipakai untuk latihan atau demonstrasi, sedangkan 1:8 mewakili kondisi ODP sebenarnya.
{: .prompt-tip }

---

## 📌 Ringkasan

- **FTTX** adalah istilah payung; **FTTH** mendistribusikan fiber sampai rumah, **FTTB** sampai gedung, **FTTC** sampai curb, dan **FTTP** mencakup FTTB + FTTH.
- Jaringan FTTH dibagi menjadi **empat segmen**: feeder (A), distribusi (B), drop (C), dan indoor (D).
- **OLT** adalah perangkat aktif di STO; **ONT/ONU** adalah perangkat aktif di rumah. Sisanya — ODC, ODP, splitter, OTP, roset — adalah perangkat pasif.
- **FTM** adalah payung terminasi di STO; **ODF/FMS** adalah raknya, **FTB** adalah panelnya, dan **splice room** menyimpan sambungan.
- Kabel **feeder** memakai G.652.D dengan 48–264 core; kabel **distribusi** 6–24 core; kabel **drop** dan **indoor** memakai G.657 karena banyak belokan.
- **ODC** memecah feeder menjadi distribusi; **ODP** memecah distribusi menjadi drop lewat splitter 1:8 atau 1:16.
- Di rumah, rantainya adalah **OTP → kabel indoor → roset → patchcord → ONT → perangkat pengguna**.

---

## 🔭 Kaitan ke modul berikutnya

Modul 2 memberi kita peta dan nama setiap perangkat. Modul berikutnya mulai bekerja dengan tangan:

- **Modul 3** masuk ke *splicing* — menyambung core dengan fusion splicer, memakai kode warna yang sudah dipelajari di Modul 1.
- **Modul 4** menghitung *power link budget*: setelah dipecah splitter dan melewati banyak konektor, apakah cahaya masih cukup sampai ONT?
- **Modul 5** membahas ODP closure serta pengukuran dengan OTDR dan OPM.
- **Modul 7 dan 8** memakai semua ini untuk merancang FTTH dengan OptiSystem dan Google Earth.

Kalau ada satu kalimat yang ingin saya ingat dari modul ini, itu adalah: **FTTH bukan satu kabel, melainkan satu rantai — dan kekuatan rantai ditentukan oleh titik terlemahnya.**

---

### Referensi

1. Tim Praktikum Sistem Komunikasi Optik. *Modul Praktikum Sistem Komunikasi Optik 2024 — Modul 2: Pengenalan Teknologi FTTX*. Telkom University, 2024.
2. STEL L-050-2008 Versi 1 — *Spesifikasi Telekomunikasi Splitter*.
3. ITU-T G.652 — *Characteristics of a single-mode optical fibre and cable*.
4. ITU-T G.657 — *Characteristics of a bending-loss insensitive single-mode optical fibre and cable for the access network*.
