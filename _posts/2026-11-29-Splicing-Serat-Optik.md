---
title: "Menyambung Cahaya: Splicing Serat Optik dari Strip sampai Arc"
date: 2026-11-29 10:00:00 +0700
categories: [Telekomunikasi, Jaringan, Serat Optik]
tags: [fiber optic, splicing, fusion splicer, mechanical splice, modul praktikum]
image:
  path: /assets/img/posts/sko-3/cover.png
  alt: "Ilustrasi splicing serat optik: dua ujung serat dilebur busur listrik"
toc: true
---

Modul 1 menjelaskan kenapa cahaya bisa "terkurung" di dalam kaca. Modul 2 memetakan rantai perangkat dari OLT sampai ONT. Sekarang ada satu masalah yang tidak bisa dihindari: **kabel optik tidak tumbuh sepanjang puluhan kilometer**.

Di titik mana pun dua potong serat harus bertemu, cahaya harus berpindah dari satu inti ke inti berikutnya **tanpa kehilangan banyak daya**. Di situlah *splicing* bekerja — dan di situlah keterampilan tangan teknisi benar-benar diuji.

Artikel ini merangkum **Modul 3 Praktikum Sistem Komunikasi Optik**: prinsip penyambungan, tiga jenis sambungan, cara kerja mechanical dan fusion splicer, kesalahan yang paling sering terjadi, sampai prosedur praktikum langkah demi langkah.

---

## 🎯 Kenapa serat harus disambung?

Ada tiga alasan yang disebut modul, dan ketiganya bertemu di satu kata: **keterbatasan**.

1. **Panjang fiber terbatas.** Satu drum kabel tidak cukup untuk menyeberangi kota, jadi kabel harus disambung di tengah jalan.
2. **Fiber harus bertemu coupler atau splitter.** Di ODC dan ODP, satu core dibagi menjadi banyak core — dan pembagian itu menuntut sambungan fisik.
3. **Fiber harus masuk ke transmitter dan receiver.** Ujung jaringan selalu berakhir di perangkat, dan perangkat butuh titik sambung.

Tujuan penyambungan sederhana: **membuat cahaya merambat dari satu fiber ke fiber berikutnya dengan loss sekecil mungkin**. Setiap sambungan yang buruk menambah redaman, dan redaman itu menumpuk sepanjang jalur — sampai di ONT, daya yang tersisa mungkin sudah tidak cukup.

> Sambungan yang buruk tidak selalu langsung terlihat. Layanan bisa tetap hidup, tetapi *margin* daya menipis. Ketika satu splitter ditambahkan atau satu konektor kotor, layanan baru mulai gagal — dan penyebabnya ada di sambungan yang dibuat bertahun-tahun lalu.
{: .prompt-warning }

---

## ✂️ Tiga kata yang menentukan segalanya: strip, clean, cleave

Modul menyebutnya sebagai tiga kunci keberhasilan — baik untuk *splicing* maupun untuk pemasangan konektor. Urutannya tidak boleh dibolak-balik.

![Tiga tahap persiapan serat: strip, clean, dan cleave](/assets/img/posts/sko-3/01-strip-clean-cleave.svg)
_Strip melepas lapisan pelindung, clean menghilangkan debu, cleave memotong siku. Ketiganya dilakukan sebelum serat menyentuh splicer._

### Strip — mengupas tanpa melukai

*Stripping* adalah proses melepas lapisan *coating* dan lapisan pelindung lain sampai tersisa **core dan cladding** saja. Alatnya *fiber stripper*, dan yang penting: **ukuran (diameter) pengelupasan berbeda-beda** sesuai jenis serat.

Pengupasan harus tepat. Kalau terlalu dalam, cladding tergores — dan goresan sekecil apa pun di batas core–cladding akan membocorkan cahaya, persis seperti yang dibahas di Modul 1. Modul juga menyebut alternatif bahan kimia (*paint stripper*) atau mekanik dengan *wire stripper* kualitas tinggi, tetapi prinsipnya tetap: coating habis, cladding utuh.

### Clean — musuh yang tidak terlihat

*Cleaning* adalah langkah yang paling sering diremehkan, padahal modul menyebutnya **sangat penting**, baik untuk penyambungan, pemasangan konektor, maupun pengujian jaringan. Tujuannya satu: memastikan cahaya benar-benar bisa merambat secara efektif.

Debu, sisa jeli, atau minyak dari jari akan mengubah arah cahaya di titik sambung. Setelah dibersihkan dengan alkohol, serat tidak boleh disentuh lagi dengan tangan kosong.

