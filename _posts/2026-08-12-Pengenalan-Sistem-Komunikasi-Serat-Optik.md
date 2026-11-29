---
title: "Mengenal Serat Optik: dari Sehelai Kaca Tipis ke Jaringan FTTH"
date: 2026-08-12 10:00:00 +0700
categories: [Telekomunikasi, Jaringan, Serat Optik]
tags: [fiber optic, fttx, ftth, jaringan akses, modul praktikum]
mermaid: true
image:
  path: /assets/img/cover.png
  alt: "Ilustrasi serat optik dan jaringan FTTH"
math: true
toc: true
---

Kalau kamu pernah membuka tutup kabel internet di rumah, mungkin kamu melihat sesuatu yang aneh: bukan kawat tembaga, tapi benang-benang tipis bening sebesar rambut yang kalau dipatahkan akan berkilau seperti kaca. Itulah **serat optik** (*optical fiber*) — dan hampir seluruh internet cepat yang kita pakai hari ini lewat di dalamnya.

Artikel ini merangkum **Modul 1 Praktikum Sistem Komunikasi Optik**: apa itu serat optik, kenapa ia bekerja, bagaimana isi kabelnya, sampai bagaimana ia sampai ke rumah kita lewat arsitektur **FTTX**.

---

## 🎯 Kenapa harus kaca, bukan tembaga?

Kabel tembaga mengirim informasi dalam bentuk **sinyal listrik**. Serat optik mengirim informasi dalam bentuk **cahaya**. Perbedaan sekecil itu mengubah banyak hal.

![Perbandingan alur sinyal pada kabel tembaga dan serat optik](/assets/img/posts/sko-1/01-jalur-sinyal.svg)
_Alur sinyal: pada tembaga informasi tetap listrik; pada serat optik informasi diubah menjadi cahaya, lalu dikembalikan menjadi listrik di penerima._

Perhatikan bahwa pada sistem optik ada **dua kali perubahan energi**: listrik → cahaya di *transmitter* (laser atau LED), lalu cahaya → listrik lagi di *receiver* (fotodetektor). Rangkaian pengubah ini sering disebut *transceiver* optik.

Konsekuensinya besar. Karena yang merambat adalah cahaya di dalam kaca — bukan arus listrik di dalam logam — sinyalnya tidak bisa terganggu oleh medan elektromagnetik, tidak menimbulkan percikan, dan tidak bisa disadap tanpa memotong kabel.

| Kelebihan | Kekurangan |
| :--- | :--- |
| Bandwidth sangat lebar | Rentan tertekuk |
| Bebas interferensi | Instalasi butuh alat presisi |
| Aman, tanpa listrik | Tidak menyalurkan daya |
| Redaman rendah | Biaya perangkat mahal |

Bandwidth-nya mencapai orde gigahertz, cukup untuk membawa data dalam jumlah sangat besar. Redaman yang rendah juga memperkecil jumlah sambungan serta jumlah pengulang (*repeater*) — yang pada akhirnya menurunkan biaya.

Sisi lainnya: serat kaca kurang tahan terhadap tekanan mekanis dibanding tembaga, instalasinya relatif sulit, dan harganya masih lebih mahal. Karena tidak menghantarkan listrik, kabel optik juga tidak bisa menyalurkan daya ke perangkat di ujungnya.

> Kabel optik tidak bisa "mengirim listrik". Inilah sebabnya ONT di rumah tetap butuh adaptor. Saat listrik mati, fiber-nya masih menyala tapi layanan mati.
{: .prompt-warning }

---

## 🧬 Isi sehelai kabel optik

Dari luar, kabel optik tampak seperti kabel biasa. Padahal di dalamnya ada lima lapisan dengan tugas yang sangat berbeda.

![Penampang melintang kabel serat optik](/assets/img/posts/sko-1/02-struktur-kabel.svg)
_Struktur dari dalam ke luar: core, cladding, coating, serat penguat, dan jacket._

| Lapisan | Tugas | Ukuran |
| :--- | :--- | :--- |
| **Core (inti)** | Jalur cahaya | ±9 µm (SMF), 50–62,5 µm (MMF) |
| **Cladding (selubung)** | Memantulkan cahaya | 125 µm |
| **Coating (pelindung)** | Proteksi + kode warna | 250 µm |
| **Strengthening** | Menahan gaya tarik | — |
| **Jacket cable** | Pelindung terluar | Beberapa mm |

Bahan-bahannya pun dipilih dengan alasan: core terbuat dari kaca silika (SiO₂) yang didoping germanium oksida (GeO₂) atau fosfor pentaoksida (P₂O₅) untuk menaikkan indeks biasnya ke sekitar 1,5. Cladding juga kaca, tetapi indeks biasnya sengaja dibuat lebih rendah — inilah kunci pemantulan total nanti. Coating dari plastik elastis berwarna, serat penguat dari benang aramid/kevlar, dan jacket dari PVC.

