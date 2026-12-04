# gambar-to-ascii

# Matriks ASCII V2 — Shape Preserving & Crop Control

> **Alat konversi gambar ke ASCII art yang dirancang untuk mempertahankan bentuk, siluet, dan distribusi terang-gelap ketika gambar dipadatkan menjadi grid karakter.**

Matriks ASCII V2 bukan sekadar pengubah piksel menjadi karakter. Setiap karakter yang dikeluarkan dipilih dengan membandingkan kepadatan tinta dan pola bagian dalam glyph terhadap sampel gambar. V2 juga menyediakan pengaturan crop, padding, pengolahan nada, grid karakter, dan pelestarian tepi agar area penting pada gambar tidak mudah hilang.





<pre>

     

                                 .__wa@@@@@@@@@@@@@@@@&w2__
                            ._w@@@@@@@BMWFf********fFFMB@@@@B@w__
                        ._a@@@@BWf*``                    ``**FB@@@@w_
                      _2@@@Bf``                                 `*M@@@&_.
                   _2@@BP*`                                    _a*k `9B@@@_
                 w@@@P`                                      _gR_ .\   `TB@@&_
              _w@@B^`                                      _a@@@@RE~L     *W@@&_
             2@@B*                                       _a@@@@BGEE?J       `M@@&_
           y@@B*                                       _a@@@@@BEEEf f         `B@@E.
         _@@@F                                   .____WB@BE@BSEE3F .            *B@BL
        2@@B`                                 _l@@@P*_g@EgEFlEEW~      .          %@@2
       g@@F                               __a@@@gP _@@@BR#`2EEET       `-_         *@@&
      g@@F                             **3@@ME@@^u@@@@BF .2EEkH`    ._amF3          `@@&
     g@@~                             _w@@&g@@Ewu@@@RBF ,2EEF2F`__aEEF3` f           `@@B,
    2@@F                            .e@@BPC2@WF`GEEBF_< BEEFzEEEEEEF.` ,'             `@@&.
   2@@E                           _a@M*`.2Bf` ,CBB*_mE aEy`.EEEEEF` ` /                `@@E
   @@B                           _2Rl_a2PLw~`2GF_aEEB`29*_`3GEEF`   y`                  l@@L
  2@@F                         _@&B@BP`_#E7 3*`22EEB'u*_@F.aE*`    #                     B@&
  @@E                      ._g@@MP*`  <yJF '.y2BhGP` yER- ~*      f                      3@@L
 2@@F                   _wBF*``     _aF.` _EP`@C3` _EEF` `  .    2`                       @@E:
 @@@                 -<*``      ..<f``  ,EB` EB' y@F*      .    NM                        l@@
 @@E                                  .aP`  a*_HC`        .    Jg                         3@@H
 @@E                       _aR>     _<'   ,f`                ..NE                         J@@L
 @@E                   __<CwZ..          `           :     . |2HE                         J@@L
 @@E                   ,#@@@EF~` .      __F         d`     `.L@H@L                        3@@L
 @BE                 _w@@@@FF~*      _wEF`      . aEE    .  .H@LDE                        3@@`
 lmB            .aw@@@EZ__+-      _aEBR` .    .~ EEkF.   :  HW@&A`L                       @BE:
 fEfy              _3HFC_-xp* . .2@P*`,<    _aE'.2E7     Z.L.@@EE` '                     .@BF
  E^%              __gEwm5_a* _Hf`  `     ,EEF, fEU`   ~ ELlyBEW@E                       2@E.
  `L\E        __ag@@@@BFP``         . .  2EEE^ .2C`    E~F` EB@L^B&                     .@@h
   l`V,       `.``___.-    . .    -*.<` 2EB*   ZE'     EHh : E@0, `*-                   gBE:
    t^Z  ~._____aE-<* __P,:    ,c`~x` _BP`    .F       lWu `i`d@L                      2@@F
      `x    ``_. ' _#EF:~`  .<fxF*`. /`       F      . `E|  3B_dBL                    2@@F
       ~..~~`` __mE3F`   ..33=*` .<`         `    . .*  ``  fE9&DL'                  2@@B
         ,~ _a@F**`    .:~`.,=`.<`_a'               3`a      BHHB.\                 2@@B`
           `        .~`_.<*`  `_wEf`            .  .*Z.*.  .L3L  %                .g@@P
                      `     _wEEf`     .    /   `  ` Z::   H2 L   `.             y@@@F
                          ,EEF`            f~ .`     ~~    H@L`                _@@@P`
                        .~*              .fx`.*       :`.  N@E               _g@@B`
                                        ,FT`.`.         : .HWB             _g@@B^
                                       .f:~~ .            .@K L         .w@@@B*
                                      .*:.`               ~E`        ._@@@@P`
                                     .`.`                 3`      _w@@@@P*`
                                                          f   _w@BWQBP*
                                                        __wmWBEEHP*`
                                                   =***```+**``