### Cleave — memotong, bukan mematahkan

*Cleaving* adalah proses memotong serat agar diperoleh **permukaan yang rata**, biasanya dengan *fiber cleaver*. Tujuannya menghindari **hamburan cahaya berlebihan** saat cahaya melewati sambungan.

Potongan yang sempurna ditandai penampang melintang yang **tegak lurus** terhadap sumbu serat — atau, saat dilihat di mikroskop, tampak sebagai bayangan **bulan penuh** (*full moon*). Potongan miring atau berserabut akan menyisakan celah udara, dan celah udara adalah sumber pantulan.

> Analoginya: menyambung dua selang air. Kalau ujungnya dipotong rapi dan rapat, air mengalir tanpa hambatan. Kalau ujungnya penyok atau ada celah, air tetap mengalir — tetapi sebagian bocor ke samping.
{: .prompt-tip }

---

## 🔗 Tiga derajat kepermanenan

Berdasarkan sifatnya, penyambungan serat optik dibagi menjadi tiga. Perbedaannya bukan sekadar alat, tetapi **seberapa besar loss yang bisa ditoleransi** dan **apakah sambungan itu boleh dibongkar**.

![Tiga jenis sambungan serat optik dan posisinya pada skala loss](/assets/img/posts/sko-3/02-jenis-penyambungan.svg)
_Dari kiri ke kanan: sambungan permanen, semi-permanen, dan tak permanen. Semakin mudah dibongkar, semakin besar loss yang harus dibayar._

| Jenis | Teknik | Sifat | Loss |
| :--- | :--- | :--- | :--- |
| **Permanen** | Fusion splicer | Tidak dapat dibongkar | Terkecil |
| **Semi-permanen** | Mechanical splicer | Disatukan bahan ber-indeks bias matching | Menengah |
| **Tak permanen** | Konektor | Mudah dilepas dan dipasang lagi | Terbesar |

**Sambungan permanen** menyambungkan dua serat secara permanen — tidak dapat dibongkar kembali — dan punya **nilai redaman terkecil** di antara ketiganya. Tekniknya *fusion splicer*.

**Sambungan semi-permanen** menyatukan ujung serat dengan bahan yang **indeks biasnya matching** dengan indeks bias serat. Tujuannya mengurangi loss akibat pantulan di bagian sambungan. Tekniknya *mechanical splicer*.

**Sambungan tak permanen** umumnya dipakai untuk menghubungkan serat dengan **perangkat optik**, agar mudah dilepas dan dipasang lagi. Alatnya konektor.

> Perhatikan logikanya: setiap kali Anda ingin kemudahan bongkar-pasang, Anda membayar dengan loss. Karena itu jalur yang jarang disentuh — feeder dan distribusi — disambung permanen, sementara jalur yang sering diubah — di panel dan di rumah pelanggan — memakai konektor.
{: .prompt-info }

---

## 🧩 Mechanical splicing: menyambung dengan gel, bukan panas

Mechanical splice menyatukan dua ujung serat di dalam sebuah badan kecil yang sudah berisi **gel dengan indeks bias sama atau serupa dengan serat**. Gel itulah yang mengurangi pantulan di titik pertemuan.

Kelebihan utamanya praktis: prosesnya **relatif bisa dilakukan di lingkungan kotor**, sehingga lebih mudah dibanding fusion splicing, dan bisa dikerjakan di dalam maupun di luar ruangan.

![Penampang mechanical splice: dua serat bertemu di dalam V-groove berisi gel indeks bias matching](/assets/img/posts/sko-3/03-mechanical-splice.svg)
_Dua ujung serat ditekan ke V-groove, bertemu di tengah, dan gel mengisi celah di antaranya. Tutup/clamp menahan semuanya tetap sejajar._

Kelebihan dan kekurangannya disebut eksplisit di modul:

- **Kelebihan** — tidak membutuhkan pasokan listrik; penyambungan dapat dilakukan berulang-ulang.
- **Kekurangan** — loss relatif besar; efisiensi daya rendah.

Dua kekurangan itu saling berkaitan. Loss yang lebih besar berarti daya yang sampai ke penerima lebih kecil, sehingga *power budget* di Modul 4 harus menyisakan margin lebih banyak.

---

## ⚡ Fusion splicing: melebur, bukan merekatkan

Fusion splicer bekerja dengan cara yang sama sekali berbeda: **meleburkan ujung-ujung serat** sampai keduanya menyatu secara fisik.