> Analogi mudahnya: **core** adalah jalan tol, **cladding** adalah pagar pantul di kedua sisinya, dan **coating** adalah cat pembatas jalur. Selama cahaya tidak "menabrak pagar terlalu tegak", ia akan terus meluncur sampai ujung.
{: .prompt-tip }

Perhatikan rasio ukurannya: core hanya sekitar 9 µm, sementara cladding 125 µm. Perbedaan ukuran inilah yang membuat penyambungan fiber butuh alat khusus — kita harus menyejajarkan dua inti yang lebih tipis dari sehelai rambut.

---

## 💡 Prinsip kerja: memantulkan cahaya, bukan menahannya

Semua trik serat optik bertumpu pada satu fenomena: **pemantulan internal total** (*total internal reflection*). Syaratnya sederhana — cahaya harus merambat dari medium yang lebih rapat (indeks bias besar) menuju medium yang kurang rapat, dan sudut datangnya harus melewati **sudut kritis**.

![Pemantulan internal total pada serat optik](/assets/img/posts/sko-1/03-pemantulan-total.svg)
_Sudut datang diukur dari garis normal (garis putus-putus). Di bawah sudut kritis, cahaya bocor keluar; di atasnya, cahaya terpantul sempurna._

Sudut kritis dihitung dengan hukum Snellius:

$$
\sin \theta_c = \frac{n_{cladding}}{n_{core}}
$$

Karena selisih indeks bias core dan cladding sangat kecil (misalnya 1,500 dan 1,485), nilai $\theta_c$ menjadi sangat besar — di atas 80°. Artinya, **hanya cahaya yang datang hampir sejajar sumbu serat** yang bisa dipandu. Itulah sebabnya cahaya harus masuk lewat ujung serat dengan sudut yang sangat sempit; keluar sedikit saja dari "kerucut penerimaan", cahaya akan bocor ke cladding dan hilang sebagai redaman.

Inilah juga alasan cladding tidak boleh tergores. Sekali permukaan batas core–cladding rusak, pemantulan total di titik itu gagal, dan cahaya keluar dari serat.

---

## 🔀 Tiga jenis serat optik

Bentuk core menentukan berapa banyak "jalur" yang bisa dilalui cahaya.

![Tiga jenis serat optik](/assets/img/posts/sko-1/04-jenis-serat.svg)
_Single mode, multi mode step index, dan multi mode graded index._

| Aspek | SMF | MMF |
| :--- | :--- | :--- |
| Diameter core | ±9 µm | 50 / 62,5 µm |
| Jalur cahaya | Satu mode | Banyak mode |
| Dispersi | Minimum | Besar (step), kecil (graded) |
| Jarak | Puluhan km | Ratusan m – 2 km |
| Biaya | Termahal | Termurah / menengah |

SMF punya core sangat kecil sehingga hanya satu mode yang bisa merambat. Tidak ada mode yang "berlomba" tiba lebih dulu, sehingga dispersi minimum dan serat ini dipakai untuk jarak jauh seperti FTTH dan backbone.

Kunci memahami MMF adalah **dispersi**: cahaya bisa menempuh jalur berbeda-beda, sehingga tiba di ujung pada waktu yang sedikit berbeda. Semakin jauh jaraknya, semakin lebar selisih waktu itu, sampai pulsa-pulsa digital saling tumpang tindih dan data tidak terbaca lagi. Graded index memperbaikinya dengan membuat indeks bias menurun bertahap ke tepi core, sehingga cahaya di tepi merambat lebih cepat dan tiba hampir bersamaan dengan cahaya di tengah.

---

## 🌈 Membaca kabel: 12 warna yang tidak boleh tertukar

Di lapangan, satu kabel bisa berisi puluhan sampai ratusan serat. Supaya teknisi di dua ujung kabel bisa menyambung serat yang benar tanpa menebak, dipakai standar warna **TIA/EIA-598**.

![Kode warna serat optik TIA/EIA-598](/assets/img/posts/sko-1/05-kode-warna.svg)
_Urutan 12 warna standar dan struktur 12 tube × 12 core._

Satu kabel bisa berisi hingga **12 tube**, dan setiap tube berisi **12 fiber**. Totalnya maksimal 144 core. Urutan warna yang dipakai untuk tube maupun core sama:

- **BOHCAP** = **B**iru, **O**ranye, **H**ijau, **C**okelat, **A**bu-abu, **P**utih
- **MEHIKUVIPITOS** = **ME**rah, **HI**tam, **KU**ning, **VI**olet, **PI**nk, **TOS**ka

> Urutan ini dipakai berlapis: warna **tube** menentukan kelompok, warna **core** menentukan nomor di dalamnya. Salah satu saja tertukar, penyambungan bisa bergeser satu core — dan seluruh core sisanya ikut salah.
{: .prompt-tip }