</pre>

## Daftar isi

- [1. Gambaran proyek](#1-gambaran-proyek)
- [2. Masalah yang ingin diselesaikan](#2-masalah-yang-ingin-diselesaikan)
- [3. Fitur V2](#3-fitur-v2)
- [4. Antarmuka aplikasi](#4-antarmuka-aplikasi)
- [5. Sistem karakter](#5-sistem-karakter)
- [6. Resolusi dan grid karakter](#6-resolusi-dan-grid-karakter)
- [7. Crop dan padding](#7-crop-dan-padding)
- [8. Pengolahan gambar](#8-pengolahan-gambar)
- [9. Mesin pencocokan karakter](#9-mesin-pencocokan-karakter)
- [10. Cara menggunakan](#10-cara-menggunakan)
- [11. Panduan pengaturan](#11-panduan-pengaturan)
- [12. Cara membaca tiga tampilan hasil](#12-cara-membaca-tiga-tampilan-hasil)
- [13. Arsitektur internal](#13-arsitektur-internal)
- [14. Teknologi dan dependensi](#14-teknologi-dan-dependensi)
- [15. Batasan yang perlu diketahui](#15-batasan-yang-perlu-diketahui)
- [16. Pengembangan berikutnya](#16-pengembangan-berikutnya)

---

## 1. Gambaran proyek

**Matriks ASCII V2** adalah aplikasi web satu file yang berjalan langsung di browser. Pengguna memasukkan gambar, mengatur parameter konversi, lalu aplikasi membentuk hasil berupa baris-baris karakter monospace.

V2 berfokus pada tiga hal:

1. **Nada:** seberapa gelap atau terang setiap bagian gambar.
2. **Pola:** bagaimana tinta tersebar di dalam bentuk satu karakter.
3. **Tepi/siluet:** perubahan lokal yang membantu membedakan batas objek dan detail penting.

Selain mesin pencocokan, V2 memiliki alat crop manual dan crop otomatis berbasis warna sudut. Fitur tersebut membantu mengurangi ruang kosong yang tidak diperlukan sehingga grid karakter dapat lebih banyak dipakai untuk menggambarkan objek.

### Tujuan desain

- Mempertahankan bentuk utama gambar pada resolusi ASCII rendah.
- Memberi kendali atas jumlah kolom dan detail pola per karakter.
- Mengurangi area kosong melalui crop.
- Menyediakan kontrol untuk memperjelas detail terang-gelap.
- Memungkinkan pengguna mengganti dan menonaktifkan karakter.
- Menampilkan hasil teks, peta kepadatan, dan gambar olahan untuk membantu evaluasi.

---

## 2. Masalah yang ingin diselesaikan

Konversi ASCII sederhana biasanya menghitung rata-rata terang-gelap satu area gambar, lalu memilih karakter berdasarkan tingkat kepadatan karakter tersebut.

Pendekatan itu ringan, tetapi memiliki kelemahan: dua area gambar bisa memiliki rata-rata luminansi yang sama walaupun bentuk di dalamnya sangat berbeda. Akibatnya, detail seperti garis mata, tepi wajah, lekukan, atau siluet dapat hilang.

Masalah lain muncul ketika objek hanya menempati sebagian kecil gambar. Jika gambar memiliki margin kosong yang besar, sebagian besar sel ASCII justru digunakan untuk menggambarkan ruang kosong.

V2 menangani persoalan tersebut dengan:

- membandingkan pola tinta karakter pada grid internal;
- menghitung perubahan luminansi lokal sebagai petunjuk tepi;
- menyediakan slider pelestarian tepi;
- menyediakan crop di empat sisi;
- menambahkan padding untuk mengatur kembali ruang di sekitar objek;
- memberi kontrol terhadap kontras, kecerahan, gamma, dan penajaman detail.

Hasil tetap bergantung pada gambar sumber, font monospace yang digunakan browser, karakter aktif, dan resolusi yang dipilih.

---

## 3. Fitur V2

| Fitur | Fungsi |
|---|---|
| Input gambar | Memuat gambar dari file lokal |
| Drag and drop | Menjatuhkan file gambar ke area input |
| Paste gambar | Memuat gambar yang tersedia di clipboard dengan `Ctrl+V` |
| Gambar contoh | Ilustrasi burung hantu yang dibuat langsung melalui Canvas |
| 3 mode hasil | ASCII, Peta 0–9, dan Sumber dan olahan |
| Lebar output | 30–220 kolom |
| Grid karakter | Grid horizontal dan vertikal masing-masing 1–8 |
| Preset grid cepat | 2×2, 2×4, 4×4, 6×6, dan 8×8 |
| Crop manual | Potong atas, kanan, bawah, dan kiri |
| Crop otomatis | Perkiraan batas objek dari perbedaan warna terhadap warna sudut gambar |
| Padding | Tambahkan ruang di sekeliling area yang dipetakan |
| Latar gelap/terang | Mengatur orientasi pemetaan kepadatan karakter |
| Auto-level | Memperluas rentang nada berdasarkan histogram |
| Kontras | Mengatur perbedaan area terang dan gelap |
| Kecerahan | Menggeser nilai luminansi |
| Gamma | Mengubah distribusi nilai nada |
| Penajaman detail | Menonjolkan perubahan lokal dari hasil blur |
| Kekuatan pola kotak | Mengatur bobot pencocokan pola internal glyph |
| Pelestarian tepi/siluet | Menambah kontribusi informasi tepi pada pemrosesan dan pencocokan |
| Editor karakter | Mengubah daftar karakter yang digunakan |
| Aktif/nonaktif glyph | Klik kartu karakter untuk mengeluarkan atau memasukkannya dari pencocokan |
| Matriks karakter | Melihat pola tinta dan kepadatan relatif setiap glyph |
| Salin hasil | Menyalin teks ASCII, peta kepadatan, atau urutan karakter |
| Ukuran tampilan | Mengatur ukuran huruf hasil dan menyesuaikan hasil agar pas dengan panel |

---

## 4. Antarmuka aplikasi

Antarmuka dibagi menjadi area hasil dan panel pengaturan.

### Area gambar dan hasil

Bagian ini menyediakan:

- area untuk memilih atau menjatuhkan gambar;
- tombol gambar contoh burung hantu;
- nama gambar yang sedang digunakan;
- tab hasil ASCII, Peta 0–9, dan Sumber dan olahan;
- kontrol ukuran huruf;
- tombol Pas lebar;
- tombol Salin teks;
- status dimensi hasil dan jumlah karakter aktif.

### Panel pengaturan

Panel pengaturan berisi lima kelompok utama:

1. **Ukuran** — jumlah kolom dan grid internal karakter.
2. **Crop dan ruang tepi** — pemotongan empat sisi dan padding.
3. **Latar dan nada** — latar gelap/terang, kontras, kecerahan, gamma, penajaman, dan auto-level.
4. **Pencocokan bentuk** — bobot pola dan pelestarian tepi/siluet.
5. **Karakter yang dipakai** — preset, editor daftar karakter, dan opsi spasi.

### Matriks tiap karakter

Bagian bawah halaman menampilkan kartu-kartu glyph yang sedang tersedia dari daftar karakter.

Setiap kartu memperlihatkan:

- karakter;
- mini-grid distribusi tinta;
- persentase kepadatan relatif;
- status aktif atau nonaktif.

Klik kartu untuk mengubah status karakter tersebut. Urutan ramp di atas matriks menunjukkan karakter aktif dari yang paling kosong ke yang paling padat.

---

## 5. Sistem karakter

V2 menyediakan enam pilihan set karakter bawaan. Pengguna juga dapat mengedit daftar karakter secara manual.

| Preset | Isi |
|---|---|
| Semua ASCII | 94 karakter ASCII cetak, dari `!` sampai `~` |
| Ramp klasik | Urutan karakter yang disusun dari bentuk relatif ringan ke padat |
| Ramp 10 tingkat | `.:-=+*#%@` |
| Tanda baca dan simbol saja | Karakter ASCII selain huruf dan angka |
| Huruf dan angka saja | Huruf besar, huruf kecil, dan angka |
| Gaya file kamu | Set karakter khusus yang disediakan sebagai titik awal |

### Editor karakter

Kotak teks **Daftar karakter** menerima karakter yang ingin digunakan. Urutan karakter di kotak tersebut tidak menjadi urutan pencocokan; mesin mengukur glyph dan mengurutkannya berdasarkan kepadatan tinta.

Saat daftar diproses:

- karakter whitespace dalam kotak teks diabaikan;
- karakter duplikat dibuang;
- karakter yang dimatikan melalui kartu matriks tidak dimasukkan ke set pencocokan;
- spasi kosong dapat ditambahkan melalui opsi **Sertakan spasi (kosong)**.

Memilih preset baru akan mengganti isi editor karakter dan mengaktifkan kembali karakter yang sebelumnya dimatikan.

### Mengapa karakter diurutkan berdasarkan tinta?

Karakter seperti titik, garis, huruf, dan simbol memiliki luas tinta yang berbeda. Mesin mengukur bentuk aktual glyph melalui Canvas, bukan mengandalkan urutan karakter yang diketik pengguna.

Karena itu, karakter yang terlihat ringan secara visual dapat ditempatkan di awal ramp, sedangkan karakter yang lebih padat ditempatkan di bagian akhir.

---

## 6. Resolusi dan grid karakter

### Lebar hasil

Pengaturan **Lebar hasil** memiliki rentang 30 sampai 220 kolom dengan kenaikan 2 kolom.

Jumlah baris dihitung otomatis berdasarkan:

- lebar area pandang setelah crop dan padding;
- tinggi area pandang setelah crop dan padding;
- lebar sel font monospace;
- tinggi baris font.

Jadi, pengguna mengatur jumlah kolom, sedangkan aplikasi menghitung jumlah baris untuk menjaga rasio bentuk.

### Kotak per karakter

Grid internal menentukan seberapa rinci bagian dalam satu karakter dibandingkan dengan bagian gambar yang akan diwakilinya.

| Preset grid | Jumlah kotak internal |
|---|---:|
| 2×2 | 4 |
| 2×4 | 8 |
| 4×4 | 16 |
| 6×6 | 36 |
| 8×8 | 64 |

Pengguna juga dapat memasukkan nilai horizontal dan vertikal sendiri, masing-masing dari 1 sampai 8.

**Perbedaan dua pengaturan ini:**

- Lebar hasil menentukan berapa banyak karakter yang membentuk gambar.
- Kotak per karakter menentukan detail pola yang diperiksa di dalam setiap karakter.

Menaikkan grid internal tidak sama dengan menambah jumlah karakter output. Grid yang lebih besar membuat proses fingerprint dan pencocokan lebih rinci, tetapi juga menambah beban komputasi.

---

## 7. Crop dan padding

Bagian **Crop dan ruang tepi** dibuat agar objek tidak kehilangan terlalu banyak ruang output untuk margin gambar yang tidak penting.

### Crop manual

Terdapat empat slider:

| Kontrol | Rentang | Area yang dipotong |
|---|---:|---|
| Potong atas | 0–45% | Sisi atas gambar |
| Potong kanan | 0–45% | Sisi kanan gambar |
| Potong bawah | 0–45% | Sisi bawah gambar |
| Potong kiri | 0–45% | Sisi kiri gambar |

Nilai 0% berarti tidak ada pemotongan pada sisi tersebut.

Crop diterapkan pada area gambar sumber sebelum pembentukan grid sampel. Dengan demikian, bagian yang dipotong tidak ikut menghabiskan sel ASCII.

### Crop rapat otomatis

Tombol **Crop rapat otomatis** memperkirakan area objek dengan langkah berikut:

1. Gambar diperkecil untuk proses deteksi, dengan lebar maksimal 480 piksel.
2. Warna empat sudut gambar dihitung rata-ratanya.
3. Piksel diperiksa dengan membandingkan perbedaan RGB terhadap warna rata-rata sudut.
4. Piksel yang cukup berbeda dianggap bagian dari area objek.
5. Batas paling kiri, kanan, atas, dan bawah dari piksel yang terdeteksi digunakan untuk menentukan crop.
6. Margin kecil ditambahkan di sekitar batas tersebut.

**Penting:** fitur ini adalah deteksi sederhana berbasis warna sudut, bukan segmentasi objek berbasis AI. Fitur paling cocok untuk gambar dengan latar relatif rata. Pada foto dengan latar kompleks, gradasi, bayangan, atau objek yang menyentuh tepi gambar, batas otomatis dapat meleset. Periksa hasilnya dan sempurnakan dengan slider crop manual.

### Padding luar

Padding memiliki rentang 0–25%. Padding memperluas area pandang di sekeliling area crop.

- Padding 0%: tidak menambah ruang luar.
- Padding lebih besar: objek mendapat ruang tambahan di sekelilingnya.
- Area padding yang berada di luar gambar diisi dengan nilai latar sesuai mode gelap atau terang.

Padding bukan menambah detail gambar. Fungsinya mengatur seberapa besar objek tampil di dalam keseluruhan bidang ASCII.

### Reset crop

Tombol **Reset crop** mengembalikan empat slider crop dan padding ke 0%.

---

## 8. Pengolahan gambar

### Latar gelap dan latar terang

Mode latar menentukan arah pemetaan kepadatan:

- **Latar gelap:** bagian gambar yang lebih terang dipetakan ke karakter yang lebih padat.
- **Latar terang:** bagian gambar yang lebih gelap dipetakan ke karakter yang lebih padat.

Pilihan ini juga menentukan nilai luminansi yang digunakan untuk area di luar gambar ketika padding memperluas bidang pandang.

### Luminansi

Warna RGB dikonversi menjadi luminansi menggunakan rumus berbobot:

\[
L = 0.2126R + 0.7152G + 0.0722B
\]

Nilai kanal warna berada pada skala 0 sampai 1 setelah normalisasi. Bobot hijau lebih besar karena kontribusinya terhadap persepsi terang manusia lebih tinggi dibandingkan merah dan biru.

Transparansi juga diperhitungkan dengan mencampurkan luminansi piksel dan warna latar berdasarkan nilai alpha.

### Sampel per kotak

Setiap kotak kecil pada grid analisis diambil menggunakan **4 × 4 titik sampel**, atau 16 sampel.

Dari titik tersebut, aplikasi menghitung:

- rata-rata luminansi;
- variasi luminansi;
- nilai luminansi minimum dan maksimum;
- perubahan luminansi horizontal dan vertikal.

### Auto-level

Jika **Ratakan tingkat terang otomatis** aktif, aplikasi membuat histogram luminansi 256 tingkat.

Batas bawah dan atas diambil berdasarkan persentil sekitar 2% dan 98%. Jika rentang yang ditemukan cukup lebar, luminansi dipetakan ulang agar rentang terang-gelap lebih terpakai.

Auto-level membantu gambar yang terlalu datar atau memiliki rentang kontras sempit. Pada gambar yang sudah memiliki kontras kuat, hasilnya mungkin tidak memerlukan perubahan besar.

### Penajaman detail

Penajaman dilakukan dengan membandingkan luminansi terhadap versi blur menggunakan box blur.

Secara konseptual:

\[
L_{tajam} = L + k(L - L_{blur})
\]

`k` mengikuti slider **Penajaman detail**. Nilai lebih besar menambah penguatan detail lokal, tetapi dapat membuat noise dan tekstur kecil ikut menonjol.

### Kontras

Kontras mengatur jarak nilai luminansi dari titik tengah 0,5.

- Nilai positif memperkuat perbedaan terang-gelap.
- Nilai negatif mengurangi perbedaan tersebut.

### Kecerahan

Kecerahan menggeser nilai luminansi ke arah lebih terang atau lebih gelap sebelum nilai akhir dibatasi ke rentang 0–1.

### Gamma

Gamma mengubah distribusi nada secara non-linear. Pengaturan ini berguna ketika detail pada area gelap atau terang perlu lebih terlihat tanpa sekadar menggeser seluruh gambar.

---

## 9. Mesin pencocokan karakter

Inilah bagian inti Matriks ASCII V2.

### 9.1 Fingerprint glyph

Setiap karakter digambar ke Canvas menggunakan font monospace:

`"JetBrains Mono", ui-monospace, Consolas, Menlo, monospace`

Canvas glyph dibagi ke grid internal yang dipilih pengguna. Untuk setiap kotak, mesin menghitung rata-rata alpha/tinta.

Contohnya, pada grid 4×4, satu karakter memiliki 16 nilai fingerprint. Nilai mendekati 0 menunjukkan kotak hampir kosong; nilai mendekati 1 menunjukkan kotak lebih banyak tertutup tinta.

Fingerprint juga memiliki nilai rata-rata kepadatan tinta.

### 9.2 Cache fingerprint

Fingerprint disimpan dalam `Map` berdasarkan ukuran grid dan karakter. Jika karakter yang sama digunakan kembali pada grid yang sama, mesin dapat memakai hasil cache tanpa menggambar ulang glyph dari awal.

Saat inisialisasi font diulang, cache fingerprint dibersihkan agar pengukuran baru sesuai dengan metrik font yang aktif.

### 9.3 Menyiapkan set karakter

Karakter yang aktif disiapkan menjadi kumpulan data:

- daftar glyph;
- fingerprint setiap glyph;
- rata-rata kepadatan setiap glyph;
- kepadatan yang dinormalisasi terhadap glyph paling padat dalam set aktif.

Spasi kosong, jika diaktifkan, dimasukkan sebagai glyph dengan nilai tinta nol.

### 9.4 Analisis sel gambar

Setelah gambar dipetakan ke grid internal, setiap sel output memiliki target pola luminansi.

Untuk mode latar gelap, nilai luminansi digunakan langsung sebagai target kepadatan. Untuk mode latar terang, arah nilainya dibalik.

Peta tepi disimpan terpisah agar pencocokan dapat memberi perhatian lebih pada area yang memiliki perubahan lokal.

### 9.5 Komponen skor pencocokan

Untuk setiap kandidat karakter, mesin menghitung beberapa jenis kesalahan:

1. **Kesalahan rata-rata:** perbedaan antara rata-rata target sel dan kepadatan rata-rata glyph.
2. **Kesalahan pola:** perbedaan nilai tinta pada setiap kotak grid.
3. **Kesalahan tepi:** kesalahan pola yang diberi bobot sesuai kekuatan tepi pada gambar.
4. **Kesalahan gradien:** perbedaan perubahan tinta horizontal dan vertikal antara gambar dan glyph.

Skor gabungan pada implementasi V2 berbentuk:

\[
S =
(1-s)(\Delta m)^2
+ s\frac{E_p}{N}
+ 0.30e\frac{E_e}{N}
+ 0.45e\frac{E_g}{P}
\]

Keterangan:

- \(s\) adalah kekuatan pola kotak;
- \(e\) adalah kekuatan pelestarian tepi;
- \(\Delta m\) adalah selisih kepadatan rata-rata;
- \(E_p\) adalah akumulasi kesalahan pola;
- \(E_e\) adalah akumulasi kesalahan pola berbobot tepi;
- \(E_g\) adalah akumulasi kesalahan gradien horizontal dan vertikal;
- \(N\) adalah jumlah kotak internal karakter;
- \(P\) adalah jumlah pasangan kotak bertetangga yang dibandingkan.

Karakter dengan skor terendah dipilih sebagai representasi sel tersebut.

### 9.6 Dua peran slider pelestarian tepi

Slider **Pelestarian tepi / siluet** berkontribusi pada dua tahap:

- saat analisis, kekuatan tepi digunakan untuk memperkuat kontras lokal pada area yang terdeteksi memiliki perubahan;
- saat pencocokan, nilai tepi menambah bobot kesalahan pola dan gradien.

Dengan begitu, slider ini tidak hanya mengubah kontras global. Ia juga memengaruhi seberapa besar mesin memperhatikan pola pada area yang memiliki karakteristik tepi.

### 9.7 Output peta 0–9

Selain memilih glyph, mesin menghitung angka 0 sampai 9 dari rata-rata kepadatan target sel.

Peta ini tidak menampilkan karakter yang dipilih. Ia menunjukkan nilai kepadatan yang mendasari proses pencocokan, sehingga berguna untuk membandingkan struktur nada secara lebih sederhana.

---

## 10. Cara menggunakan

1. Buka file `Matriks_ASCII_Crop_Control.html` di browser modern.
2. Pilih gambar dari komputer melalui area input.
3. Atau seret gambar ke area input, atau tempel gambar dari clipboard menggunakan `Ctrl+V`.
4. Jika belum memiliki gambar, tekan **Pakai contoh burung hantu**.
5. Atur **Lebar hasil**. Mulai dari 70–110 kolom untuk percobaan awal.
6. Pilih grid karakter, misalnya 4×4.
7. Jika objek terlalu kecil di hasil, gunakan **Crop rapat otomatis** atau atur crop manual.
8. Tambahkan padding jika objek terlalu memenuhi bidang hasil.
9. Pilih latar gelap atau terang sesuai tampilan yang diinginkan.
10. Sesuaikan kontras, kecerahan, gamma, dan penajaman detail.
11. Atur kekuatan pola kotak dan pelestarian tepi.
12. Pilih preset karakter atau edit daftar karakter sendiri.
13. Periksa hasil melalui tiga tab yang tersedia.
14. Tekan **Salin teks** untuk menyalin ASCII atau peta yang sedang ditampilkan.

---

## 11. Panduan pengaturan

Pengaturan terbaik berbeda untuk setiap gambar. Berikut titik awal eksperimen, bukan konfigurasi wajib.

### Objek dengan latar polos

- Gunakan crop rapat untuk mengurangi margin.
- Mulai dari grid 4×4.
- Gunakan auto-level.
- Naikkan penajaman sedikit demi sedikit.
- Coba kekuatan pola 60–80%.
- Coba pelestarian tepi 50–75%.

### Foto wajah

- Pastikan wajah memakai sebagian besar bidang gambar.
- Hindari crop terlalu dekat hingga bagian penting terpotong.
- Gunakan grid 4×4 atau 6×6.
- Naikkan lebar hasil jika detail mata dan garis wajah belum terlihat.
- Periksa peta 0–9 untuk memastikan area mata, hidung, dan mulut masih memiliki perbedaan nada.

### Gambar dengan garis atau siluet kuat

- Coba grid 4×4 atau 6×6.
- Naikkan pelestarian tepi.
- Jangan langsung menaikkan kontras terlalu tinggi karena detail di area terang atau gelap bisa hilang.
- Bandingkan hasil ASCII dengan tab Sumber dan olahan.

### Gambar kecil atau resolusi rendah

- Hindari lebar output yang terlalu besar.
- Penajaman berlebihan dapat memperbesar noise dan artefak.
- Grid 2×2 atau 4×4 dapat menjadi titik awal.
- Pilih karakter yang bentuknya sederhana dan jelas.

### Ketika hasil terlalu gelap atau terlalu terang

1. Periksa apakah mode latar sudah sesuai.
2. Periksa auto-level.
3. Atur kontras.
4. Koreksi kecerahan.
5. Ubah gamma secara bertahap.
6. Bandingkan Peta 0–9 untuk melihat distribusi kepadatan.

### Ketika objek masih kecil

1. Kurangi margin menggunakan crop otomatis.
2. Perbaiki empat sisi dengan slider manual.
3. Jangan menambahkan padding terlalu besar.
4. Naikkan lebar hasil jika jumlah sel masih kurang.

### Ketika hasil terlihat kasar

- Naikkan lebar hasil.
- Coba grid karakter yang lebih besar.
- Uji preset karakter berbeda.
- Sesuaikan kekuatan pola.
- Jangan lupa bahwa font monospace dan ukuran glyph ikut memengaruhi hasil.

---

## 12. Cara membaca tiga tampilan hasil

### ASCII

Menampilkan karakter hasil konversi. Karakter ditampilkan menggunakan font monospace agar kolom dan baris tetap sejajar.

Kontrol yang tersedia:

- **Huruf:** mengubah ukuran teks hasil.
- **Pas lebar:** menyesuaikan ukuran huruf agar output muat pada panel.
- **Salin teks:** menyalin teks ASCII.

Ukuran huruf hanya mengubah tampilan di browser. Ia tidak mengubah jumlah kolom atau baris hasil.

### Peta 0–9

Menampilkan angka kepadatan untuk setiap sel.

- `0` mendekati area kosong.
- `9` mendekati area paling padat.

Peta ini membantu memeriksa apakah bentuk utama masih terbaca sebelum dipengaruhi pilihan karakter.

### Sumber dan olahan

Menampilkan:

- **Sumber:** gambar yang dimuat pengguna.
- **Olahan:** luminansi hasil analisis pada grid internal. Satu piksel pada kanvas olahan mewakili satu kotak kecil yang dianalisis mesin.

Tampilan olahan berguna untuk melihat efek crop, padding, pengolahan nada, dan pembentukan grid.

---

## 13. Arsitektur internal

Kode V2 disusun dalam satu file HTML dengan CSS dan JavaScript di dalamnya.

| Bagian / fungsi | Tanggung jawab |
|---|---|
| `PRESETS` | Menyediakan enam set karakter bawaan |
| `state` | Menyimpan gambar sumber, tampilan aktif, teks hasil, dan status glyph |
| `initGlyph()` | Menyiapkan Canvas dan metrik font untuk pengukuran karakter |
| `getFP()` | Menggambar glyph dan menghitung fingerprint tinta |
| `params()` | Membaca seluruh nilai pengaturan dari UI |
| `getChars()` | Mengambil karakter unik dari editor |
| `prepareSet()` | Menyiapkan fingerprint dan kepadatan karakter aktif |
| `resample()` | Membantu memperkecil gambar melalui Canvas |
| `boxBlur()` | Menghasilkan blur untuk proses penajaman detail |
| `analyze()` | Crop, padding, sampling, luminansi, tepi, auto-level, dan pengolahan nada |
| `match()` | Mencocokkan setiap sel gambar dengan glyph terbaik |
| `drawDemo()` | Menggambar contoh burung hantu pada Canvas |
| `setSource()` | Menetapkan gambar sumber dan memulai render |
| `loadFile()` | Membaca file gambar lokal |
| `render()` | Mengatur proses analisis, pencocokan, tampilan, dan status |
| `drawCompare()` | Menggambar tampilan sumber dan hasil olahan |
| `renderMatrix()` | Membuat kartu matriks untuk setiap karakter |
| `copyText()` | Menyalin hasil atau memilih teks sebagai fallback |
| `schedule()` | Menjadwalkan render melalui `requestAnimationFrame` |

### Alur pemrosesan

```text
Gambar sumber
     |
     v
Muat gambar ke browser
     |
     v
Perkecil sumber bila sisi terpanjang > 1800 px
     |
     v
Terapkan crop dan padding
     |
     v
Hitung jumlah baris dan kolom grid
     |
     v
Sampling luminansi (4 x 4 titik per kotak)
     |
     v
Hitung variasi dan peta tepi
     |
     v
Auto-level -> penajaman -> kontras -> kecerahan -> gamma
     |
     v
Buat target pola untuk setiap sel output
     |
     v
Bandingkan dengan fingerprint karakter aktif
     |
     v
Pilih glyph dengan skor terendah
     |
     v
ASCII + Peta 0-9 + tampilan Sumber dan olahan
```

### Cache fingerprint

`fpCache` menyimpan fingerprint glyph berdasarkan ukuran grid dan karakter. Cache mengurangi pengukuran Canvas berulang saat pengguna mengubah parameter lain tetapi tetap memakai grid dan karakter yang sama.

### Render terjadwal

Perubahan kontrol memanggil `schedule()`. Fungsi ini memakai `requestAnimationFrame` dan flag `pending` agar beberapa perubahan yang terjadi berdekatan dapat digabung ke satu render berikutnya.

---

## 14. Teknologi dan dependensi

- **HTML5** — struktur antarmuka.
- **CSS** — layout, panel, kontrol, dan tampilan hasil.
- **JavaScript** — logika analisis dan pencocokan karakter.
- **Canvas 2D API** — membaca piksel, menggambar contoh, dan mengukur glyph.
- **FileReader API** — membaca gambar lokal.
- **Clipboard API** — menyalin hasil jika izin browser memungkinkan.
- **Drag and Drop API** — menerima file gambar melalui drag-and-drop.
- **requestAnimationFrame** — menjadwalkan render.
- **ResizeObserver** — menyesuaikan ukuran tampilan hasil ketika panel berubah ukuran.

Tidak ada server backend yang dibutuhkan untuk menjalankan proses konversi. Pengolahan gambar dilakukan di browser pada perangkat pengguna.

Font yang diprioritaskan untuk pengukuran glyph adalah JetBrains Mono, lalu fallback ke font monospace sistem seperti Consolas atau Menlo. Perbedaan font dapat mengubah lebar dan bentuk karakter, sehingga hasil antarperangkat mungkin tidak identik.

---

## 15. Batasan yang perlu diketahui

1. **Bukan AI segmentasi objek.** Crop otomatis hanya membandingkan warna piksel dengan rata-rata warna empat sudut gambar.
2. **Tidak semua detail bisa dipertahankan.** Jumlah kolom yang sedikit membatasi jumlah informasi visual yang dapat direpresentasikan.
3. **Font memengaruhi fingerprint.** Glyph diukur melalui Canvas dan font yang tersedia pada browser.
4. **Karakter khusus bisa berbeda dukungannya.** Beberapa simbol mungkin tidak tersedia atau diganti glyph fallback pada sistem tertentu.
5. **Grid besar lebih berat.** Ukuran grid, jumlah kolom, dan jumlah karakter aktif sama-sama memengaruhi biaya pencocokan.
6. **Penajaman dapat memperkuat noise.** Foto dengan tekstur atau noise tinggi mungkin membutuhkan nilai detail lebih rendah.
7. **Crop manual dapat membuang bagian objek.** Periksa hasil setelah mengubah crop.
8. **Hasil salin bergantung pada izin browser.** Jika Clipboard API tidak tersedia atau ditolak, aplikasi mencoba memilih teks agar pengguna dapat menyalinnya secara manual.
9. **Tidak ada penyimpanan proyek otomatis.** Pengaturan dan hasil tidak disimpan sebagai proyek permanen oleh aplikasi.

---

## 16. Pengembangan berikutnya

Beberapa arah pengembangan yang masih sejalan dengan tujuan V2:

- **Crop dengan preview kotak batas:** pengguna dapat melihat area yang akan dipertahankan sebelum menerapkan crop.
- **Deteksi latar yang lebih kuat:** metode segmentasi yang lebih baik daripada perbandingan warna empat sudut.
- **Kontrol rasio karakter:** pengaturan khusus untuk font dengan metrik sel yang berbeda.
- **Mode pemrosesan cepat:** mengurangi pekerjaan pencocokan untuk perangkat dengan CPU terbatas.
- **Ekspor hasil:** menyimpan teks `.txt` dan gambar preview.
- **Preset konfigurasi gambar:** menyimpan kombinasi pengaturan untuk potret, logo, ilustrasi, dan foto.
- **Pengaturan font:** memilih font monospace yang tersedia agar fingerprint lebih sesuai dengan tampilan akhir.

Fitur-fitur tersebut merupakan ide pengembangan, bukan klaim bahwa semuanya sudah tersedia di V2.

---

## Ringkasan

Matriks ASCII V2 menggabungkan tiga pendekatan utama:

- **Kepadatan tinta** untuk menjaga tingkat terang-gelap.
- **Pencocokan pola glyph** untuk membandingkan susunan tinta di dalam karakter.
- **Pelestarian tepi dan crop** untuk membantu mempertahankan siluet serta menggunakan sel output secara lebih efektif.

Dengan mengatur lebar output, grid karakter, crop, padding, nada, dan kumpulan karakter, pengguna dapat mencari keseimbangan antara detail, bentuk, keterbacaan, dan performa.

**Prinsip utama V2:** setiap sel ASCII sebaiknya mewakili bukan hanya seberapa terang suatu area, tetapi juga bagaimana pola dan batas bentuk area tersebut.