Sumber panasnya adalah **busur listrik** (*arc*) dari dua elektroda yang dialiri listrik sehingga melepaskan elektron. Panas yang ditimbulkan cukup tinggi untuk menyatukan kedua ujung serat dalam waktu singkat. Hasilnya adalah sambungan dengan **loss terkecil — umumnya kurang dari 0,03 dB**.

![Bagian-bagian fusion splicer: layar, elektroda, V-groove, wind protector, dan heater sleeve](/assets/img/posts/sko-3/04-fusion-splicer.svg)
_Layar menampilkan dua ujung serat dan estimasi loss. Elektroda melebur di tengah, sementara heater di samping menyusutkan protection sleeve setelah sambungan jadi._

Perangkat ini dikendalikan komputer yang sekaligus **menganalisa hasilnya**. Serat ditangani oleh **mikroposisi untuk alignment dimensi X, Y, dan Z** — tiga sumbu yang harus sejajar sebelum peleburan boleh dimulai.

Setelah peleburan, serat belum selesai. Sambungan harus dilindungi dengan **protection sleeve** yang dipanaskan di **heater** hingga menyusut dan menempel. Tanpa sleeve, sambungan yang sudah bagus secara optik tetap rapuh secara mekanis.

> Angka 0,03 dB terlihat sangat kecil — dan memang kecil. Tetapi dalam satu jalur FTTH bisa ada belasan sambungan. Sepuluh sambungan @0,03 dB masih di bawah 0,3 dB; sepuluh sambungan @0,3 dB sudah menghabiskan 3 dB, atau separuh daya.
{: .prompt-warning }

---

## 🧠 Bagaimana splicer "melihat" inti serat

Bagian paling menarik dari modul ini adalah penjelasan prinsip kerjanya. Splicer tidak "meraba" posisi inti — ia **memotretnya**.

![Prinsip optik fusion splicer: cahaya terkolimasi, cermin, dan dua kamera](/assets/img/posts/sko-3/05-prinsip-fusion.svg)
_Cahaya terkolimasi dipantulkan cermin, melewati serat, lalu ditangkap kamera. Karena indeks bias berbeda, selubung tampak gelap dan inti tampak terang._

Alurnya:

1. **Cahaya terkolimasi** dipantulkan oleh cermin dan melewati serat.
2. Cahaya yang melewati serat **ditangkap kamera video**.
3. Kamera terhubung ke layar monitor dan ke komputer yang **menganalisa citra**.
4. Karena cahaya dibiaskan oleh indeks bias serat yang berbeda, **selubung tampak gelap dan intinya tampak terang**.
5. Komputer menganalisa citra itu untuk menentukan **garis tengah inti**.

Setelah garis tengah diketahui, komputer **menggerakkan serat untuk alignment**. Kamera bergerak menganalisa serat pada **dua bidang tegak lurus** — inilah asal sumbu X dan Y. Begitu serat sejajar, komputer **mengestimasi loss splice**.

Di titik ini ada keputusan: kalau estimasi **tidak acceptable**, serat dibersihkan atau dipotong lagi. Kalau estimasi masih dalam batas limit, **peleburan dimulai**. Setelah selesai, alignment inti **diperiksa ulang**.

> Inilah bedanya fusion splicer modern dengan alat manual: ia memberi Anda kesempatan untuk membatalkan sebelum sambungan jadi. Estimasi loss di layar bukan hiasan — itu gerbang kualitas.
{: .prompt-tip }

---

## ⚠️ Empat kesalahan yang paling sering terjadi

Modul menyusun tabel kesalahan penyambungan berdasarkan **gejala visual** yang tampak di layar splicer. Empat bentuknya:

![Empat kesalahan sambungan: bubble, thin, fat, dan pemisahan](/assets/img/posts/sko-3/06-kesalahan-splicing.svg)
_Bentuk sambungan di layar memberi petunjuk penyebabnya. Bubble berarti ada rongga, thin berarti menyempit, fat berarti menggembung, pemisahan berarti ada celah._