---

## 🌐 Dari kabel ke jaringan: FTTX

Sampai sini kita baru bicara satu kabel. Di dunia nyata, serat optik tersusun menjadi jaringan akses yang disebut **FTTX (Fiber to the X)** — istilah umum untuk beberapa arsitektur, tergantung sampai mana serat optik menjangkau pelanggan.

![Perbandingan arsitektur FTTX](/assets/img/posts/sko-1/06-arsitektur-fttx.svg)
_Perbedaan FTTB, FTTC, dan FTTH terletak pada titik di mana serat optik berhenti dan tembaga mengambil alih._

| Arsitektur | Fiber berhenti di | Sisa jalur |
| :--- | :--- | :--- |
| **FTTH** | Rumah pelanggan | Semuanya optik |
| **FTTB** | Gedung | Tembaga di dalam gedung |
| **FTTC** | Curb, ±30 m | Tembaga, 8–24 pelanggan |

**FTTP** (Fiber to the Premises) bukan arsitektur tersendiri, melainkan istilah payung untuk FTTB dan FTTH sekaligus.

Semakin dekat fiber ke pelanggan, semakin besar bandwidth yang bisa diberikan — tapi semakin mahal pula biayanya, karena jumlah titik terminasi bertambah. FTTC adalah kompromi klasik: fiber ditarik sampai satu kabinet di lingkungan, lalu tembaga mengantar ke rumah-rumah di sekitarnya.

---

## 🏠 Di dalam FTTH: empat segmen kabel

FTTH bukan satu kabel panjang dari kantor pusat ke rumah. Ia dibagi menjadi beberapa segmen, masing-masing dengan jumlah core, teknik penarikan, dan titik terminasi yang berbeda.

![Empat segmen jaringan FTTH](/assets/img/posts/sko-1/07-jaringan-ftth.svg)
_Rantai OLT → ODC → ODP → ONT, dengan segmen A sampai D._

| Segmen | Jalur | Isi khas | Perangkat di ujungnya |
| :--- | :--- | :--- | :--- |
| **A** | Feeder | 12–96 core | OLT di STO, berakhir di ODC |
| **B** | Distribusi | 6–24 core | ODC ke ODP |
| **C** | Drop / penanggal | 1–2 core | ODP ke ONT pelanggan |
| **D** | Indoor | 1 core | ONT ke perangkat pengguna |

Perhatikan bahwa jumlah core makin sedikit ke arah pelanggan. Penyebabnya dua: **splitter pasif** di ODP yang membagi satu port menjadi beberapa pelanggan (umumnya 1:8), dan kenyataan bahwa satu rumah hanya butuh satu atau dua core.

> Hampir semua perangkat di jaringan ini **pasif** — tidak butuh listrik. Splitter optik bekerja murni dengan pemanduan cahaya, tanpa komponen elektronik. Inilah yang membuat PON (Passive Optical Network) jauh lebih murah dirawat dibanding jaringan tembaga aktif.
{: .prompt-info }

---

## 📌 Ringkasan

- Serat optik mengirim **cahaya**, bukan listrik — karena itu kebal interferensi dan berredaman rendah.
- Kabel optik terdiri dari **core, cladding, coating, serat penguat, dan jacket**, masing-masing dengan fungsi berbeda.
- Prinsip kerjanya adalah **pemantulan internal total**, yang hanya terjadi bila sudut datang melewati sudut kritis.
- Ada tiga jenis serat: **SMF** (jarak jauh, satu mode), **MMF step index**, dan **MMF graded index** (dispersi lebih kecil).
- Identitas tiap serat ditentukan oleh **kode warna TIA/EIA-598**: 12 tube × 12 core = 144 core.
- **FTTX** membedakan arsitektur berdasarkan sampai mana fiber menjangkau; **FTTH** membaginya lagi menjadi empat segmen: feeder, distribusi, drop, dan indoor.

---

## 🔭 Kaitan ke modul berikutnya

Modul 1 memberi kita peta. Modul selanjutnya mulai "mengotak-atik" peta itu: **Modul 2** membahas teknologi FTTX lebih dalam, **Modul 3** masuk ke penyambungan (*splicing*) — di sinilah kode warna yang baru kita pelajari benar-benar dipakai, dan **Modul 4** menghitung *power link budget*: apakah cahaya yang kita kirim masih cukup terang saat sampai di ONT.

Kalau ada satu hal yang ingin saya ingat dari modul ini, itu adalah kalimat ini: **serat optik bekerja karena ia memantulkan cahaya, bukan karena ia menahannya.**

---

### Referensi

1. Tim Praktikum Sistem Komunikasi Optik. *Modul Praktikum Sistem Komunikasi Optik 2024 — Modul 1: Pengenalan Sistem Komunikasi Optik*. Telkom University, 2024.
2. TIA/EIA-598 — *Optical Fiber Cable Color Coding*.