| Kesalahan | Penyebab | Cara mengatasi |
| :--- | :--- | :--- |
| **Bubble** | Ujung potongan jelek; ujung serat kotor oleh debu; waktu *prefuse* pendek (hanya pada MM) | Siapkan potongan serat baru; setel waktu prefuse |
| **Thin** | Fungsi *TAPER* menyala; kondisi ujung serat rusak (mengecil); daya *ARC* terlalu tinggi | Matikan fungsi TAPER; gunakan fungsi *STUFF CHECK*; kurangi daya ARC bila mode otomatis dimatikan |
| **Fat** | Kondisi ujung serat jelek yang rusak (membesar) | Gunakan fungsi *STUFF CHECK* untuk mengetahui kondisi serat |
| **Pemisahan** | Kondisi ujung serat jelek yang rusak (mengecil); daya arc besar; waktu prefuse lama | Lakukan perintah *STUFF CHECK*; kurangi daya arc bila mode auto tidak dipakai; atur waktu prefuse |

Perhatikan polanya: **tiga dari empat kesalahan berakar pada ujung serat yang buruk**. Itu bukan kebetulan — ia kembali ke *strip, clean, cleave*. Kalau tiga langkah itu benar, sebagian besar masalah di tabel ini tidak akan pernah muncul.

Sisanya soal setelan: **TAPER** yang seharusnya mati, **daya ARC** yang terlalu tinggi, atau **waktu prefuse** yang tidak sesuai jenis serat. Pada serat *multi mode*, prefuse yang terlalu pendek bahkan bisa meninggalkan gelembung.

> *STUFF CHECK* adalah cara splicer memberi tahu Anda kondisi ujung serat sebelum peleburan. Kalau hasilnya buruk, jangan paksa lanjut — potong ulang. Memaksa berarti membuang elektroda dan waktu untuk sambungan yang tetap harus dibongkar.
{: .prompt-info }

---

## 🧵 Bahan yang masuk ke splicer

### Kabel distribusi

Kabel yang paling sering disambung di praktikum adalah **kabel distribusi**: kabel fiber optik yang meneruskan sinyal optik dari **ODC sampai ODP**. Tipe yang dipakai **single mode G.652.D**, dengan metode instalasi tanam langsung, duct, microduct, atau aerial.

Kalau Anda merasa angka dan tipe ini familiar, itu karena Modul 2 sudah membahasnya. Yang baru di Modul 3 adalah konsekuensinya: kabel ini berisi banyak core, dan setiap core harus disambung **sesuai kode warna** yang dipelajari di Modul 1.

### Pigtail dan patchcord

Dua istilah ini sering tertukar, padahal bedanya sederhana: **jumlah konektornya**.

![Perbandingan pigtail dan patchcord](/assets/img/posts/sko-3/07-pigtail-patchcord.svg)
_Pigtail punya satu konektor dan satu ujung bebas untuk displice. Patchcord punya dua konektor dan dipakai sebagai kabel interkoneksi._

| | Pigtail | Patchcord |
| :--- | :--- | :--- |
| **Konektor** | Satu, di salah satu ujung | Dua, di kedua ujung |
| **Ujung lain** | Serat telanjang, untuk displice | Konektor |
| **Fungsi** | Menghubungkan dua komponen optis | Kabel interkoneksi antar perangkat |
| **Pemakaian** | Disambung permanen ke kabel distribusi | Jalur yang perlu dilepas-pasang |

**Pigtail** adalah kabel serat optik dengan panjang terbatas, berfungsi sebagai penghubung dua komponen optis, dan dilengkapi konektor hanya di salah satu ujung. Ujung yang telanjang itulah yang **displice** ke kabel distribusi — biasanya di dalam ODF atau ODP.

**Patchcord** hampir mirip, tetapi memiliki **dua konektor di kedua ujung** dan dipakai sebagai kabel interkoneksi untuk menghubungkan dua perangkat. Contohnya jalur dari roset ke ONT, atau dari panel ODF ke port PON di OLT.

---

## 🛠️ Prosedur praktikum

Modul membagi praktikum menjadi dua tahap: mengupas kabel distribusi, lalu melakukan fusion splicing.

![Alur praktikum splicing: lima langkah pengupasan kabel dan delapan langkah fusion splicing](/assets/img/posts/sko-3/08-prosedur-splicing.svg)
_Tahap A menyiapkan kabel, tahap B menyiapkan serat dan menyambungnya. Perhatikan bahwa sleeve selalu dipasang sebelum serat dipotong._

### A. Pengupasan kabel distribusi

1. Siapkan kabel distribusi fiber optik.
2. Potong bagian sling **±1 meter** dengan cutter, **menggunakan sarung tangan**.
3. Kupas bagian terluar kabel, ambil benang kuning, tarik perlahan ke sisi yang berlawanan arah.
4. Bersihkan jeli pelindung dengan kain lap.
5. Buang bagian filler dan strengthen, lalu isolasi bagian ujung yang sudah dikupas.

### B. Fusion splicing

1. Masukkan **sleeve protector** di bagian ujung serat.
2. Kupas kedua serat yang akan disambung dengan fiber stripper untuk memisahkan jaket dari serat kaca, sepanjang **±4 cm**.
3. Hilangkan coating serat kaca dengan fiber stripper, sehingga hanya tersisa **core dan cladding**.
4. Bersihkan serat dari debu dengan tisu yang dibasahi alkohol.
5. Potong ujung serat dengan **fiber cleaver** agar diperoleh potongan siku.
6. Letakkan kedua fiber pada **holder** fusion splicer, lalu tutup **wind protector**.
7. Jalankan **program otomatis** untuk splicing, lalu angkat kembali fiber yang telah tersambung.
8. Masukkan ke **heater** untuk memanaskan sleeve protector agar melindungi hasil splicing.

> Perhatikan urutan langkah 1: sleeve dimasukkan **sebelum** serat dipotong dan dilebur. Kalau lupa, sleeve tidak bisa lagi dipasang setelah sambungan jadi — dan sambungan yang sudah bagus harus dipotong ulang.
{: .prompt-tip }

---

## 🥽 Keselamatan: pecahan yang tidak terlihat

Modul menutup prosedur dengan peringatan yang layak ditebalkan:

> **Hati-hati dalam melakukan percobaan ini karena pecahan serat optik dapat melukai Anda dan masuk ke pembuluh darah.**
{: .prompt-danger }

Pecahan serat optik tidak seperti pecahan kaca biasa. Diameternya 125 µm, ujungnya sangat tajam, dan hampir tidak terlihat di atas meja. Karena itu praktikum ini memakai **kacamata kerja** dan **gloves**, dan sisa potongan tidak boleh dibiarkan — harus langsung dibuang ke wadah khusus, bukan ke tempat sampah terbuka atau ke lantai.

---

## 📌 Ringkasan

- Penyambungan bertujuan memindahkan cahaya antar serat dengan **loss sekecil mungkin**; tiga kuncinya **strip, clean, cleave**.
- Ada tiga jenis sambungan: **permanen** (fusion, loss terkecil), **semi-permanen** (mechanical, gel indeks bias matching), dan **tak permanen** (konektor, mudah dilepas).
- **Mechanical splice** tidak butuh listrik dan bisa diulang, tetapi loss-nya lebih besar dan efisiensi dayanya rendah.
- **Fusion splicer** melebur ujung serat dengan busur listrik dari dua elektroda; loss umumnya **< 0,03 dB**.
- Splicer menyelaraskan inti dengan **membaca citra**: selubung gelap, inti terang, lalu mikroposisi X–Y–Z dan estimasi loss sebelum peleburan.
- Empat kesalahan klasik — **bubble, thin, fat, pemisahan** — hampir semuanya berakar pada ujung serat yang buruk atau setelan arc yang salah.
- **Pigtail** = satu konektor + ujung displice; **patchcord** = dua konektor untuk interkoneksi perangkat.
- Pecahan serat optik **berbahaya**: pakai kacamata dan sarung tangan, buang di wadah khusus.

---

## 🔭 Kaitan ke modul berikutnya

Modul 3 membuat kita bisa menyambung. Modul berikutnya mulai **menghitung dan mengukur**:

- **Modul 4** menyusun *power link budget*: setelah semua sambungan dan splitter, apakah daya masih cukup sampai ONT?
- **Modul 5** membahas ODP closure serta pengukuran dengan **OTDR dan OPM** — alat yang justru dipakai untuk memeriksa apakah sambungan yang kita buat benar-benar sebaik yang diklaim splicer.
- **Modul 7 dan 8** memakai semuanya untuk merancang FTTH dengan OptiSystem dan Google Earth.

Kalau ada satu kalimat yang ingin saya ingat dari modul ini, itu adalah: **splicing bukan soal alat yang mahal, melainkan soal disiplin pada tiga langkah pertama — strip, clean, cleave.**

---

### Referensi

1. Tim Praktikum Sistem Komunikasi Optik. *Modul Praktikum Sistem Komunikasi Optik 2024 — Modul 3: Splicing*. Telkom University, 2024.
2. ITU-T G.652 — *Characteristics of a single-mode optical fibre and cable*.
3. ITU-T G.657 — *Characteristics of a bending-loss insensitive single-mode optical fibre and cable for the access network*.
