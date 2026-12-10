<div align="center">

# **PAPER NOTE**

</div>

## **PAPER 1: Identifying Subsurface Fault Planes via a Stress Inversion of Earthquake Focal Mechanisms**

> Catatan literatur untuk proyek Paper 1. Isi ilmiah disusun dari artikel asli. Notebook proyek hanya dipakai pada Bagian 12 untuk menjelaskan implementasi, dan angka hasil notebook tidak pernah dicampur dengan angka paper.
>
> **Konvensi penulisan.** Penunjuk sumber memakai nomor bagian (§), persamaan (Pers.), gambar (Gbr.), dan tabel artikel. Nomor halaman cetak tidak tersedia pada teks daring yang diperiksa, sehingga tidak dicantumkan. Parafrasa dipakai di seluruh dokumen. Label **[Paper]** menandai informasi dari artikel, **[Implementasi]** menandai informasi dari notebook proyek, dan **[Catatan]** menandai interpretasi penulis catatan ini.

---

## **1. Bibliographic Information**

| Komponen | Keterangan |
|---|---|
| Judul lengkap | Identifying subsurface fault planes via a stress inversion of earthquake focal mechanisms |
| Penulis | Chandong Chang (Department of Geological Sciences, Chungnam National University, Daejeon, Korea Selatan) |
| Tahun | 2024 (terbit daring Desember 2023; edisi Februari 2024) |
| Jurnal | *Geophysical Journal International* |
| Volume, nomor, halaman | 236, nomor 2, hlm. 1106–1124 |
| DOI | https://doi.org/10.1093/gji/ggad474 |
| Bidang kajian | Seismologi, geomekanika; mekanika dan dinamika sesar; analisis bahaya gempa |
| Kata kunci pada artikel | Geomechanics; Earthquake hazards; Dynamics and mechanics of faulting; Mechanics, theory and modelling |

### **1.1 Sumber yang digunakan dan status verifikasi**

| Sumber | Status | Dipakai untuk |
|---|---|---|
| Teks daring artikel Chang (2024) pada situs jurnal (Summary, §1–§5, Gbr. 1–13 beserta keterangan gambar) | **Dibaca.** Paragraf penutup §6 (Conclusions), Acknowledgement, Data availability, dan daftar referensi terpotong saat pengambilan teks | Seluruh informasi ilmiah |
| Vavryčuk (2014), *GJI* 199, 69–77 (PDF) | Dibaca | Verifikasi konvensi tanda tegasan dan bentuk eksplisit sistem linear, yang tidak dicetak ulang pada Chang (2024) |
| `PAPER_1.ipynb` (Skills dan Implementation Plan) | Dibaca (versi revisi 6–7 Des 2026) | Bagian 12 |
| `REPORT_PAPER_1_LINEAR_STRESS_INVERSION_stereonet_berwarna.ipynb` | Dibaca dan dieksekusi (versi revisi 6–7 Des 2026) | Bagian 12 |

**Belum dapat diverifikasi:**

1. **PDF artikel tidak tersedia** pada berkas proyek. Gambar hanya diperiksa lewat keterangan gambarnya (*caption*), bukan secara visual. Konsekuensinya, klaim tentang tampilan visual gambar paper (misalnya apakah Gbr. 3 memakai latar kontur berwarna) tidak dapat dipastikan.
2. **Tabel suplemen S1–S6** (daftar mekanisme fokus sintetik, simulasi, dan Pohang) tidak diakses. Jumlah kejadian pada tiga dataset simulasi lapangan (Gbr. 6) dan nilai strike/dip/rake individual tidak diketahui.
3. **Paragraf penutup Conclusions** tidak terbaca. Butir kesimpulan tentang IR dan Pohang diambil dari *Summary* dan §4.4, yang membahas hal yang sama.
4. **Nomor halaman** untuk gambar dan persamaan tidak tersedia. Penunjuk halaman gambar pada notebook proyek (hlm. 1111, 1112, 1113, 1115, 1118) tidak diverifikasi oleh catatan ini.
5. **Konvensi tanda $\sigma_n$ pada Chang (2024).** Teks Chang menyebut tensor tereduksi diskalakan dengan $\sigma_1=1$ dan $\sigma_3=-1$ tanpa menyatakan secara eksplisit apakah kompresi bernilai positif. Konvensi kompresi positif ditegaskan pada Vavryčuk (2014, Pers. 14) dan konsisten dengan Pers. (6)–(16) Chang (lihat §4.2 dan §6 di bawah).


## **2. Research Background**

### **2.1 Mekanisme fokus dan dua bidang nodal**

**[Paper §1]** Mekanisme fokus menggambarkan deformasi batuan di sekitar bidang sesar yang bergeser. Orientasinya dinyatakan melalui sumbu kompresi (*P*) dan tarik (*T*). Informasi geometri (strike dan dip) serta kinematika (rake) diperoleh dengan menentukan sepasang bidang nodal yang saling tegak lurus dan membagi dua sumbu deformasi. Salah satu bidang nodal adalah bidang sesar, sedangkan yang lain adalah **bidang bantu (*auxiliary plane*)** yang tidak bermakna geologis.

### **2.2 Ambiguitas pemilihan bidang sesar**

**[Paper §1]** Pergeseran sepanjang salah satu bidang nodal menghasilkan sinyal deformasi yang identik, sehingga bidang sesar sebenarnya tidak dapat dibedakan dari mekanisme fokus saja. Biasanya ambiguitas diselesaikan dengan data independen seperti struktur geologi atau jejak permukaan sesar. Geometri sesar bawah permukaan juga dapat diperoleh dari deformasi permukaan atau sebaran gempa susulan, tetapi cara ini hanya layak untuk gempa cukup besar. Ketika kedua sumber itu tidak tersedia, mekanisme fokus adalah satu-satunya jalan.

### **2.3 Mengapa informasi medan tegasan relevan**

**[Paper §1]** Kebutuhan menyelesaikan ambiguitas ini menguat ketika mekanisme fokus dipakai untuk menginversi medan tegasan kerak. Metode inversi tegasan awalnya dikembangkan untuk data *fault-slip* lapangan (Angelier, 1979) lalu diperluas ke mekanisme fokus yang bidang sesarnya tidak diketahui (Michael, 1984; Hardebeck dan Michael, 2006). Pemilihan bidang yang salah mengganggu hasil: studi kontrol Michael (1987) dan Vavryčuk (2014) menunjukkan orientasi tegasan relatif tidak sensitif terhadap pemilihan bidang, sedangkan rasio bentuk tegasan $R$ dapat terdistorsi parah.

### **2.4 Dua pendekatan yang dibandingkan**

**[Paper §1]**

- **Pendekatan kinematik:** bidang dipilih agar sudut selisih (*misfit angle*) antara arah slip teramati dan arah tegasan geser maksimum minimum, berdasarkan hipotesis Wallace–Bott (Gephart dan Forsyth, 1984; Michael, 1987).
- **Pendekatan geomekanik:** bidang yang lebih tidak stabil (*unstable*) pada keadaan tegasan hasil inversi dipilih (Lund dan Slunga, 1999; Vavryčuk, 2014). Parameter instabilitas menyatakan tingkat tegasan geser pada kedua bidang relatif terhadap keadaan kritis.

Artikel menyebut bahwa studi terdahulu (Vavryčuk, 2014; Martínez-Garzón dkk., 2016a) mendapatkan pemilihan bidang yang benar sekitar 70–80% pada data berkebisingan rendah ketika kriteria instabilitas dibandingkan dengan *misfit-angle*.


## **3. Research Objectives**

**[Paper Summary dan §1]**

1. Menguji tiga metode pemilihan bidang sesar dari dua bidang nodal, yang diimplementasikan di dalam inversi tegasan linear iteratif: **misfit-angle**, **instability**, dan **slip-tendency**.
2. Menilai ketepatan ketiganya pada tiga jenis data yang bidang sesarnya diketahui: **sintetik**, **simulasi dari pengukuran *fault-slip* lapangan**, dan **mekanisme fokus gempa sebenarnya**.
3. Meneliti pengaruh variasi tekanan pori (hingga 60% dari tegasan utama minimum efektif pada skenario utama) yang mengaktifkan bidang berorientasi beragam.
4. Memahami **mengapa** sebagian bidang salah dipilih, dengan menelaah rasio instabilitas (*IR*) antara kedua bidang nodal.
5. Menerapkan metode instabilitas pada gempa terinduksi Pohang 2016–2017 untuk menunjukkan bahwa sesar bawah permukaan dapat dicitrakan hanya dari informasi mekanika sesar (tegasan dan mekanisme fokus).

Cara metode membedakan dua bidang nodal: untuk setiap kejadian, kedua bidang dievaluasi pada keadaan tegasan hasil inversi, dan bidang dengan nilai parameter pemilihan lebih tinggi (instabilitas atau *slip tendency*) atau selisih arah slip lebih kecil (*misfit angle*) dipilih sebagai sesar. Pemilihan dan inversi saling bergantung sehingga dijalankan berulang (§7).


## **4. Theoretical Foundation**

### **4.1 Earthquake Focal Mechanism**

**[Paper §1; Gbr. 2]** Setiap bidang nodal ditentukan oleh *strike*, *dip*, dan *rake*. Dua bidang nodal bersifat saling tegak lurus dan menghasilkan sinyal radiasi yang sama. Pada data uji, bidang bantu dihitung dari data *fault-slip* (strike, dip, rake) bidang sesar yang diketahui, sehingga pasangan nodal lengkap terbentuk (§3, Gbr. 2b dan 2e).

**[Catatan, hubungan geometri]** Jika $\mathbf{n}$ adalah normal bidang dan $\mathbf{s}$ arah slip, bidang bantu memiliki normal $\mathbf{s}$ dan slip $\mathbf{n}$. Hubungan ini standar dalam seismologi (Aki dan Richards, 2002), dan tidak dituliskan dalam bentuk vektor pada artikel.

### **4.2 Stress Tensor**

**[Paper §2.1, Pers. (1)]** Keadaan tegasan di kedalaman dapat dinyatakan sebagai jumlah tegasan rerata (isotropik) dan tegasan deviatorik. Inversi mencari komponen deviatorik. Untuk satu bidang dengan normal $\mathbf{n}$ (vektor satuan), traksi $\mathbf{t}$, tegasan normal $\sigma_n$, dan tegasan geser $\boldsymbol{\tau}$ adalah:

$$
\mathbf{t}=\boldsymbol{\sigma}\mathbf{n}
$$

$$
\sigma_n=\mathbf{n}^{T}\boldsymbol{\sigma}\mathbf{n}
$$

$$
\boldsymbol{\tau}=\mathbf{t}-\sigma_n\mathbf{n}
$$

Pers. (1) artikel menuliskan ketiganya dalam satu baris: $|\tau|\vec{\tau}=\vec{T}-\sigma_n\vec{n}=\boldsymbol{\sigma}\vec{n}-(\boldsymbol{\sigma}\vec{n}\cdot\vec{n})\vec{n}$, dengan $\vec{T}$ sebagai traksi. Notasi $\mathbf{t}$ pada dokumen ini setara dengan $\vec{T}$ pada artikel.

| Simbol | Makna fisis |
|---|---|
| $\boldsymbol{\sigma}$ | tensor tegasan 3×3, simetris |
| $\mathbf{n}$ | vektor normal satuan bidang |
| $\mathbf{t}$ | vektor traksi (gaya per satuan luas) pada bidang |
| $\sigma_n$ | tegasan normal: komponen traksi tegak lurus bidang |
| $\boldsymbol{\tau}$ | vektor tegasan geser: komponen traksi sejajar bidang |
| $\tau=\|\boldsymbol{\tau}\|$ | magnitudo tegasan geser |

**Tiga tegasan utama.** Tensor yang diperoleh umumnya memiliki enam komponen pada sistem koordinat kartesius sembarang (NED atau ENU). Setelah ditransformasikan ke sumbu utama, ia menghasilkan empat parameter bebas: orientasi tiga tegasan utama ($\sigma_1$ maksimum, $\sigma_2$ menengah, $\sigma_3$ minimum) dan rasio $R$ (§2.1).

**Bentuk pada sumbu utama.** Dengan $n_1,n_2,n_3$ sebagai cosinus arah normal terhadap sumbu $\sigma_1,\sigma_2,\sigma_3$, Pers. (9)–(10) artikel menyatakan $\tau$ dan $\sigma_n'$ secara eksplisit:

$$
\sigma_n'=\sigma_3'\left(n_1^2\frac{\sigma_1'}{\sigma_3'}+n_2^2\frac{\sigma_2'}{\sigma_3'}+n_3^2\right)
$$

$$
\tau=\sigma_3'\sqrt{\left(n_1\frac{\sigma_1'}{\sigma_3'}\right)^2+\left(n_2\frac{\sigma_2'}{\sigma_3'}\right)^2+n_3^2-\left(\frac{\sigma_n'}{\sigma_3'}\right)^2}
$$

dengan tanda prima menunjukkan tegasan efektif (tegasan total dikurangi tekanan pori), yang pada artikel bernilai positif kompresif.

### **4.3 Wallace–Bott Hypothesis**

**[Paper §1 dan §2.1]** Hipotesis Wallace–Bott (Wallace, 1951; Bott, 1959) menyatakan arah slip pada bidang sejajar dengan vektor tegasan geser maksimum pada bidang tersebut. Artikel menyebutnya premis dasar sebagian besar teknik inversi tegasan. Dua asumsi tambahan untuk inversi: seluruh sesar teraktivasi pada keadaan tegasan yang seragam, dan seluruhnya bergeser searah vektor tegasan geser maksimum (Angelier, 1979).

**[Catatan, tanda slip]** Artikel tidak mendiskusikan tanda vektor slip terhadap $\boldsymbol{\tau}$. Pada implementasi proyek, tanda ini ditetapkan eksplisit (§12): untuk tegasan kompresi positif dan normal menunjuk ke *hanging wall*, slip *hanging wall* sejajar dengan $-\boldsymbol{\tau}$.

### **4.4 Stress Ratio**

**[Paper §2.1, Pers. (2)]**

$$
R=\frac{\sigma_1-\sigma_2}{\sigma_1-\sigma_3}
$$

$R\in[0,1]$ menyatakan besar relatif $\sigma_2$ terhadap selisih tegasan maksimum ($\sigma_1-\sigma_3$). $R=0$ berarti $\sigma_2=\sigma_1$ dan $R=1$ berarti $\sigma_2=\sigma_3$. Pada tensor tereduksi ($\sigma_1=1$, $\sigma_3=-1$), $\sigma_2=1-2R$ (Vavryčuk, 2014, Pers. 14). Artikel mencatat bahwa $R$ tidak dipengaruhi tekanan pori (§2.2), dan inversi hanya memulihkan orientasi tegasan serta $R$, bukan magnitudo absolut.

**[Paper §5.1]** Pada uji sintetik, kesalahan pemilihan bidang yang besar menyebabkan $R$ cenderung diremehkan (nilai $R$ lebih kecil dari acuan), terutama bila acuan $R\ge0{,}5$ (lihat §10.6).


## **5. Linear Stress Inversion**

**[Paper §2.1]** Artikel memakai inversi linear Michael (1984), bukan pencarian grid (Gephart dan Forsyth, 1984), karena inversi linear memungkinkan algoritma pemilihan bidang yang berbeda diimplementasikan dengan efisien secara komputasi.

**Hubungan tensor tegasan, normal bidang, dan arah slip.** Untuk $m$ data *fault-slip* tersedia $m$ persamaan berbentuk Pers. (1). Karena tensor memiliki beberapa komponen bebas, banyak persamaan diperlukan sekaligus.

**Asumsi besar traksi geser.** Inversi linear mengasumsikan semua sesar diaktifkan oleh tegasan geser yang cukup serupa, sehingga $|\tau|$ dapat dianggap konstan dan lazim dinormalisasi menjadi satu (karena yang diinversi adalah tegasan deviatorik yang tidak berskala magnitudo absolut; Michael, 1984). Artikel mengutip Beaucé dkk. (2022): hasil inversi dengan asumsi geser konstan cukup sebanding dengan hasil yang mengestimasi tegasan dan besar geser variabel.

**Penyusunan sistem linear.** Artikel tidak mencetak ulang matriksnya. Bentuk eksplisit diberikan Vavryčuk (2014, Pers. 5–9), dengan arah geser dan slip diidentifikasi, $\tau=1$:

$$
\mathbf{A}\,\mathbf{t}=\mathbf{s}
$$

di sini $\mathbf{t}=(\tau_{11},\tau_{12},\tau_{13},\tau_{22},\tau_{23})^{T}$ adalah vektor lima komponen tensor, $\mathbf{A}$ matriks $3\times5$ yang dibentuk dari komponen normal bidang (Vavryčuk, 2014, Pers. 8), dan $\mathbf{s}$ vektor slip satuan. Untuk $K$ gempa, terdapat $3K$ persamaan untuk lima komponen. Kondisi $\mathrm{Tr}(\boldsymbol{\sigma})=0$ (Pers. 2 pada Vavryčuk) menyisakan lima parameter bebas. Solusi memakai invers umum norma-L2 (kuadrat terkecil): $\mathbf{t}=\mathbf{A}^{-g}\mathbf{s}$.

**Estimasi dan regresi.** Menurut Chang (§2.1), tensor optimal ditemukan melalui regresi yang meminimalkan selisih $|\tau|-1$.

**Eigen-dekomposisi.** Tensor hasil, setelah diubah ke sumbu utama, memberikan tiga orientasi tegasan utama (eigenvektor) dan $R$ dari Pers. (2) (eigenvalue).


## **6. Fault Instability Analysis**

**[Paper §2.2]** Instabilitas didefinisikan secara konseptual (Lund dan Slunga, 1999):

$$
I=\tau-\tau_c \qquad \text{(Pers. 3)}
$$

dengan $\tau$ tegasan geser pada bidang nodal dan $\tau_c$ tegasan geser kritis yang harus dilampaui agar bidang tergelincir, yang menurut hukum gesekan Coulomb:

$$
\tau_c=c+\mu(\sigma_n-P) \qquad \text{(Pers. 4)}
$$

dengan $c$ kohesi, $\mu$ koefisien gesek, dan $P$ tekanan pori. Vavryčuk (2014) memodifikasi Pers. (3) untuk tensor tereduksi yang diskalakan $\sigma_1=1$ dan $\sigma_3=-1$:

$$
I=\frac{\tau-\mu(\sigma_n-1)}{\mu+\sqrt{1+\mu^2}} \qquad \text{(Pers. 5)}
$$

| Simbol | Makna |
|---|---|
| $I$ | instabilitas; pada Pers. (5) berkisar 0 sampai 1 |
| $\tau$ | magnitudo tegasan geser pada bidang, dihitung dari tensor tereduksi |
| $\sigma_n$ | tegasan normal pada bidang, dari tensor tereduksi |
| $\mu$ | koefisien gesek |
| 1 pada $(\sigma_n-1)$ | konsekuensi normalisasi $\sigma_1=1$ |

**Normalisasi tegasan.** Tensor harus direduksi lebih dulu ke $\sigma_1=1$ dan $\sigma_3=-1$ sehingga nilai $I$ tidak bergantung pada magnitudo absolut. Pada bentuk ini, $I$ hanya bergantung pada $\mu$, $R$, dan orientasi bidang terhadap sumbu utama (Vavryčuk, 2014).

**Interpretasi nilai $I$.** $I=0$ adalah bidang paling stabil dan $I=1$ paling tidak stabil. Secara grafis pada diagram Mohr, $I$ adalah jarak dari $\sigma_1$ ke kriteria gesekan Coulomb (Gbr. 1a). Bidang dengan $I$ lebih tinggi dipilih sebagai sesar.

**Verifikasi konvensi tanda.**

- Vavryčuk (2014, Pers. 14–18) menyatakan bahwa dengan skala $\sigma_1=1$, $\sigma_2=1-2R$, $\sigma_3=-1$, nilai positif berarti **kompresi**. Dengan skala itu bidang optimal memiliki $\tau_c=1/\sqrt{1+\mu^2}$ dan $\sigma_c=-\mu/\sqrt{1+\mu^2}$, yang membuat $I=1$ tepat pada bidang tersebut (diperiksa secara aljabar pada catatan ini).
- Dalam bentuk sumbu utama (Vavryčuk, 2014, Pers. 17–18): $\sigma_n=n_1^2+(1-2R)n_2^2-n_3^2$ dan $\tau=\sqrt{n_1^2+(1-2R)^2n_2^2+n_3^2-\sigma_n^2}$.
- Konsistensi internal pada Chang: untuk $\mu=0{,}6$, $(\sqrt{\mu^2+1}+\mu)^2\approx3{,}119$. Pers. (16) memberikan $\Delta P/\sigma_3'\approx0{,}31$ untuk $I=0{,}9$, $0{,}62$ untuk $I=0{,}8$, dan $1{,}00$ untuk $I=0{,}68$, sesuai nilai 0,3, 0,6, dan 1,0 yang dilaporkan pada §3 dan §5.2 (dihitung ulang pada catatan ini).

**Hubungan dengan tekanan pori (Pers. 14–16).** Jika tekanan pori naik sebesar $\Delta P$ dari kondisi ambien seragam, $\tau_c=c+\mu(\sigma_n'-\Delta P)$ (Pers. 14), sehingga kekuatan sesar turun dan bidang berorientasi beragam teraktivasi. Dengan kohesi diabaikan, $I=1$ sesuai $\tau_c=\mu\sigma_n'$ dan $I=0$ sesuai $\tau_c=\mu(\sigma_n'-\sigma_1')$, sehingga:

$$
\Delta P=(1-I)\sigma_1' \;\;\text{(Pers. 15)},\qquad
\frac{\Delta P}{\sigma_3'}=(1-I)\left(\sqrt{\mu^2+1}+\mu\right)^2 \;\;\text{(Pers. 16)}
$$

**Dua kriteria pembanding.**

- *Misfit-angle*: sudut antara arah slip teramati dan arah tegasan geser maksimum hasil inversi pada bidang. Bidang dengan sudut lebih kecil dipilih. Algoritma ini sama dengan SATSI/MSATSI.
- *Slip-tendency* (Pers. 6, Morris dkk., 1996):

$$
T_s=\frac{\tau}{\sigma_n-P}
$$

Berbeda dengan dua metode lain, $T_s$ memerlukan magnitudo absolut tegasan efektif. Artikel mengasumsikan keadaan tegasan efektif dibatasi gesekan sesar yang berorientasi optimal (Townend dan Zoback, 2000):

$$
\frac{\sigma_1'}{\sigma_3'}=\left(\sqrt{\mu^2+1}+\mu\right)^2,\quad
\frac{\sigma_2'}{\sigma_3'}=(1-R)\left(\sqrt{\mu^2+1}+\mu\right)^2+R
$$

(Pers. 7–8), sehingga dengan $\sigma_3'=1$: $\sigma_1'=(\sqrt{\mu^2+1}+\mu)^2$, $\sigma_2'=(1-R)(\sqrt{\mu^2+1}+\mu)^2+R$, $\sigma_3'=1$ (Pers. 11–13). $T_s$ menjadi fungsi $\mu$ dan $R$ saja. Pada kedua metode geomekanik, $\mu=0{,}6$ dipakai konstan pada seluruh uji. Artikel mencatat urutan relatif nilai kedua bidang jarang berbalik untuk $\mu$ pada kisaran khas 0,5–0,8.


## **7. Iterative Fault Plane Selection**

**[Paper §2.2]** Karena bidang sesar tidak diketahui sebelumnya, artikel mengikuti strategi iteratif tiga langkah Vavryčuk (2014):

1. **Pilihan awal.** Keadaan tegasan awal diperoleh dari inversi bidang nodal yang **dipilih acak** pada tiap mekanisme fokus.
2. **Inversi dan evaluasi.** Parameter pemilihan kedua bidang nodal dihitung dan dibandingkan pada keadaan tegasan tersebut untuk mencari kandidat bidang sesar. Pada metode instabilitas, $I$ kedua bidang dihitung dan bidang dengan $I$ lebih tinggi dipilih.
3. **Inversi ulang.** Bidang terpilih diinversi untuk memperoleh keadaan tegasan yang diperbarui.

Langkah 2 dan 3 diulang sampai hasil inversi konvergen dan bidang terpilih pada seluruh mekanisme fokus tidak berubah.

**Kriteria penghentian menurut paper:** perubahan pilihan bidang menjadi nol (kumpulan bidang terpilih tetap) bersamaan dengan konvergensinya hasil tegasan. Dalam teks yang diperiksa, artikel **tidak** membahas batas iterasi, deteksi siklus, atau pengujian kepekaan terhadap inisialisasi acak. Untuk Vavryčuk (2014, §7), prosedur konvergen setelah tiga sampai empat iterasi pada uji numeriknya.

**[Catatan]** Konvergensi menjamin kestabilan pilihan, bukan kebenarannya. Hal ini selaras dengan temuan paper bahwa sebagian bidang tetap salah pilih walau iterasi selesai (§4.4).


## **8. Instability Ratio (IR)**

**[Paper §4.4, Pers. (17)]**

$$
IR=\frac{I_{\text{fault}}}{I_{\text{aux}}}
$$

dengan $I_{\text{fault}}$ instabilitas bidang terpilih (sesar) dan $I_{\text{aux}}$ instabilitas bidang pasangannya. Karena metode memilih bidang ber-$I$ lebih tinggi, $IR>1$ selalu. Nilai $IR$ mendekati 1 berarti kedua bidang hampir sama tidak stabilnya, sehingga pemilihan tidak tegas.

**Motivasi.** Pada uji paper, bidang sesar dan bidang bantu sering tertukar ketika instabilitas keduanya mirip (§4.4). Karena bidang sesar diketahui pada data uji, kondisi saat metode keliru dapat ditelusuri.

**Temuan empiris (Gbr. 10 dan 11):**

| Kondisi | Hasil terkait IR pada kesalahan pemilihan |
|---|---|
| Sintetik, variasi tekanan pori rendah ($\Delta P/\sigma_3'=0{,}3$) | $IR<1{,}4$ dan sebagian besar dekat 1 |
| Dataset simulasi dan nyata | $IR<1{,}4$ |
| Sintetik, variasi tekanan pori tinggi ($\Delta P/\sigma_3'=0{,}6$) | batas atas naik menjadi 1,6 |
| Pohang PX-2 (31 gempa) | 22 pilihan benar ber-$IR$ 1,0–1,8; 9 pilihan salah ber-$IR$ 1,0–1,3, sehingga semua yang ber-$IR>1{,}3$ benar |

Jumlah pilihan salah turun tajam seiring naiknya $IR$ dan akhirnya hilang pada nilai $IR$ yang bergantung pada tingkat variasi tekanan pori. Penulis menyimpulkan bahwa $IR\approx1{,}4$ tampak sebagai batas atas yang wajar bagi sebagian besar bidang salah, kecuali kondisi tekanan pori sangat bervariasi.

**Bukan batas universal.** Pernyataan ini ditegaskan oleh penulis sendiri lewat tiga cara: (i) batas atas bergeser menjadi 1,6 pada variasi tekanan pori tinggi, (ii) batas pada kasus Pohang adalah 1,3, dan (iii) banyak bidang yang dipilih benar tetap berada pada rentang $IR$ rendah, sehingga ambiguitas tetap ada di sana. Sebaliknya, kemungkinan bidang benar tinggi ketika $IR$ cukup besar (misalnya $>1{,}4$), karena $I$ bidang terpilih jauh melampaui bidang pasangannya. Artikel (Summary) menyatakan batas $\sim$1,4 dapat meningkatkan kemampuan mengidentifikasi sesar seismik bawah permukaan.


## **9. Experimental Design**

Bagian ini hanya memuat desain eksperimen **paper**. Eksperimen notebook dibahas terpisah di Bagian 12.

### **9.1 Tiga jenis dataset (§3)**

| Jenis data | Deskripsi | Jumlah |
|---|---|---|
| **Sintetik** | Prosedur Vavryčuk (2015) dan Martínez-Garzón dkk. (2016a): tegasan (tiga orientasi dan $R$) ditetapkan, sesar yang akan tergelincir menurut Coulomb dibangkitkan, slip dibuat sejajar tegasan geser maksimum dengan noise, bidang bantu dihitung | 40–50 sesar per dataset |
| **Simulasi dari pengukuran *fault-slip* lapangan** | Central Crete (Angelier, 1979), Lodève (Etchecopar dkk., 1981), Central Crete (Angelier dkk., 1982); bidang bantu dihitung. Hanya data monofase | 3 dataset (jumlah kejadian per dataset: tidak terverifikasi, tertera pada Tabel S3–S5) |
| **Mekanisme fokus gempa nyata** | Gempa terinduksi Pohang 2016–2017 (Korea Selatan) saat stimulasi hidrolik geotermal; solusi dari polaritas gelombang-P pertama | 53 mekanisme; 31 terkait sumur PX-2 (bidang sesar diketahui) dan 22 terkait PX-1 |

### **9.2 Parameter desain data sintetik (§3, Gbr. 2)**

| Aspek | Desain |
|---|---|
| Rezim tegasan | Normal (NF), strike-slip (SS), reverse (RF) menurut Anderson |
| Rasio tegasan | $R=0{,}2$; $0{,}5$; $0{,}8$ (9 kombinasi rezim × $R$) |
| Tekanan pori | Dua tingkat: $\Delta P/\sigma_3'=0{,}3$ ($I>0{,}9$) dan $0{,}6$ ($I>0{,}8$). Skenario ekstrem $\Delta P/\sigma_3'=1{,}0$ ($I>0{,}68$) pada §5.2 |
| Pemilihan sesar | 40–50 bidang dipilih acak dari yang memenuhi kriteria $I$ di atas pada diagram Mohr (Tabel S1 dan S2) |
| Noise | Acak seragam, kurang dari $\pm10^\circ$ pada strike, dip, dan rake. Setara kualitas mekanisme fokus yang ditentukan dengan jaringan rapat (Plenefisch dan Bonjer, 1997). Uji tambahan: kurang dari $\pm5^\circ$ |
| Koefisien gesek | $\mu=0{,}6$ konstan pada semua uji |
| Rantai pengujian | Dua dataset contoh (50 mekanisme, normal, $R=0{,}5$; Gbr. 3). Pengulangan 100 dataset acak per kombinasi (Gbr. 4 dan 5), sehingga $9\times100\times2=1800$ dataset sintetik (Gbr. 9). Skenario ekstrem dan noise rendah: 1000 dataset masing-masing, dengan $R$ diacak antara 0,2 dan 0,8 (Gbr. 13) |

### **9.3 Metrik evaluasi**

- Persentase sesar yang dipilih benar pada setiap dataset (histogram Gbr. 4, 5, 13).
- Distribusi $IR$ untuk pilihan benar dan salah (Gbr. 10).
- Pengaruh persentase sesar benar pada hasil tegasan: **sudut rotasi 3D (sudut Kagan, 1991)** antara orientasi tegasan hasil inversi dan acuan, serta selisih $R$ terhadap acuan (Gbr. 12). Keadaan acuan diperoleh dengan menginversi dataset yang memuat seluruh sesar benar.


## **10. Main Results and Findings**

### **10.1 Contoh dua dataset sintetik (§4.1, Gbr. 3)**

Rezim normal, $R=0{,}5$, 50 mekanisme.

| Variasi tekanan pori | Misfit-angle | Instability | Slip-tendency |
|---|---|---|---|
| $\Delta P/\sigma_3'=0{,}3$ | 70% | 88% | 86% |
| $\Delta P/\sigma_3'=0{,}6$ | 72% | 80% | 78% |

Selisih sudut misfit pada kedua bidang kecil: bidang sering dipilih hanya karena slipnya sedikit lebih sejajar dengan tegasan geser, terutama pada data berkebisingan. Metode instabilitas dan *slip-tendency* memisahkan bidang sesar dan bantu cukup baik berdasarkan orientasinya. Artikel mencatat bahwa hasil Gbr. 3 hanya berlaku untuk dataset tersebut, sehingga pengujian diulang 100 kali.

### **10.2 Pengulangan 100 dataset (Gbr. 4 dan 5)**

- **$\Delta P/\sigma_3'=0{,}3$ (Gbr. 4):** misfit-angle umumnya kurang efektif: kurang dari 50% benar untuk $R=0{,}2$, naik menjadi 60–90% untuk $R=0{,}8$ pada semua rezim. Instabilitas dan *slip-tendency* memilih benar lebih dari 70% (kebanyakan 80–100%) pada semua keadaan tegasan, dengan kinerja yang sebanding.
- **$\Delta P/\sigma_3'=0{,}6$ (Gbr. 5):** akurasi instabilitas dan *slip-tendency* turun sedikit, umumnya 60–100%. Keduanya sebanding pada $R=0{,}2$ dan $0{,}5$, tetapi instabilitas jelas lebih baik daripada *slip-tendency* untuk $R=0{,}8$. Misfit-angle tetap tidak efektif untuk $R=0{,}2$ dan $0{,}5$, tetapi cukup baik pada $R=0{,}8$, bahkan lebih baik dibanding $\Delta P$ rendah, karena slip diberi noise sama pada kedua kasus sementara orientasi bidang menjadi lebih tersebar.

### **10.3 Dataset simulasi dari fault-slip lapangan (§4.2, Gbr. 6)**

Seluruh dataset berupa sesar normal curam dengan hasil inversi rezim sesar normal ($\sigma_1$ hampir vertikal) pada ketiga metode, dan orientasi $\sigma_2$ hampir identik antar metode.

| Metode | Sesar benar |
|---|---|
| Instability | 89–95% |
| Slip-tendency | 84–92% |
| Misfit-angle | 47–71% |

Pada dataset (a) dan (b), nilai $R$ hasil misfit-angle jauh lebih rendah daripada dua metode lain.

### **10.4 Gempa nyata Pohang PX-2 (§4.3, Gbr. 8)**

- Dari 31 gempa terkait PX-2 (bidang sesar diketahui: strike N214°E, dip 43°BL), misfit-angle, instabilitas, dan *slip-tendency* memilih benar masing-masing 20, 22, dan 22 sesar (instabilitas dan *slip-tendency*: 71%).
- Orientasi tegasan hampir identik: $\sigma_1$ horizontal E–W; $R=0{,}70$; $0{,}83$; dan $0{,}85$ (urut misfit-angle, instabilitas, slip-tendency).
- Penulis memperkirakan $\Delta P/\sigma_3'\approx0{,}40\pm0{,}15$ pada Pohang (tegasan vertikal sekitar 100 MPa, tekanan hidrostatik sekitar 39 MPa, kelebihan tekanan pori maksimum 24 ± 9 MPa dari Terakawa dkk., 2020 dengan $\mu=0{,}6$). Akurasi 71% lebih rendah dari kasus sintetik dan simulasi, yang menurut penulis mungkin terkait variasi tekanan pori.

### **10.5 Perbandingan instabilitas dan slip-tendency (Gbr. 9)**

Dari 1800 dataset sintetik ditambah dataset simulasi dan nyata, 69% titik berada pada garis diagonal (kinerja sama), instabilitas lebih baik pada 30% kasus, dan *slip-tendency* lebih baik pada 2% kasus (dataset sintetik). Perbedaan menguat pada $\Delta P/\sigma_3'=0{,}6$: instabilitas lebih baik pada 43% dataset, dengan hingga 8–10 sesar benar tambahan dari 40–50. Penulis merekomendasikan metode instabilitas.

### **10.6 Pengaruh persentase sesar benar pada hasil tegasan (§5.1, Gbr. 12)**

- Orientasi tegasan relatif tidak sensitif terhadap pemilihan bidang: dengan sekitar 60% atau lebih sesar benar, orientasi tegasan hasil inversi konsisten dengan acuan (sekitar 10–20°) dan selisih $R$ dalam $\pm0{,}1$. Pada tiga dataset simulasi, orientasi konsisten dalam sekitar 10° pada 53–95% sesar benar.
- Sudut rotasi naik tajam di bawah 50% dan mencapai maksimum sekitar $90^\circ$ di bawah 40% (dua tegasan utama tertukar).
- Untuk $R\ge0{,}5$, $R$ cenderung diremehkan bila sesar benar kurang dari 60%, mencapai sekitar $-0{,}3$ di bawah 20%. Untuk $R\approx0{,}2$ selisih tetap sekitar $\pm0{,}1$. Pada dua kasus simulasi dengan 53% dan 58% sesar benar (metode misfit-angle), $R$ diremehkan sekitar $-0{,}2$.
- Pada variasi tekanan pori tinggi, sebaran lebih lebar, dan untuk $R\approx0{,}2$ rotasi tegasan sering besar bahkan dengan lebih dari 60% sesar benar. Penulis menyarankan kehati-hatian ketika tekanan pori sangat bervariasi.

### **10.7 Faktor yang memengaruhi kinerja (§5.2, Gbr. 13)**

- Variasi tekanan pori besar menurunkan kinerja metode geomekanik (instabilitas dan *slip-tendency*) karena orientasi sesar dan bidang bantu makin beragam, sehingga lebih banyak sesar salah ikut diinversi dan tensor menjadi bias (terutama $R$).
- Sebaliknya, kinerja misfit-angle membaik. Pada $\Delta P/\sigma_3'=1{,}0$ (1000 dataset), instabilitas dan *slip-tendency* memilih benar sekitar 40–80%, sedangkan misfit-angle sekitar 60–90%. Dengan noise lebih rendah ($<\pm5^\circ$, $\Delta P/\sigma_3'=0{,}6$), kinerja metode geomekanik tidak berubah nyata, sedangkan puncak misfit-angle melampaui 90%. Misfit-angle sangat bergantung pada ketidakpastian mekanisme fokus.
- Kondisi $\Delta P/\sigma_3'=1{,}0$ disebut penulis sebagai kasus ekstrem.

### **10.8 Penerapan pada Pohang PX-1 dan PX-2 (§4.4, Gbr. 11)**

- **PX-2:** sekitar 70% sesar terpilih sejajar dalam lokasi dan orientasi, yang mengindikasikan satu sesar skala besar (Summary).
- **PX-1:** bidang sesar tidak diketahui. Lima bidang ber-$IR$ tinggi (1,44–1,75) dengan $I$ sekitar 0,95–1,0 (bidang pasangannya 0,54–0,69) memiliki strike rata-rata N234°E dan dip 48°BL (simpangan baku $\pm11^\circ$), sehingga dianggap tambalan sesar. Posisi bidang rata-rata ini berjarak kurang dari 40 m dari hiposenter kelima gempa, dengan rake $148^\circ\pm9^\circ$ (oblique-slip naik menganan). Pendekatan alternatif (*best-fit* terhadap hiposenter) menghasilkan N189°E/54°BL, yang berbeda nyata dari orientasi bidang individu, sehingga tidak dipakai.

### **10.9 Temuan utama menurut penulis**

1. Metode instabilitas paling baik: 60–100% sesar benar pada setiap dataset uji (Summary), asalkan variasi tekanan pori tidak sangat besar (hingga $\Delta P/\sigma_3'=0{,}6$).
2. *Slip-tendency* sedikit kurang akurat, terutama pada variasi tekanan pori tinggi dan $R$ tinggi.
3. Misfit-angle relatif tidak efektif, terutama pada data berkebisingan dan variasi tekanan pori rendah-sedang. Meski secara teoretis eksak untuk identifikasi sesar (Gephart, 1985), selisih sudut misfit pada kedua bidang tidak drastis, dan urutannya bisa terbalik oleh noise sekitar $\pm10^\circ$.
4. $IR\gtrsim1{,}4$ menandai pilihan yang sangat mungkin benar.
5. Informasi mekanika sesar (tegasan dan mekanisme fokus) saja dapat dipakai untuk mencitrakan sesar bawah permukaan (Pohang).


## **11. Strengths and Limitations**

### **11.1 Kelebihan**

**[Dinyatakan paper]**

- Dapat diterapkan hanya dengan mekanisme fokus; tidak butuh data permukaan atau gempa susulan (§1).
- Inversi linear efisien secara komputasi dan memungkinkan penggantian algoritma pemilihan bidang (§2.1).
- Menghasilkan penanda keandalan melalui $IR$, sehingga pilihan berkeyakinan tinggi dapat dipisahkan (§4.4).
- Orientasi tegasan relatif tangguh terhadap kesalahan pemilihan bidang, sampai sekitar 60% sesar benar (§5.1).
- Divalidasi pada tiga jenis data yang bidang sesarnya diketahui, termasuk satu kasus gempa nyata.

### **11.2 Keterbatasan yang dinyatakan penulis**

- Tegasan harus seragam dan data harus monofase; data polifase di luar cakupan (§3).
- Tegasan geser dianggap konstan, dan hanya tegasan deviatorik yang diinversi (tanpa magnitudo absolut) (§2.1).
- $\mu$ ditetapkan konstan 0,6 pada semua uji; metode instabilitas dan *slip-tendency* membutuhkan nilai $\mu$ (§2.2).
- *Slip-tendency* membutuhkan magnitudo tegasan efektif absolut, yang diperoleh dari asumsi batas gesekan (§2.2).
- Ketidakpastian tetap ada: hingga sekitar 40% sesar bisa salah pilih walau data berkualitas baik (§4.4).
- Kinerja metode geomekanik turun pada variasi tekanan pori besar; hasil tegasan perlu ditafsirkan hati-hati (§5.1 dan §5.2).
- Akurasi misfit-angle sangat bergantung pada noise mekanisme fokus (§5.2).
- Banyak sesar benar tetap berada pada $IR$ rendah, sehingga ambang $IR$ tidak menghilangkan ambiguitas (§4.4).
- Akurasi lebih rendah pada kasus nyata Pohang (71%) mungkin terkait variasi tekanan pori (§4.3).
- Ambang $IR\approx1{,}4$ berlaku kecuali tekanan pori sangat bervariasi (§4.4).

### **11.3 Interpretasi tambahan penulis catatan ini (bukan pernyataan paper)**

- **[Catatan]** Data sintetik paper mengikuti Wallace–Bott ideal ditambah noise acak, sehingga jarak ke data lapangan (slip heterogen, tegasan tidak seragam) belum diukur.
- **[Catatan, dari implementasi]** Pada eksperimen notebook, akurasi dibatasi oleh seberapa unik bidang sesar dibanding bidang bantunya (diukur lewat batas atas *oracle*, §12). Gagasan ini tidak dinyatakan dalam paper, tetapi sejalan dengan temuan paper bahwa hasil bergantung pada variasi tekanan pori dan $IR$.
- **[Catatan, dari implementasi]** Pada sebagian dataset notebook, misfit-angle konvergen ke solusi tegasan yang salah ($\sigma_1$ dan $\sigma_2$ tertukar). Hal ini tidak dilaporkan dalam teks paper yang diperiksa, tetapi sejalan dengan peringatan paper tentang sudut rotasi mendekati $90^\circ$ bila sesar benar sedikit.
- **[Catatan]** Konvergensi tidak sama dengan kebenaran; paper tidak mengevaluasi kepekaan terhadap inisialisasi acak.


## **12. Relevance to the Current Implementation**

**Cakupan dan batas klaim.** Implementasi Paper 1 adalah **implementasi dan adaptasi terbatas** metode Chang (2024) pada **data sintetik buatan sendiri**. Ia **bukan reproduksi lengkap** eksperimen paper. Hasil numerik notebook tidak boleh dikutip sebagai hasil Chang (2024), dan sebaliknya.

Rujukan notebook: `PAPER_1.ipynb` dan `REPORT_PAPER_1_LINEAR_STRESS_INVERSION_stereonet_berwarna.ipynb` versi revisi (satu konvensi fungsi, inisialisasi acak, ground truth terpisah).

| Aspek | Metode pada Chang (2024) | Implementasi Paper 1 | Perbedaan atau Keterangan |
|---|---|---|---|
| Data mekanisme fokus | Tiga jenis: sintetik, simulasi dari *fault-slip* lapangan, nyata (Pohang) | **Hanya sintetik**: satu rezim normal, tensor diag(30, 60, 100) pada NED ($R=0{,}571$), strike 0–360° dan dip 20–85° acak, $N=45$ (disapu 15–180) | Tidak ada data lapangan atau data gempa nyata. Rezim strike-slip dan reverse, serta variasi $R$, tidak diuji |
| Pembentukan pasangan nodal plane | Bidang bantu dihitung dari strike-dip-rake sesar yang diberi noise acak seragam $<\pm10^\circ$ | Bidang bantu dihitung dari normal dan slip sesar yang diberi noise **Gaussian** (simpangan baku $\eta$, utama 5°, disapu 0–15°); **urutan bidang 1/2 diacak** per kejadian; `true_fault` di berkas terpisah | Distribusi noise berbeda (Gaussian vs seragam), sehingga $\eta$ tidak setara dengan $\pm10^\circ$ |
| Aktivasi sesar dan tekanan pori | $\Delta P/\sigma_3'=0{,}3$ ($I>0{,}9$), $0{,}6$ ($I>0{,}8$), dan $1{,}0$ ($I>0{,}68$) | Tekanan pori **tidak dimodelkan**; wakilnya ambang aktivasi $I_{min}$ pada $I_{true}\ge I_{min}$ (utama 0,85; disapu 0,72–0,90) | Hanya proxy. $I_{min}=0{,}85$ terletak antara dua level paper dan dipilih setelah diagnostik, bukan dari paper |
| Linear stress inversion | Inversi linear Michael (1984), $|\tau|$ konstan dinormalisasi, kuadrat terkecil | Lima komponen basis tensor deviatorik, `lstsq`, $\|\tau\|=1$; sistem $(\mathbf I-\mathbf n\mathbf n^T)\boldsymbol\sigma\mathbf n=-\mathbf s$ | Setara secara prinsip. Tanda $-\mathbf s$ adalah konvensi implementasi (slip *hanging wall* sejajar $-\boldsymbol\tau$) yang tidak dibahas artikel |
| Estimasi tensor tegasan | Eigen-dekomposisi untuk tiga orientasi dan $R$ | `eigh`, urut menurun; tensor direduksi sebelum dibandingkan dengan tensor sebenarnya | Evaluasi galat memakai sudut per sumbu ($\sigma_1,\sigma_2,\sigma_3$) dan selisih $R$, **bukan sudut Kagan** 3D seperti Gbr. 12 |
| Fault instability | Pers. (5), tensor tereduksi $\sigma_1=1$, $\sigma_3=-1$, $I\in[0,1]$ | Pers. (5) sama, kompresi positif, **tanpa *clip*** ke $[0,1]$; seri ($<10^{-12}$) mempertahankan pilihan sebelumnya | Tanpa *clip* untuk mencegah bias terhadap bidang 1. $I$ bidang bantu dapat bernilai $\le0$ |
| Misfit-angle | Sudut antara slip teramati dan arah geser maksimum hasil inversi; sudut lebih kecil dipilih | Sudut antara slip prediksi ($-\hat{\boldsymbol\tau}$) dan slip teramati, bertanda (tanpa nilai mutlak) | Detail tanda tidak dijelaskan paper; setara secara prinsip |
| Slip-tendency | Pers. (6)–(13), tegasan efektif dengan $\sigma_3'=1$, $\mu=0{,}6$ | Tensor efektif dengan eigenvalue $(a,\,(1-R)a+R,\,1)$, $a=(\sqrt{\mu^2+1}+\mu)^2$, pada sumbu hasil inversi | Mengikuti Pers. (11)–(13). Tekanan pori tidak dimodelkan terpisah |
| Iterative fault plane selection | Inisialisasi acak, ulang sampai pilihan tidak berubah; tanpa pembahasan batas iterasi | Inisialisasi acak berseed terpisah; batas 30 iterasi; status `KONVERGEN`, `SIKLUS (periode p)`, `BELUM KONVERGEN`; *multi-start* 20 inisialisasi | Deteksi siklus dan *multi-start* adalah tambahan implementasi, tidak ada di paper |
| Instability Ratio | Pers. (17); $IR>1$; ambang empiris sekitar 1,4 | Pers. (17), penyebut $I_{aux}$ dibatasi minimal 0,01; akurasi dihitung terpisah untuk $IR<1{,}4$ dan $\ge1{,}4$ | Pembatasan penyebut diperlukan karena $I$ tidak di-*clip*; 1,4 hanya dipakai sebagai pembanding empiris |
| Eksperimen Monte Carlo | 100 dataset (40–50 sesar) × 9 keadaan tegasan × 2 level $\Delta P$ = 1800 dataset; tambahan 1000 dataset pada skenario ekstrem dan noise rendah | 100 dataset **satu konfigurasi** ($N=45$, $\eta=5^\circ$, $I_{min}=0{,}85$, satu rezim), ketiga metode memakai iterasi penuh | **Tidak mewakili** seluruh skenario paper (tanpa 9 rezim×$R$, tanpa dua level $\Delta P$, tanpa skenario ekstrem) |
| Pengujian pengaruh noise | Hanya dua kasus: noise $<\pm10^\circ$ (utama) dan $<\pm5^\circ$ pada $\Delta P/\sigma_3'=0{,}6$ (Gbr. 13b) | Sapuan $\eta\in\{0,2,5,8,10,15\}^\circ$, 20 replikasi tiap nilai; ditambah sapuan $N$, sapuan $I_{min}$, dan batas atas *oracle* | Sapuan noise, $N$, $I_{min}$, dan *oracle* adalah tambahan proyek, bukan eksperimen paper |
| Visualisasi stereonet | Gbr. 2c/2f: kutub sesar (putih) dan bantu (hitam); Gbr. 3, 6, 8: kutub terpilih dan alternatif | H.1, H.7, H.8.1, H.10, H.71: kutub nodal, kutub sesar vs bantu, kutub terpilih/alternatif, serta **peta kontur berwarna** instabilitas dan *slip-tendency* | Adaptasi konseptual. Keterangan Gbr. 3 tidak menyebut latar kontur berwarna, dan tampilan gambar tidak dapat diperiksa tanpa PDF (§1.1). Peta kontur sebaiknya dianggap tambahan proyek |
| Diagram Mohr / beachball | Gbr. 1 dan 2: Mohr dan mekanisme fokus | H.7 (Mohr dengan garis $I=1$ dan ambang $I_{min}$) dan H.71 (beachball) | Adaptasi; garis ambang $I_{min}$ khas proyek |

### **12.1 Hal-hal yang harus dijaga**

1. **Data proyek adalah data sintetis** buatan sendiri. Angka akurasi tidak mewakili kinerja pada data nyata.
2. **Eksperimen Monte Carlo** memakai konfigurasi yang diterapkan notebook, bukan otomatis mewakili seluruh skenario Chang (2024).
3. **Visualisasi yang menyerupai gambar paper** (adaptasi Gbr. 2, 3, 4, 6, 9) adalah adaptasi konseptual, bukan reproduksi.
4. **Gbr. 6** (Central Crete dan Lodève) dan **Pohang (Gbr. 7, 8, 11)** **tidak direproduksi**: datanya (Tabel S3–S6) tidak tersedia pada berkas proyek.
5. **Gbr. 12 dan 13** (sudut Kagan terhadap persentase sesar benar; skenario ekstrem dan noise rendah) tidak diimplementasikan.

### **12.2 Hasil notebook (hanya untuk konteks; bukan hasil paper)**

Pada konfigurasi notebook (seed 42), akurasi instabilitas 88,9% pada satu dataset utama dan rerata 85,0% pada 100 dataset; batas atas *oracle* sekitar 86–87%. Akurasi pada $I_{min}=0{,}72$ hanya sekitar 60% dan sama dengan batas atas *oracle*. Kelompok $IR\ge1{,}4$ benar 99,4% dan $IR<1{,}4$ benar 75,2%. Angka-angka ini hanya bermakna untuk konfigurasi tersebut dan tidak dapat dibandingkan langsung dengan angka paper karena desain data, distribusi noise, dan ukuran eksperimen berbeda.


## **13. Key Takeaways**

1. **Masalah:** dua bidang nodal menghasilkan sinyal identik, sehingga bidang sesar harus dipilih lewat informasi tambahan. Chang (2024) mengujinya lewat inversi tegasan linear iteratif.
2. **Metode:** inversi linear Michael (asumsi $|\tau|$ konstan, kuadrat terkecil) dipasangkan dengan pemilihan bidang iteratif. Pilihan awal acak, lalu inversi dan pemilihan diulang sampai pilihan tidak berubah.
3. **Instabilitas:** $I=\dfrac{\tau-\mu(\sigma_n-1)}{\mu+\sqrt{1+\mu^2}}$ pada tensor tereduksi $\sigma_1=1$, $\sigma_3=-1$ (Pers. 5). Bidang ber-$I$ lebih tinggi dipilih; $I\in[0,1]$.
4. **Hasil:** instabilitas terbaik (60–100% sesar benar pada semua dataset uji), *slip-tendency* sedikit di bawahnya (terutama pada tekanan pori sangat bervariasi dan $R$ tinggi), dan misfit-angle paling lemah kecuali variasi tekanan pori sangat besar.
5. **IR:** $IR=I_{fault}/I_{aux}>1$. Pada uji paper, pilihan salah hampir seluruhnya berada di bawah sekitar 1,4 (batas 1,6 pada tekanan pori tinggi, dan 1,3 pada Pohang). Ini kecenderungan empiris, bukan batas universal.
6. **Tegasan relatif tangguh:** dengan sekitar 60% atau lebih sesar benar, orientasi tegasan dan $R$ kuat; di bawah sekitar 40% dua tegasan dapat tertukar dan $R$ cenderung diremehkan.
7. **Asumsi dan keterbatasan:** tegasan seragam, data monofase, $\mu$ tetap 0,6, tekanan pori heterogen menurunkan keandalan metode geomekanik, dan ketidakpastian sekitar 40% tetap ada.
8. **Implementasi Paper 1** adalah adaptasi terbatas pada data sintetik; hasil notebook tidak boleh dicampur dengan hasil paper, dan eksperimen lapangan serta Pohang belum direproduksi.


## **14. References**

Referensi utama:

- Chang, C. (2024). Identifying subsurface fault planes via a stress inversion of earthquake focal mechanisms. *Geophysical Journal International*, 236(2), 1106–1124. https://doi.org/10.1093/gji/ggad474

Referensi pendukung yang digunakan langsung pada catatan ini:

- Vavryčuk, V. (2014). Iterative joint inversion for stress and fault orientations from focal mechanisms. *Geophysical Journal International*, 199, 69–77. https://doi.org/10.1093/gji/ggu224 (dibaca langsung; dipakai untuk konvensi tanda tegasan, bentuk eksplisit sistem linear, dan Pers. 14–18).
- Michael, A. J. (1984). Determination of stress from slip data: Faults and folds. *Journal of Geophysical Research*, 89(B13), 11517–11526.
- Aki, K., dan Richards, P. G. (2002). *Quantitative Seismology* (edisi ke-2). University Science Books. (konvensi strike-dip-rake pada implementasi).
- Wallace, R. E. (1951). Geometry of shearing stress and relation to faulting. *The Journal of Geology*, 59(2), 118–130.
- Bott, M. H. P. (1959). The mechanics of oblique slip faulting. *Geological Magazine*, 96(2), 109–117.

Referensi yang hanya dikutip melalui Chang (2024) (tidak dibaca langsung): Angelier (1979); Gephart dan Forsyth (1984); Lund dan Slunga (1999); Morris dkk. (1996); Townend dan Zoback (2000); Beaucé dkk. (2022); Martínez-Garzón dkk. (2016a); Terakawa dkk. (2020); Woo dkk. (2019); Lee dkk. (2019); Kagan (1991); Plenefisch dan Bonjer (1997). Rincian bibliografi lengkapnya dapat ditelusuri pada daftar referensi artikel Chang (2024) (bagian yang tidak terbaca pada pengambilan teks).

---

# **PAPER 2: Magnetic Radial Inversion for 3-D Source Geometry Estimation**

> **Status sumber (baca dahulu).** File PDF asli paper **tidak tersedia** di workspace pada saat catatan ini disusun (2026-12-07). Karena itu setiap klaim ditandai menurut asal informasinya:
>
> - **[Cap]** = terverifikasi dari caption dan gambar paper (Fig. 1–7) pada empat gambar halaman yang diunggah pengguna. Cakupannya terbatas pada gambar-gambar tersebut.
> - **[Skills]** = berasal dari bagian *Skills* di `PAPER_2.ipynb`, yaitu ringkasan pemahaman pengguna atas paper. Ini sumber sekunder dan **belum dicocokkan dengan teks paper**. Beberapa persamaan di sana secara eksplisit ditulis "konseptual".
> - **[Kode]** = berasal dari notebook dan kode implementasi proyek (`REPORT_PAPER_2_MAGNETIC_RADIAL_INVERSION.ipynb`).
>
> Informasi yang tidak punya salah satu dasar tersebut ditulis sebagai "tidak tersedia". Hasil simulasi proyek **tidak** dicampur dengan hasil paper.

## **1. Bibliographic Information**

| Item | Keterangan |
|---|---|
| Judul | Magnetic radial inversion for 3-D source geometry estimation |
| Penulis | Leonardo B. Vital, Vanderlei C. Oliveira Jr., Valéria C. F. Barbosa |
| Tahun | 2021 |
| Jurnal | *Geophysical Journal International* |
| Volume, nomor, halaman | 226(3), 1824–1846 |
| DOI | https://doi.org/10.1093/gji/ggab195 |
| Bidang dan topik | Geofisika, inversi data magnetik: estimasi geometri 3-D sumber magnetik dengan parameterisasi radial prisma-prisma vertikal |

Dasar: tabel bibliografi pada `PAPER_2.ipynb` (sel 0) dan permintaan tugas; halaman Fig. 1 tercetak sebagai halaman 1825 [Cap].

## **2. Research Background and Problem**

**Yang dapat dinyatakan:**

- Masalah yang dibahas adalah estimasi geometri tiga dimensi sumber magnetik dari data anomali medan total. Sumber diwakili oleh sejumlah prisma vertikal yang disusun berdampingan ke arah kedalaman (Fig. 1b) [Cap].
- Hubungan antara geometri dan respons magnetik bersifat nonlinear, dan inversi magnetik tidak unik: beberapa konfigurasi sumber dapat menghasilkan respons serupa, sehingga kecocokan data saja tidak cukup. Dari sini regularisasi diperlukan [Skills §2.1.3, §2.4.1, §2.5.1].
- Metode memakai parameterisasi radial untuk penampang poligon tiap prisma, sehingga bentuk sumber tak beraturan dikendalikan oleh jari-jari titik sudut [Cap Fig. 2; Skills §2.2].

**Tidak dapat diverifikasi:**

- Alasan penulis mengembangkan pendekatan ini dan posisinya terhadap kelompok metode inversi magnetik 3-D lain yang dibahas dalam paper. Bagian pendahuluan paper tidak tersedia, sehingga tidak ditambahkan klasifikasi apa pun.
- Satu petunjuk dari caption: skema pada Fig. 1 dinyatakan "dimodifikasi dari Oliveira Jr. & Barbosa (2013)" [Cap], yang menunjukkan ada hubungan dengan karya sebelumnya. Sifat hubungan itu tidak diketahui dari sumber yang ada.

## **3. Research Objectives**

Dari sumber yang ada, tujuan yang dapat disimpulkan adalah mengestimasi geometri 3-D sumber magnetik (bentuk penampang horizontal tiap kedalaman, posisi horizontal, dan ketebalan) dari data anomali medan total, dengan tetap mengendalikan keteraturan geometri melalui regularisasi [Skills §2.2–2.5; Cap Fig. 1–4].

Rumusan tujuan dan klaim kontribusi yang dinyatakan penulis (abstrak dan pendahuluan): **tidak tersedia**.

## **4. Theoretical Foundation**

Seluruh persamaan di bagian ini berasal dari ringkasan **[Skills]**; bentuk persisnya di paper (termasuk penomoran) belum diverifikasi, kecuali yang dinyatakan lain.

**Anomali medan total.** Medan terukur $\mathbf{B}=\mathbf{B}_0+\mathbf{B}_a$. Untuk anomali kecil terhadap medan utama:

$$
\Delta T\approx\hat{\mathbf{B}}_0\cdot\mathbf{B}_a
$$

$\mathbf{B}_0$: medan utama bumi, $\mathbf{B}_a$: medan anomali, $\hat{\mathbf{B}}_0$: vektor satuan arah medan utama; $\Delta T$ dalam nT.

**Magnetisasi total.** $\mathbf{M}=\mathbf{M}_i+\mathbf{M}_r$ (induksi + remanen), dengan intensitas $m_0=|\mathbf{M}|$ (A/m). Menurut Skills, dalam metode ini arah magnetisasi total diasumsikan diketahui dan konstan, serta seluruh prisma berbagi vektor magnetisasi yang sama.

**Sumber 3-D.** Sumber berupa $L$ prisma vertikal dengan penampang poligon ber-$V$ titik sudut, ketebalan seragam $dz$, vektor magnetisasi sama; bagian atas sumber pada kedalaman $z_0$, sumbu $z$ positif ke bawah [Cap Fig. 1–2; Skills §2.2.1]. Gambar 2 menunjukkan prisma ke-$k$ dengan titik asal $O^k$ berkoordinat horizontal $(x_0^k,y_0^k)$, jari-jari $r_j^k$ ($j=1,\dots,V$), dan ketebalan $dz$; gambar juga memberi label $z_1^k$ pada bidang atas prisma ke-$k$ [Cap]. Hubungan $z_1^k$ dengan parameter $z_0$ tidak dapat dipastikan dari gambar. Sistem koordinat tangan-kanan dengan $x$, $y$ horizontal dan $z$ ke bawah [Cap Fig. 1].

**Parameterisasi radial** [Skills §2.2.2]:

$$
x_j^k=x_0^k+r_j^k\cos\theta_j,\qquad
y_j^k=y_0^k+r_j^k\sin\theta_j,\qquad
\theta_j=(j-1)\frac{2\pi}{V}
$$

**Respons model.** $\mathbf{d}^{cal}=\mathcal{F}(\mathbf{p};m_0,z_0,\hat{\mathbf{M}})=\sum_{k=1}^{L}\mathbf{d}_k$ (superposisi respons prisma) [Skills §2.3]. Skills menyatakan bahwa perhitungan numerik sebenarnya mengikuti formulasi medan magnet prisma pada metode acuan. **Rumus medan prisma poligonal yang dipakai paper tidak tersedia** dan tidak diturunkan ulang di sini.

**Asumsi** [Skills §2.8.5]: arah magnetisasi diketahui dan konstan; keakuratan bentuk bergantung pada $L$ dan $V$; hasil bergantung pada model awal, batas parameter, dan bobot regularisasi.

## **5. Magnetic Radial Inversion Method**

Urutan alur berikut disusun dari Skills §2.6 dan caption gambar; rincian yang tidak tersedia ditandai.

1. **Representasi awal geometri.** Pada iterasi awal, model interpretasi didefinisikan sebagai **silinder vertikal** (Fig. 1 caption) [Cap]. Caption Fig. 3a, 5a, dan 6a menyebut "aproksimasi awal" $\hat{\mathbf{p}}_{(0)}$ sebagai lingkaran merah (proyeksi horizontalnya) pada peta anomali; wujud 3-D-nya berupa prisma-prisma merah berbentuk silinder bertumpuk pada Fig. 4b (kasus sederhana) dan Fig. 7b (kasus miring) [Cap]. Cara penentuan ukuran dan lokasi aproksimasi awal: **tidak tersedia**.
2. **Parameterisasi radial.** Persamaan pada §4; vektor parameter [Skills §2.2.3]:
   $\mathbf{p}=[r_1^1\cdots r_V^1,\,x_0^1,y_0^1,\cdots,r_1^L\cdots r_V^L,\,x_0^L,y_0^L,\,dz]^T$, dengan jumlah parameter geometri $M=L(V+2)+1$.
3. **Model prisma vertikal berdampingan.** $L$ prisma bertumpuk dengan $dz$ yang sama (Fig. 1b) [Cap].
4. **Forward modeling.** Superposisi respons prisma (§4); formula rinci tidak tersedia.
5. **Fungsi objektif.** Bentuk total [Skills §2.4.2]:
   $\Gamma(\mathbf{p})=\phi(\mathbf{p})+\sum_{\ell=1}^{7}\alpha_\ell\varphi_\ell(\mathbf{p})$ dengan $\phi=\sum_i(d_i^{obs}-d_i^{cal})^2$. Skills menyatakan bahwa pembobotan dan normalisasi pada paper dapat berbeda dari bentuk umum ini. Caption Fig. 3c menyebut "goal function $\Gamma(\mathbf{p},m_0,z_0)$ (Eq. 3)" [Cap], sehingga fungsi tujuan memang ada pada paper sebagai Persamaan 3 dan bergantung pada $m_0$ dan $z_0$.
6. **Regularisasi.** Tujuh kendala $\varphi_1,\dots,\varphi_7$ [Skills]; lihat §7.
7. **Optimasi.** Levenberg–Marquardt (LM) dengan batas parameter, untuk tiap kombinasi nilai percobaan $(z_0,m_0)$ [Skills §2.4.3, §2.6.2]. Caption Fig. 3c dan 6b mengonfirmasi bahwa estimasi $\hat{\mathbf{p}}_{(f)}$ diperoleh pada **grid 6 × 6** nilai percobaan $z_0$ dan $m_0$ [Cap].
8. **Evaluasi.** Pemilihan model dengan membandingkan nilai $\Gamma$ antar kombinasi $(m_0,z_0)$ (peta pada Fig. 3c dan 6b) dan pemeriksaan residual (Fig. 4a dan 7a: peta dan histogram residual) serta kemiripan geometri terhadap model sebenarnya (Fig. 4c,d dan 7c,d) [Cap]. Kriteria penghentian iterasi: **tidak tersedia**.

Hubungan antartahap: parameter fisik yang tidak dioptimasi ($m_0$, $z_0$) diuji lewat grid; untuk tiap sel grid, geometri dioptimasi dari model awal; sel dengan $\Gamma$ terendah menentukan estimasi akhir yang ditampilkan [Skills §2.6.3; Cap Fig. 3c, 6b]. Apakah "estimasi akhir" persis dipilih dengan aturan argmin $\Gamma$ (Skills menuliskannya demikian) atau dengan kriteria lain tidak dapat dipastikan dari caption saja.

## **6. Model Parameters and Constraints**

| Simbol | Makna | Peran dalam inversi | Catatan dan batasan |
|---|---|---|---|
| $L$ | Jumlah prisma vertikal | Ditentukan [Skills] | Nilai pada eksperimen: tidak tersedia secara eksplisit; Fig. 3b dan 4 memperlihatkan prisma bertumpuk dalam jumlah beberapa lapis [Cap] |
| $V$ | Jumlah titik sudut tiap poligon | Ditentukan [Skills] | Sama untuk semua prisma [Skills]; nilai pada eksperimen tidak tersedia |
| $r_j^k$ | Jari-jari titik sudut $j$ prisma $k$ | **Diestimasi** [Skills] | Terhubung ke koordinat titik sudut lewat parameterisasi radial; batas nilai tidak tersedia |
| $(x_0^k,y_0^k)$ | Koordinat horizontal titik asal prisma $k$ | **Diestimasi** [Skills] | Fig. 2 menyebut titik asal sebagai "origin arbitrer" [Cap] |
| $dz$ | Ketebalan prisma (seragam) | **Diestimasi** [Skills] | Satu nilai untuk semua prisma [Skills] |
| $z_0$ | Kedalaman bagian atas sumber | **Tidak dioptimasi bebas**; diuji pada grid nilai percobaan [Skills; Cap Fig. 3c, 6b] | Pada Fig. 3c, sumbu $z_0$ berkisar sekitar −50 hingga 200 m; pada Fig. 6b sekitar 0 hingga 100 m (dibaca dari gambar) |
| $m_0$ | Intensitas magnetisasi total | **Tidak dioptimasi bebas**; diuji pada grid nilai percobaan [Skills; Cap] | Pada Fig. 3c sekitar 6–11 A/m; pada Fig. 6b sekitar 10–15 A/m (dibaca dari gambar) |
| $\hat{\mathbf{M}}$ | Arah magnetisasi total | Diasumsikan **diketahui dan konstan** [Skills] | Tidak ada pernyataan pada caption gambar yang mengonfirmasi atau menyangkalnya |
| $\alpha_\ell$ | Bobot regularisasi | Ditentukan | Nilai: tidak tersedia |

Parameter yang diestimasi bebas dan parameter yang diuji lewat grid harus dibedakan: $z_0$ dan $m_0$ **bukan** bagian vektor $\mathbf{p}$ yang dioptimasi.

## **7. Regularization and Optimization**

**Tujuan regularisasi.** Mengatasi ketidaktunggalan dan ketidakstabilan; menjaga keteraturan bentuk dan hubungan antarprisma [Skills §2.5.1].

**Kendala (tujuh)** [Skills §2.5; bentuk "konseptual"]:

| Kendala | Jenis | Bentuk menurut Skills | Fungsi |
|---|---|---|---|
| $\varphi_1$ | Orde pertama | $\sum_k\sum_j(r_{j+1}^k-r_j^k)^2$, siklik | Keteraturan jari-jari tetangga dalam satu prisma |
| $\varphi_2$ | Orde pertama | $\sum_{k=1}^{L-1}\sum_j(r_j^{k+1}-r_j^k)^2$ | Kontinuitas jari-jari antarprisma |
| $\varphi_3$ | Orde pertama | $\sum_{k=1}^{L-1}[(x_0^{k+1}-x_0^k)^2+(y_0^{k+1}-y_0^k)^2]$ | Keteraturan posisi titik asal antarprisma |
| $\varphi_4,\varphi_5$ | Informasi a priori | Bentuk terperinci **tidak tersedia** | Memasukkan informasi awal tentang geometri |
| $\varphi_6$ | Orde nol | $\sum_k\sum_j(r_j^k)^2$ | Mengendalikan besar jari-jari |
| $\varphi_7$ | Orde nol | $(dz)^2$ | Mengendalikan ketebalan |

**Bobot.** Skills hanya menyatakan bahwa bobot besar membuat kendala dominan; bobot terlalu kecil memberi geometri tidak teratur, terlalu besar memberi model terlalu halus [Skills §2.5.5]. Nilai bobot yang dipakai penulis dan prosedur pemilihannya: **tidak tersedia**.

**Algoritma.** Levenberg–Marquardt: $(\mathbf{J}^T\mathbf{J}+\lambda\mathbf{I})\Delta\mathbf{p}=\mathbf{J}^T\mathbf{e}$ [Skills §2.4.3, bentuk konseptual]. Skills menyatakan bahwa penerapan batas parameter pada metode acuan dilakukan lewat strategi pembaruan atau transformasi parameter; mekanisme persisnya tidak tersedia. Perhitungan Jacobian (analitik atau numerik) tidak tersedia.

**Strategi pengujian parameter.** Inversi dijalankan untuk setiap kombinasi pada grid 6 × 6 nilai $(z_0,m_0)$; hasilnya dirangkum sebagai peta nilai $\Gamma$ (Fig. 3c dan 6b) [Cap].

## **8. Synthetic and Real Data Experiments**

### **8.1 Eksperimen sintetis (berdasarkan caption Fig. 3–7) [Cap]**

| Eksperimen | Sumber sebenarnya | Data | Yang ditampilkan |
|---|---|---|---|
| **Simple model** (Fig. 3–4) | Intrusi mirip lopolit, tersusun dari prisma-prisma biru bertumpuk (Fig. 3b) | Anomali medan total terkontaminasi noise (Fig. 3a); titik pengamatan berupa grid titik hitam; ditampilkan juga anomali RTP (Fig. 3d; caption hanya menulis "RTP anomaly", yang lazim berarti *reduced-to-the-pole*, tetapi kepanjangannya tidak tertulis pada caption) | Aproksimasi awal (lingkaran merah pada Fig. 3a; prisma merah pada Fig. 4b); peta $\Gamma(\mathbf{p},m_0,z_0)$ pada grid 6 × 6 (Fig. 3c); residual dan histogram (Fig. 4a); perbandingan prisma estimasi (merah) dan sebenarnya (biru) (Fig. 4b–d) |
| **Dipping model** (Fig. 5–7) | Sumber miring (*dipping*) dari prisma biru (Fig. 5c,d) | Anomali medan total terkontaminasi noise (Fig. 5a); koordinat vertikal pengamatan bervariasi untuk meniru survei udara (Fig. 5b; skala warna pada gambar terbaca sekitar 0 hingga −720 m); RTP (Fig. 6a) | Peta $\Gamma$ grid 6 × 6 dengan nilai sebenarnya dan nilai terestimasi $(m_0,z_0)$ (Fig. 6b); residual dan histogram (Fig. 7a); perbandingan aproksimasi awal, estimasi, dan model sebenarnya (Fig. 7b–d) |

Parameter yang dievaluasi: geometri prisma ($\mathbf{p}$) serta $m_0$ dan $z_0$ lewat peta $\Gamma$. Tingkat noise yang dibangkitkan: **tidak tersedia** pada caption; statistik residual dilaporkan pada §9.

### **8.2 Data nyata**

Menurut Skills §2.8.4, metode diterapkan pada **data magnetik udara** dari **Kompleks Alkalin-Karbonatit Anitápolis, Brasil**, untuk memperkirakan geometri 3-D sumber, lalu dibandingkan dengan informasi geologi (termasuk struktur berarah NW–SE). Skills §2.8.2 menyatakan bahwa pemisahan regional–residual dilakukan dengan polinomial orde pertama melalui kuadrat terkecil. **Kedua keterangan ini belum diverifikasi dengan paper**; gambar data nyata tidak termasuk dalam materi yang tersedia. Karakteristik survei (ketinggian terbang, jarak antarjalur, jumlah data), parameter inversi, dan hasil numerik data nyata: **tidak tersedia**.

## **9. Main Results and Findings**

Hanya hasil yang tercantum pada caption atau terbaca dari gambar:

1. **Simple model (Fig. 3–4).** Peta $\Gamma$ pada grid 6 × 6 (Fig. 3c) memiliki satu sel bernilai terendah, dan segitiga merah yang menandai nilai sebenarnya dan nilai terestimasi $(m_0,z_0)$ berimpit pada sel itu (caption: "true and retrieved values" ditandai satu segitiga). Dari gambar, sel itu berada sekitar $m_0\approx9$ A/m dan $z_0\approx0$ m (pembacaan visual; nilai persisnya tidak tertulis pada caption). Grid pada gambar ini berjarak sekitar 1 A/m untuk $m_0$ dan 50 m untuk $z_0$ (dari tanda sumbu). Residual (Fig. 4a): histogram dengan rata-rata −0,04 nT dan simpangan baku 7,21 nT (**nilai tercantum di caption Fig. 4**).
2. **Dipping model (Fig. 5–7).** Pada peta $\Gamma$ (Fig. 6b) segitiga merah (nilai sebenarnya) dan berlian putih (nilai terestimasi) berada pada sel yang **berbeda**; dari gambar, keduanya pada $m_0\approx12$ A/m, dengan nilai sebenarnya pada $z_0\approx0$ m dan nilai terestimasi satu sel lebih dalam, sekitar 20 m (pembacaan visual; jarak grid pada gambar ini sekitar 1 A/m untuk $m_0$ dan 20 m untuk $z_0$). Residual (Fig. 7a): rata-rata dan simpangan baku yang tercantum pada caption adalah 1,3 nT dan 5,6 nT (inset gambar menampilkan rata-rata bertanda negatif; tanda persisnya tidak dapat dipastikan dari caption).
3. **Kecocokan geometri.** Fig. 4c,d dan 7c,d menyajikan perbandingan visual prisma estimasi (merah) dan sebenarnya (biru). Pada kasus sederhana (Fig. 4c,d), prisma estimasi (merah) dan prisma sebenarnya (biru) tampak saling menutupi dengan baik, dengan bentuk kerucut/lopolit yang menyempit ke bawah. Pada kasus miring (Fig. 7c,d), prisma estimasi tidak tampak menutupi seluruh rangkaian prisma biru, sehingga kecocokan geometrinya secara visual lebih rendah daripada kasus sederhana. Keduanya adalah **pembacaan visual dari gambar beresolusi rendah**, bukan nilai kuantitatif; ukuran kesalahan geometri tidak tersedia. Statistik residual kedua kasus (σ = 7,21 nT dan 5,6 nT) tidak boleh dibandingkan langsung sebagai ukuran kualitas, karena tingkat noise dan model keduanya berbeda dan tidak diketahui dari caption.
4. **Data nyata.** Hasil tidak dapat diringkas dari sumber yang ada selain keterangan umum pada §8.2.

Penunjuk halaman: hanya Fig. 1 yang terbaca (halaman 1825); halaman gambar lain tidak terlihat pada materi. Tidak ada tabel numerik paper yang tersedia.

## **10. Strengths and Limitations**

**Dinyatakan oleh sumber yang ada (belum tentu pernyataan penulis).** Keterbatasan berikut tercantum pada Skills §2.8.5; apakah penulis mengatakan hal yang sama belum diverifikasi:

- Arah magnetisasi total harus diketahui dan konstan; jika berbeda dari asumsi, hasil dapat berubah.
- Ketelitian geometri dipengaruhi $L$ dan $V$.
- Hasil bergantung pada parameter awal, batas parameter, dan bobot regularisasi.
- Ketidaktunggalan inversi magnetik tetap ada, sehingga hasil perlu dievaluasi bersama informasi geologi.
- Hasil inversi tidak menentukan litologi secara langsung.

**Analisis pembacaan (interpretasi catatan ini, bukan pernyataan penulis):**

- Parameterisasi radial memberi jumlah parameter yang relatif kecil, $L(V+2)+1$, untuk bentuk poligon yang cukup fleksibel.
- Pengujian $m_0$ dan $z_0$ lewat grid membuat dua parameter yang sangat tidak unik tersebut tidak ikut tercampur dengan parameter geometri, tetapi biayanya adalah satu inversi untuk setiap sel grid (36 sel pada Fig. 3c dan 6b).
- Pada model miring (Fig. 6b), nilai sebenarnya dan terestimasi $(m_0,z_0)$ tidak berimpit, yang sejalan dengan kesulitan menentukan kedalaman dan magnetisasi secara bersamaan. Ini dugaan dari pembacaan gambar, bukan hasil yang dilaporkan.
- Kelebihan dan keterbatasan yang diakui penulis pada bagian diskusi paper: **tidak tersedia**.

## **11. Relevance to the Current Implementation**

Perbandingan ini memakai [Skills]/[Cap] untuk metode asli dan [Kode] untuk implementasi. Kolom "metode asli" yang berlabel [Skills] belum dicocokkan dengan paper.

| Aspek | Metode asli pada paper | Implementasi proyek | Perbedaan atau konsekuensi metodologis |
|---|---|---|---|
| Geometri sumber | $L$ prisma vertikal bertumpuk, $dz$ seragam, penampang poligon ber-$V$ titik sudut; model awal silinder vertikal [Cap Fig. 1–2; Skills] | **Satu prisma** ($L=1$), $V=12$, model awal poligon berjari-jari sama (1,2 km) dengan pusat dan ketebalan sengaja berbeda dari model sebenarnya [Kode] | Implementasi tidak dapat menggambarkan perubahan bentuk terhadap kedalaman; kendala antarprisma ($\varphi_2$, $\varphi_3$ versi Skills) tidak berlaku |
| Parameterisasi radial | $x_j=x_0+r_j\cos\theta_j$, $y_j=y_0+r_j\sin\theta_j$, $\theta_j=(j-1)2\pi/V$ [Skills] | Persamaan yang sama, `radial_to_vertices` dengan $\theta_j=(j-1)\cdot2\pi/V$ [Kode] | Setara pada rumus. Nilai $V$ paper tidak tersedia sehingga kesetaraan $V$ tidak dapat dipastikan |
| Forward modeling | Superposisi respons prisma poligonal dengan formulasi medan prisma metode acuan [Skills]; rumus rinci tidak tersedia | Superposisi **dipol titik**: segitiga sektor dibagi 36 elemen, 8 lapisan vertikal, medan dipol SI, softening 1 m [Kode] | Aproksimasi numerik, bukan formulasi prisma. Galat diskretisasi terhadap diskretisasi halus tercatat sekitar 0,38 nT RMS (maks ≈ 4,9 nT) pada output Report. Bukan setara dengan formulasi paper |
| Fungsi objektif | $\Gamma=\phi+\sum_{\ell=1}^{7}\alpha_\ell\varphi_\ell$; $\Gamma(\mathbf{p},m_0,z_0)$ dihitung pada grid [Skills; Cap] | $\Gamma=\phi+\alpha_1\varphi_1+\alpha_2\varphi_2+\alpha_3\varphi_3$ dengan $\phi=\sum e_i^2$ (tanpa pembobotan lain) [Kode] | Bentuk $\phi$ adalah bentuk umum Skills; normalisasi paper tidak diketahui. Tidak ada peta $\Gamma$ pada grid $(m_0,z_0)$ |
| Regularisasi | Tujuh kendala (orde nol, orde pertama dalam dan antarprisma, a priori) [Skills] | **Tiga kendala**: $\varphi_1=\sum(r_{j+1}-r_j)^2$ (cocok dengan $\varphi_1$ Skills); $\varphi_2=\sum r_j^2$ (setara bagian radii dari $\varphi_6$, tanpa $\varphi_7$ untuk $dz$); $\varphi_3=$ perubahan $(x_0,y_0,dz)$ terhadap model awal [Kode] | $\varphi_3$ proyek **tidak** sama dengan $\varphi_3$ Skills (antarprisma) dan bukan $\varphi_4/\varphi_5$ paper (bentuk paper tidak tersedia). Bobot: $\alpha_1=10^3$, $\alpha_2=10$, $\alpha_3=10^2$, dipilih penyusun Report, bukan dari paper |
| Algoritma optimasi | LM dengan batas parameter [Skills] | `scipy.optimize.least_squares`, `method="trf"`, Jacobian beda hingga eksplisit (langkah 1e-3 km), batas $r\in[0{,}3;3{,}0]$ km, $x_0,y_0\in[-2;2]$ km, $dz\in[0{,}3;3{,}0]$ km [Kode] | Keluarga *trust-region*, bukan LM; tidak boleh diklaim identik dengan algoritma paper |
| Parameter diestimasi | $r_j^k$, $(x_0^k,y_0^k)$, $dz$ [Skills] | 12 jari-jari, $x_0$, $y_0$, $dz$ (15 parameter) [Kode] | Setara untuk $L=1$ |
| Parameter tetap | $z_0$ dan $m_0$ diuji lewat grid 6 × 6; $\hat{\mathbf{M}}$ tetap [Cap; Skills] | $z_0=0{,}30$ km, $m_0=2{,}0$ A/m, arah medan ($I=-30°$, $D=0°$) dan arah magnetisasi ($I=-40°$, $D=10°$) **semuanya tetap pada nilai sebenarnya** [Kode] | Tidak ada pencarian grid $(z_0,m_0)$. Ketidaktunggalan kedalaman–magnetisasi tidak diuji; hasil proyek yang sangat dekat dengan model sebenarnya sebagian berasal dari kondisi ini |
| Data | Sintetis ber-noise (kasus sederhana dan miring), pengamatan meniru survei udara pada kasus miring, serta data nyata Anitápolis [Cap; Skills] | Sintetis, grid 41 × 41 pada $z=0$, noise Gaussian $\sigma=2$ nT, tanpa anomali regional, tanpa data nyata, tanpa RTP [Kode] | Tidak ada uji ketinggian variabel atau data lapangan |
| Evaluasi | Peta dan histogram residual, peta $\Gamma$, perbandingan visual prisma estimasi dan sebenarnya [Cap] | Residual, RMSE, peta, histogram residual, perbandingan parameter, MAE jari-jari, jarak pusat, IoU, dan visual 3-D [Kode] | Proyek menambah metrik kuantitatif geometri (IoU dan lainnya) yang tidak ada pada caption paper. Angka proyek tidak boleh dibandingkan langsung dengan angka paper (data dan model berbeda) |

**Kesimpulan metodologis.** Implementasi proyek adalah **penyederhanaan** yang menjaga prinsip parameterisasi radial, inversi geometri berbasis residual, dan regularisasi, tetapi **bukan reproduksi** metode Vital et al. (2021).

## **12. Key Takeaways**

1. Geometri sumber diwakili oleh $L$ prisma vertikal berpenampang poligon; bentuk tiap poligon dikendalikan oleh $V$ jari-jari terhadap titik asal, dan seluruh prisma berbagi ketebalan $dz$ [Cap; Skills].
2. Parameter yang dioptimasi hanyalah geometri ($r_j^k$, $x_0^k$, $y_0^k$, $dz$); $z_0$ dan $m_0$ diuji pada grid (6 × 6 pada simulasi paper) sehingga tidak dicampur dengan optimasi geometri [Cap; Skills].
3. Fungsi tujuan $\Gamma(\mathbf{p},m_0,z_0)$ dievaluasi untuk tiap sel grid dan dipetakan; sel dengan nilai terendah memandu pemilihan $(m_0,z_0)$ [Cap Fig. 3c, 6b].
4. Kecocokan data tidak cukup untuk memastikan geometri benar karena ketidaktunggalan; karena itu regularisasi dan pemeriksaan geometri diperlukan [Skills].
5. Pada kasus simulasi sederhana, nilai sebenarnya dan terestimasi $(m_0,z_0)$ berimpit pada peta $\Gamma$; pada kasus miring keduanya tidak berimpit (pembacaan visual) [Cap].
6. Bobot regularisasi, bentuk $\varphi_4$ dan $\varphi_5$, rumus forward, dan kriteria penghentian belum tersedia dalam catatan ini; ketiganya harus dibaca dari paper sebelum klaim kesetaraan apa pun dibuat.
7. Implementasi proyek hanyalah penyederhanaan (satu prisma, dipol, tiga kendala, TRF, parameter tetap); hasilnya tidak boleh dipakai untuk menyatakan kinerja metode asli.
8. Saran penyusun catatan (bukan pernyataan paper): untuk mendekati metode asli, perubahan yang paling relevan pada implementasi adalah menambah $L$, mengestimasi $(z_0,m_0)$ lewat grid, dan memakai formulasi medan prisma.

**Informasi yang belum dapat diverifikasi** (perlu PDF paper): rumus forward prisma poligonal; bentuk $\varphi_4$ dan $\varphi_5$; bobot $\alpha_\ell$ dan cara pemilihannya; mekanisme batas parameter pada LM; kriteria penghentian; nilai $L$, $V$, tingkat noise, dan parameter sebenarnya pada simulasi; detail dan hasil data nyata Anitápolis; pernyataan kelebihan dan keterbatasan dari penulis; posisi metode terhadap metode inversi magnetik 3-D lain; penomoran persamaan selain Eq. 3.


---

# **PAPER 3**
<div align="center">

# PAPER NOTE

</div>

# PAPER — Monitoring Critically Saturated Conditions for Shallow Landslide Occurrence Using Electrical Resistivity Tomography

> **Artikel:** Wicki, A., & Hauck, C. (2022). *Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography*. **Vadose Zone Journal, 21**, e20204. https://doi.org/10.1002/vzj2.20204  
> **Jenis artikel:** Original Research Article  
> **Status catatan:** Disusun dari PDF artikel lengkap 23 halaman yang diberikan. Bagian implementasi pada catatan ini menjelaskan metode dan hasil asli artikel; tidak mengklaim telah menjalankan ulang pemrosesan ERT.

## 1. Bibliographic Information

| Komponen | Keterangan |
|---|---|
| Judul lengkap | Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography |
| Penulis | Adrian Wicki dan Christian Hauck |
| Tahun | 2022 |
| Jurnal | *Vadose Zone Journal* |
| Volume dan artikel | 21, e20204 |
| DOI | https://doi.org/10.1002/vzj2.20204 |
| Lokasi penelitian | Napf region, dekat Wasen, Swiss |
| Metode utama | Automated electrical resistivity tomography (ERT), time-series monitoring, Archie’s law |
| Fokus kajian | Estimasi kelembapan/kejenuhan tanah dan karakteristik infiltrasi untuk mendukung landslide early warning |
| Akses data | Data ERT mentah disebut tersedia di EnviDat: https://doi.org/10.16904/envidat.307 |

## 2. Research Background

### 2.1 Hubungan kondisi hidrologi tanah dan longsor dangkal

**[Paper §1]** Longsor dangkal dapat dipicu oleh infiltrasi air hujan atau lelehan salju. Ketika air masuk ke dalam tanah, tingkat kejenuhan meningkat dan muka air tanah atau perched water table dapat naik. Kondisi ini dapat menurunkan kuat geser tanah hingga melewati kondisi kritis dan memicu kegagalan lereng.

Sistem peringatan dini longsor regional sering menggunakan ambang curah hujan, seperti intensitas, durasi, dan jumlah hujan. Akan tetapi, curah hujan saja belum sepenuhnya menggambarkan kondisi hidrologi awal tanah. Dua kejadian hujan dengan jumlah yang mirip dapat menghasilkan respons lereng yang berbeda apabila tingkat kejenuhan tanah sebelum hujan berbeda.

### 2.2 Keterbatasan sensor titik dan penginderaan jauh

**[Paper §1]** Sensor kelembapan tanah *in situ* dapat menghasilkan data dengan resolusi temporal tinggi, tetapi hanya mengukur volume tanah yang relatif kecil. Pengukuran dapat dipengaruhi heterogenitas lokal, aliran preferensial, perkembangan akar, dan gangguan akibat pemasangan sensor. Penggunaan banyak sensor juga memerlukan biaya dan pemeliharaan.

Penginderaan jauh dapat mencakup area yang lebih luas, tetapi umumnya memiliki keterbatasan resolusi spasial, resolusi temporal, dan kedalaman pengamatan. ERT ditawarkan sebagai pendekatan geofisika non-destruktif untuk memperoleh informasi resistivitas bawah permukaan secara dua dimensi dan mengamati perubahan kondisi tanah berulang kali.

### 2.3 Alasan penggunaan ERT

ERT mengukur distribusi resistivitas listrik bawah permukaan melalui injeksi arus dan pengukuran beda potensial pada susunan elektroda. Resistivitas dipengaruhi oleh litologi, geometri pori, kadar air, resistivitas fluida pori, dan temperatur tanah. Pengukuran berulang pada lintasan yang sama (*time-lapse monitoring*) dapat digunakan untuk memantau proses hidrologi yang berubah terhadap waktu.

**Kesenjangan penelitian:** perlu diuji apakah ERT mampu mereproduksi statistik kejenuhan yang relevan untuk peringatan dini longsor, apakah hasilnya tetap andal pada kondisi sangat jenuh, dan apakah cakupan spasial ERT dapat mengungkap heterogenitas infiltrasi yang tidak tertangkap oleh sensor titik.

## 3. Research Objectives

**[Paper Summary dan §1]**

1. Menguji sistem pemantauan ERT otomatis pada lereng yang rentan terhadap longsor dangkal.
2. Mengubah resistivitas hasil ERT menjadi volumetric water content (VWC) dan derajat kejenuhan menggunakan hubungan petrofisika berbasis Archie’s law.
3. Membandingkan estimasi kelembapan/kejenuhan ERT dengan sensor kelembapan tanah dan tensiometer.
4. Menguji kemampuan ERT mereproduksi karakteristik infiltrasi, terutama *antecedent saturation* dan *saturation increase*.
5. Mengidentifikasi variasi spasial proses hidrologi tanah pada lintasan ERT.
6. Menilai keandalan estimasi kejenuhan pada kondisi sangat jenuh dan implikasinya bagi landslide early warning systems (LEWS).

## 4. Study Area and Field Setting

**[Paper §2.1; Gbr. 1; Tabel 1]**

Lokasi penelitian berada di wilayah Napf, bagian dari Swiss Pre-Alps, dekat kota Wasen. Wilayah ini dicirikan oleh lembah sungai yang sempit, lereng curam, dan curah hujan tahunan rata-rata sekitar 1.500–1.700 mm. Lokasi pengukuran berada pada lereng menghadap tenggara dengan kemiringan sekitar 30°, elevasi 920 m dpl, dan tutupan vegetasi padang rumput.

Kondisi geologi regional didominasi konglomerat polimik (Nagelfluh) dengan sisipan batupasir dan batulempung/marlstone. Batuan dasar tertutup sedimen Kuarter dan tanah dengan kedalaman batuan dasar sekitar 1,5–2 m pada lintasan ERT. Sampel tanah menunjukkan tekstur *sandy loam* pada kedalaman 0,12 m dan *loam* pada 0,46 serta 0,85 m. Kandungan liat dan bulk density meningkat dengan kedalaman.

| Kedalaman sampel | Clay (%) | Silt (%) | Sand (%) | Klasifikasi USDA | Bulk density (g cm⁻³) |
|---:|---:|---:|---:|---|---:|
| 0,12 m | 6,0 | 47,4 | 46,6 | Sandy loam | 1,36 |
| 0,46 m | 7,6 | 48,1 | 44,3 | Loam | 1,49 |
| 0,85 m | 10,9 | 49,4 | 39,7 | Loam | 1,72 |

## 5. Theoretical Foundation

### 5.1 Electrical Resistivity Tomography

**[Paper §1 dan §2.2]** ERT menggunakan pasangan elektroda untuk menginjeksikan arus listrik ke dalam tanah dan mengukur beda potensial. Data tersebut digunakan untuk menghitung resistivitas semu (*apparent resistivity*). Inversi data resistivitas semu menghasilkan model distribusi resistivitas bawah permukaan.

Secara konseptual, resistivitas semu dinyatakan sebagai:

\[
\rho_a = K\frac{\Delta V}{I}
\]

dengan:
- \(\rho_a\) = resistivitas semu (Ω m),
- \(K\) = faktor geometri konfigurasi elektroda (m),
- \(\Delta V\) = beda potensial (V),
- \(I\) = arus listrik (A).

Persamaan ini merupakan bentuk umum pengukuran resistivitas; artikel berfokus pada hasil pengukuran dan inversi ERT, bukan menurunkan faktor geometri secara rinci.

Resistivitas tanah dipengaruhi kadar air dan sifat material. Dalam konteks penelitian ini, peningkatan kadar air umumnya menurunkan resistivitas, sehingga infiltrasi dapat dikenali melalui perubahan resistivitas terhadap waktu dan kedalaman.

### 5.2 Archie’s Law

**[Paper §2.4, Pers. (2)]** Hubungan petrofisika antara resistivitas dan kejenuhan tanah dituliskan sebagai:

\[
\rho=\rho_w\Phi^{-m}S^{-n}
\]

Keterangan:

| Simbol | Makna |
|---|---|
| \(\rho\) | Resistivitas spesifik tanah (Ω m) |
| \(\rho_w\) | Resistivitas air pori (Ω m) |
| \(\Phi\) | Porositas |
| \(S\) | Derajat kejenuhan |
| \(m,n\) | Parameter empiris Archie |

Bentuk untuk menghitung derajat kejenuhan:

\[
S=\left(\frac{\rho}{\rho_w\Phi^{-m}}\right)^{-1/n}
\]

Persamaan tersebut hanya dapat digunakan setelah parameter dan satuan ditetapkan secara konsisten. Dalam artikel, parameter \(m\) dan \(n\) dikalibrasi terhadap pengukuran sensor di lapangan, bukan diambil begitu saja dari nilai literatur.

### 5.3 Volumetric Water Content dan Saturation

VWC menyatakan volume air terhadap volume total tanah. Derajat kejenuhan menyatakan bagian ruang pori yang terisi air. Keduanya berkaitan melalui porositas:

\[
\theta_v = \Phi S
\]

dengan \(\theta_v\) sebagai volumetric water content. Hubungan ini menjelaskan mengapa porositas diperlukan ketika resistivitas dikonversi menjadi kejenuhan atau VWC.

### 5.4 Infiltration Event Properties

**[Paper §2.5]** Artikel mengidentifikasi dua sifat utama:

- **Antecedent saturation:** kejenuhan tanah pada awal proses infiltrasi.
- **Saturation increase:** total kenaikan kejenuhan selama periode infiltrasi.

Keduanya penting karena kondisi tanah sebelum hujan dapat memengaruhi respons lereng. Infiltrasi didefinisikan sebagai perubahan berkelanjutan berupa penurunan resistivitas, kenaikan kejenuhan, dan kenaikan soil water potential setelah hujan atau lelehan salju.

### 5.5 Statistical Indicators

Artikel membandingkan rata-rata profil dan simpangan baku (SD) kejenuhan. Rata-rata menggambarkan kondisi kejenuhan umum, sedangkan SD menggambarkan variasi spasial kejenuhan sepanjang profil atau area fokus. Perubahan hubungan mean–SD selama infiltrasi digunakan untuk menilai perkembangan kondisi hidrologi tanah.

## 6. Materials and Methods

### 6.1 ERT Monitoring Setup

**[Paper §2.2.1; Gbr. 1; Tabel 2]**

Dua lintasan ERT dipasang pada plot:

- Lintasan horizontal: tegak lurus terhadap arah lereng.
- Lintasan vertikal: sejajar dengan arah lereng.

Setiap lintasan terdiri atas 48 elektroda dengan jarak antar elektroda 0,25 m. Elektroda batang memiliki panjang 25 cm dan diameter 0,8 cm, ditanam sekitar 10 cm ke dalam tanah. Konfigurasi yang digunakan adalah Wenner–Schlumberger.

Pengukuran satu rangkaian yang terdiri dari 529 datum membutuhkan sekitar 40 menit. Pengukuran dilakukan setiap hari pukul 09.00 CET, dan frekuensi ditingkatkan hingga satu kali setiap dua jam saat hujan atau lelehan salju. Sistem menggunakan Syscal Junior (Iris Instruments) dan dapat diprogram serta diakses dari jarak jauh.

| Lintasan | Periode pengukuran | Jumlah pengukuran | Infiltration events |
|---|---|---:|---:|
| Horizontal | 11 Maret–7 Juli 2020 | 259 | 12 |
| Vertikal | 7 Juli–31 Desember 2020 | 336 | 26 |
| Total | Maret–Desember 2020 | 595 | 38 |

Kedua lintasan diukur pada periode yang berbeda karena alat hanya dapat menghubungkan satu lintasan pada satu waktu.

### 6.2 Data Filtering

**[Paper §2.2.2]** Data ERT mentah disaring melalui beberapa tahap:

1. Datum dengan deviasi pengukuran berulang lebih dari 5% dihapus.
2. Pengukuran dengan resistivitas semu \(\rho_{app}\leq0\) Ω m atau \(\rho_{app}>1.000\) Ω m dihapus.
3. Datum yang menyimpang besar dari rata-rata resistivitas pada tingkat kedalaman yang sama diidentifikasi menggunakan:

\[
\Delta\rho_{app,x_n}=
\frac{\rho_{app,x_n}-\rho_{app,n,mean}}
{\rho_{app,n,mean}}
\]

Datum dengan \(\Delta\rho_{app}>0,8\) dihapus berdasarkan pemeriksaan distribusi dan inspeksi visual.

Jumlah datum yang tersaring relatif kecil, yaitu 2,8% pada lintasan horizontal dan 1,8% pada lintasan vertikal. Penulis mengaitkan kesalahan pengukuran dengan variasi tahanan kontak elektroda atau kerusakan kabel.

### 6.3 Temperature Correction

**[Paper §2.2.3; Gbr. 2]** Temperatur tanah dapat mengubah resistivitas dan perlu dikoreksi. Prosedur penelitian dilakukan dalam tiga langkah:

1. Temperatur tanah diperkirakan pada setiap tingkat kedalaman. Data 0–0,87 m diinterpolasi dari tensiometer terdekat; temperatur di bawahnya diekstrapolasi menggunakan fungsi sinusoidal.
2. Temperatur koreksi dihitung sebagai rata-rata berbobot dari lapisan di atas setiap tingkat kedalaman, dengan bobot lebih besar pada lapisan yang lebih dekat permukaan.
3. Nilai resistivitas semu dikoreksi menggunakan pendekatan Keller dan Frischknecht (1966).

### 6.4 ERT Inversion

**[Paper §2.2.4]** Inversi dilakukan menggunakan RES2DINV dengan metode *smoothness-constrained least squares*. Kesesuaian model terhadap data dinilai melalui root mean square error (RMSE).

Setiap dataset diinversi secara independen menggunakan parameter yang sama. Ukuran sel horizontal dibuat 0,125 m, yaitu setengah jarak elektroda, untuk menangkap proses hidrologi skala kecil. Topografi lintasan diukur menggunakan differential GPS dan dimasukkan ke inversi.

Iterasi dilakukan maksimum lima kali atau dihentikan ketika perubahan persentase RMSE antara dua iterasi berturut-turut kurang dari 5%. Iterasi akhir ditentukan secara manual ketika pengurangan RMSE menjadi tidak signifikan.

### 6.5 Soil Moisture Sensors and Tensiometers

**[Paper §2.3]** Sensor kelembapan tanah dan tensiometer ditempatkan pada empat kedalaman, yaitu sekitar 0,13; 0,26; 0,43; dan 0,87 m. Data sensor direkam pada interval 10 menit dan diagregasi menjadi nilai per jam untuk dibandingkan dengan ERT.

Sensor menyediakan VWC dan parameter dielektrik/konduktivitas yang digunakan untuk memperkirakan resistivitas air pori. Tensiometer menyediakan soil water potential (SWP), termasuk indikasi tekanan air pori positif.

### 6.6 Petrophysical Calibration

**[Paper §2.4]** Resistivitas air pori diperkirakan menggunakan pendekatan Hilhorst (2000) dari konduktivitas listrik bulk dan dielectric permittivity yang diukur sensor. Nilai resistivitas air pori yang digunakan dibuat konstan terhadap waktu tetapi berbeda menurut kedalaman.

Porositas yang digunakan berkisar 0,31–0,32. Parameter \(m\) dan \(n\) dikalibrasi dengan mengambil 10.000 kombinasi acak. Rentang \(m\) adalah 1,3–3,0 dan rentang \(n\) adalah 0,1–4,0. Kombinasi terbaik dipilih berdasarkan RMSE terendah antara VWC dari ERT dan VWC sensor.

Model blok dengan resistivitas rata-rata kurang dari 150 Ω m dikeluarkan dari estimasi kelembapan karena kemungkinan pengaruh kandungan liat dan ketidakpastian hubungan Archie.

### 6.7 Identification of Infiltration Events

**[Paper §2.5]** Infiltration event ditentukan dari respons berkelanjutan setelah hujan atau lelehan salju: resistivitas menurun, kejenuhan meningkat, dan SWP meningkat. Dari setiap peristiwa dihitung kejenuhan awal dan kenaikan kejenuhan total.

Sebanyak 38 peristiwa infiltrasi yang bersesuaian diidentifikasi selama periode pemantauan.

### 6.8 Landslide Event

**[Paper §2.6]** Satu kejadian longsor dangkal terjadi pada malam 23–24 Desember 2020, sekitar 300 m dari lokasi pemantauan. Waktu kejadian yang tepat tidak diketahui. Hujan berjumlah 12,9 mm selama 11 jam, didahului oleh lelehan salju yang kuat sehingga tanah telah berada pada kondisi sangat jenuh.

## 7. Results

### 7.1 Seasonal Resistivity Variation

**[Paper §3.1; Gbr. 5]** Resistivitas semu menunjukkan pola naik-turun seperti gigi gergaji. Setelah hujan, resistivitas turun secara cepat akibat masuknya air, kemudian meningkat lebih lambat selama air keluar dan tanah mengering. VWC dan SWP sensor menunjukkan pola berlawanan dengan resistivitas: meningkat saat hujan dan menurun selama pengeringan.

### 7.2 Infiltration Events

**[Paper §3.2; Gbr. 6–7]**

- **INF1:** terjadi pada awal Juni 2020. Hujan total 58,2 mm selama empat hari setelah periode sekitar empat minggu hampir tanpa hujan. Penurunan resistivitas dimulai dari permukaan dan mencapai kedalaman hampir 1,0 m. Resistivitas spesifik rata-rata profil turun sekitar 40 Ω m.
- **INF2:** terjadi pada pertengahan Agustus 2020. Hujan total 32,1 mm dengan durasi lebih singkat, tetapi kejenuhan awal lebih tinggi. Penurunan resistivitas mencapai kedalaman sekitar 0,8 m pada bagian atas profil. Penurunan relatif resistivitas lebih kecil, hingga sekitar −4,5%, dan resistivitas spesifik rata-rata profil turun sekitar 15 Ω m.

Kedua peristiwa menunjukkan bahwa ERT dapat menggambarkan perkembangan wetting front dari permukaan ke kedalaman.

### 7.3 VWC Estimation and Archie Parameters

**[Paper §3.3; Gbr. 8–10; Tabel 3]** Korelasi ERT dan VWC sensor cukup baik pada lapisan atas, tetapi berbeda antar lintasan dan kedalaman.

| Kedalaman | Lintasan | m | n | RMSE VWC | R² |
|---:|---|---:|---:|---:|---:|
| 0,13 m | Horizontal | 1,70 | 0,96 | 0,015 | 0,84 |
| 0,26 m | Horizontal | 1,74 | 2,48 | 0,005 | 0,87 |
| 0,43 m | Horizontal | 1,52 | 2,80 | 0,004 | 0,71 |
| 0,87 m | Horizontal | 2,50 | 3,20 | 0,006 | 0,03 |
| 0,13 m | Vertikal | 1,66 | 0,46 | 0,021 | 0,49 |
| 0,26 m | Vertikal | 1,64 | 1,82 | 0,004 | 0,71 |
| 0,43 m | Vertikal | 1,42 | 2,16 | 0,005 | 0,53 |
| 0,87 m | Vertikal | 2,50 | 3,20 | 0,006 | 0,00 |

Korelasi pada kedalaman 0,87 m sangat rendah meskipun RMSE berada pada kisaran yang mirip. Penulis mengaitkan hal ini dengan variasi temporal yang rendah dan ketidakpastian parameter pada kedalaman tersebut.

### 7.4 Saturation Statistics and Infiltration Properties

**[Paper §3.4; Gbr. 11–13]** Estimasi kejenuhan ERT menunjukkan variasi temporal yang mirip dengan sensor. Korelasi statistik antara ERT dan sensor untuk antecedent saturation adalah \(R^2=0,76\), sedangkan untuk saturation increase adalah \(R^2=0,91\).

Penyebaran data lebih besar pada kondisi sangat jenuh. ERT juga cenderung melebihkan kenaikan kejenuhan selama infiltrasi kuat dan dapat meremehkan atau melebihkan nilai pada peristiwa tertentu. Oleh sebab itu, peristiwa kritis individu dapat menjadi kurang mudah dibedakan dibandingkan dengan data sensor.

### 7.5 Spatial Variability

**[Paper §3.5; Gbr. 14–16]** Penulis menganalisis enam area fokus (A–F) pada lintasan ERT. Variasi kejenuhan spasial menunjukkan pola umum yang mirip antar area, tetapi perbedaan lokal muncul pada periode infiltrasi tertentu. Beberapa estimasi kejenuhan melebihi 100%, terutama saat kualitas data menurun dan pada area yang jauh dari sensor.

Plot mean–SD menunjukkan bahwa SD umumnya menurun ketika kejenuhan meningkat, yang menunjukkan kondisi tanah menjadi lebih homogen secara spasial selama proses pembasahan. ERT dapat menangkap variasi spasial yang tidak tercakup oleh sejumlah kecil sensor titik.

### 7.6 Data Quality and High Saturation

**[Paper §4.1; Gbr. 17]** Ketika hanya dataset dengan kurang dari 20 datum tersaring yang digunakan, korelasi kejenuhan ERT–sensor meningkat menjadi \(R^2=0,85\), dibandingkan \(R^2=0,79\) ketika semua data digunakan. Hal ini menunjukkan bahwa estimasi kejenuhan sensitif terhadap kualitas pengukuran.

## 8. Discussion

### 8.1 Scientific Contribution

**[Paper §4.1–§4.2]** Kontribusi utama artikel adalah menunjukkan bahwa ERT otomatis dapat mereproduksi variasi kejenuhan tanah dan statistik infiltrasi yang relevan bagi peringatan dini longsor, sekaligus memberikan informasi spasial sepanjang lintasan. ERT berpotensi melengkapi sensor titik, bukan menggantikannya secara mutlak.

### 8.2 Implication for Landslide Early Warning

Informasi antecedent saturation dapat digunakan untuk memahami kondisi awal lereng sebelum hujan. Saturation increase menggambarkan respons tanah selama infiltrasi. Informasi ini dapat melengkapi data curah hujan yang lebih luas cakupannya. Penulis menekankan potensi ERT untuk mengamati distribusi kelembapan terhadap kedalaman dan heterogenitas lokal.

### 8.3 Methodological Limitations

**[Paper §4.3]**

1. Hanya konfigurasi Wenner–Schlumberger yang diuji; konfigurasi lain dapat lebih sensitif terhadap struktur vertikal atau aliran preferensial.
2. Pengukuran reciprocal tidak dilakukan, sehingga evaluasi kualitas data masih terbatas.
3. Tidak dilakukan analisis sensitivitas terhadap parameter inversi, khususnya damping factor.
4. Heterogenitas infiltrasi menyebabkan sensor titik tidak selalu mewakili seluruh area yang dicakup ERT.
5. Archie’s law memiliki keterbatasan pada tanah dengan kandungan liat yang lebih tinggi.
6. Inversi dilakukan secara independen untuk setiap dataset, bukan time-lapse inversion penuh.
7. Estimasi kejenuhan pada kondisi sangat jenuh lebih tidak pasti karena jumlah pengukuran bermasalah meningkat dan resistivitas menjadi kurang sensitif terhadap perubahan tekanan air pori.

## 9. Main Findings

1. Sistem ERT otomatis beroperasi selama sekitar sembilan bulan dan menghasilkan 595 pengukuran pada dua lintasan.
2. ERT dapat mereproduksi sebagian besar variasi temporal kejenuhan yang diukur sensor.
3. Statistik antecedent saturation dan saturation increase memiliki hubungan yang baik dengan data sensor, masing-masing \(R^2=0,76\) dan \(R^2=0,91\).
4. ERT dapat mendeteksi perkembangan wetting front hingga sekitar 1 m pada contoh peristiwa infiltrasi.
5. Estimasi kejenuhan menjadi kurang andal pada kondisi sangat jenuh dan ketika kualitas data menurun.
6. Derajat kejenuhan, setelah dikalibrasi, membantu menormalkan hasil ERT pada variasi litologi yang berbeda.

## 10. Critical Assessment

**Kekuatan penelitian**
- Menggabungkan ERT otomatis, sensor kelembapan, dan tensiometer sebagai pembanding.
- Memiliki pengamatan lapangan berulang selama sembilan bulan.
- Menganalisis variasi temporal dan spasial.
- Menghubungkan hasil geofisika dengan parameter hidrologi yang relevan bagi longsor.
- Menyediakan data mentah ERT melalui repositori EnviDat.

**Hal yang perlu diperhatikan**
- Hanya satu lokasi lereng dan satu kejadian longsor yang diamati selama periode penelitian.
- Dua lintasan diukur pada periode yang berbeda, bukan secara bersamaan.
- Hubungan Archie dikalibrasi secara lokal dan parameternya berubah terhadap kedalaman.
- Kinerja pada kedalaman 0,87 m sangat rendah berdasarkan R².
- ERT tidak secara langsung memprediksi waktu longsor; studi ini menguji representasi kondisi hidrologi tanah yang dapat mendukung LEWS.

## 11. Relevance for Further Research

Artikel ini dapat menjadi acuan untuk penelitian ERT pada lereng tropis, termasuk wilayah dengan curah hujan tinggi dan litologi heterogen. Adaptasi penelitian perlu memperhatikan:

1. Desain lintasan dan jarak elektroda yang sesuai dengan ketebalan tanah serta kedalaman bidang gelincir.
2. Pengukuran berulang dengan interval yang memadai selama hujan.
3. Sensor kelembapan dan/atau tensiometer sebagai data kalibrasi dan validasi.
4. Koreksi temperatur serta penyaringan data yang terdokumentasi.
5. Kalibrasi parameter petrofisika lokal; parameter Archie dari Napf tidak boleh langsung diterapkan pada lokasi lain.
6. Pemisahan analisis perubahan resistivitas, VWC, dan derajat kejenuhan.
7. Pengujian hubungan antecedent saturation dan saturation increase dengan kejadian longsor setempat.

## 12. References Cited in This Note

- Archie, G. E. (1942). The electrical resistivity log as an aid in determining some reservoir characteristics. *Transactions of the AIME, 146*(1), 54–62. https://doi.org/10.2118/942054-G
- Hilhorst, M. A. (2000). A pore water conductivity sensor. *Soil Science Society of America Journal, 64*(6), 1922–1925. https://doi.org/10.2136/sssaj2000.6461922x
- Keller, G. V., & Frischknecht, F. C. (1966). *Electrical methods in geophysical prospecting*. Pergamon Press.
- Loke, M. H., & Barker, R. D. (1996). Rapid least-squares inversion of apparent resistivity pseudosections by a quasi-Newton method. *Geophysical Prospecting, 44*(1), 131–152. https://doi.org/10.1111/j.1365-2478.1996.tb00142.x
- Samouëlian, A., Cousin, I., Tabbagh, A., Bruand, A., & Richard, G. (2005). Electrical resistivity survey in soil science: A review. *Soil and Tillage Research, 83*(2), 173–193. https://doi.org/10.1016/j.still.2004.10.004
- Wicki, A., & Hauck, C. (2022). Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography. *Vadose Zone Journal, 21*, e20204. https://doi.org/10.1002/vzj2.20204
- Wicki, A., & Hauck, C. (2022). Napf ERT monitoring data. EnviDat. https://doi.org/10.16904/envidat.307

---

**Catatan batas sumber:** Seluruh angka hasil, lokasi, konfigurasi, dan prosedur yang dinyatakan sebagai hasil penelitian berasal dari artikel Wicki dan Hauck (2022). Persamaan resistivitas semu dan hubungan \(\theta_v=\Phi S\) ditampilkan sebagai hubungan dasar untuk menjelaskan konsep, bukan sebagai klaim bahwa artikel mengembangkan persamaan tersebut.

---
# **PAPER 4**
<div align="center">

# PAPER NOTE

</div>

# Multiple Magma Sources Beneath the Okmok Caldera as Inferred From Local Earthquake Tomography

> **Artikel acuan:** Kasatkina, E., Koulakov, I., Grapenthin, R., Izbekov, P., Larsen, J. F., Al Arifi, N., & Qaysi, S. I. (2022). *Multiple magma sources beneath the Okmok caldera as inferred from local earthquake tomography*. **Journal of Geophysical Research: Solid Earth, 127**, e2022JB024656. https://doi.org/10.1029/2022JB024656  
> **Jenis:** Research Article, open access.  
> **Lokasi:** Gunung api Okmok, Pulau Umnak, Kepulauan Aleut, Alaska.  
> **Fokus:** Tomografi gempa lokal untuk memetakan distribusi 3D Vp, Vs, dan Vp/Vs serta menafsirkan geometri reservoir dan konduit magma.

## 1. Informasi Bibliografi

| Komponen | Keterangan |
|---|---|
| Judul | Multiple Magma Sources Beneath the Okmok Caldera as Inferred From Local Earthquake Tomography |
| Penulis | Ekaterina Kasatkina, Ivan Koulakov, Ronni Grapenthin, Pavel Izbekov, Jessica F. Larsen, Nassir Al Arifi, Saleh Ismail Qaysi |
| Tahun | 2022 |
| Jurnal | Journal of Geophysical Research: Solid Earth |
| Volume / artikel | 127, e2022JB024656 |
| DOI | https://doi.org/10.1029/2022JB024656 |
| Dataset dan kode | https://doi.org/10.5281/zenodo.6475984 |
| Algoritma utama | LOTOS local-earthquake passive-source tomography |
| Data utama | Waktu tiba gelombang P dan S dari gempa lokal (2003–2017) |

## 2. Latar Belakang dan Permasalahan

Okmok merupakan salah satu gunung api paling aktif di Busur Aleut. Bangunan awalnya berupa gunung api perisai, kemudian mengalami dua letusan pembentuk kaldera sekitar 12.000 dan 2.050 tahun lalu. Aktivitas pascakaldera terutama berlangsung pada kerucut-kerucut erupsi yang tersebar di sepanjang bagian dalam tepi kaldera.

Sedikitnya 17 letusan eksplosif dan efusif historis tercatat sejak awal abad ke-19. Sebagian besar letusan historis berasal dari Cone A di bagian barat daya kaldera. Letusan terakhir yang dibahas dalam artikel terjadi pada Juli–Agustus 2008, menghasilkan kerucut Ahmanilix di bagian timur laut kaldera. Erupsi 2008 memiliki karakter dan komposisi yang berbeda dari erupsi di sekitar Cone A.

Studi terdahulu menggunakan GPS, InSAR, ambient-noise tomography, dan tomografi gempa lokal untuk memahami sistem magma Okmok. Namun, penelitian sebelumnya memiliki keterbatasan cakupan stasiun, resolusi spasial, atau ketidakpastian model Vs. Penelitian ini memperbarui model dengan data gempa lebih banyak dan algoritma LOTOS, serta menekankan rasio Vp/Vs sebagai atribut untuk mengidentifikasi material yang mengandung lelehan parsial dan fluida.

## 3. Tujuan Penelitian

1. Menyusun model tomografi seismik 3D di bawah Gunung Api Okmok berdasarkan waktu tiba gelombang P dan S.
2. Memetakan anomali kecepatan gelombang P (Vp), gelombang S (Vs), dan rasio Vp/Vs.
3. Mengidentifikasi geometri konduit dan beberapa reservoir magma pada kedalaman berbeda.
4. Menguji resolusi dan keandalan model menggunakan pemodelan sintetis.
5. Menginterpretasikan hubungan struktur magma bawah permukaan dengan lokasi erupsi historis, khususnya Cone A, Cone D, dan Ahmanilix.

## 4. Wilayah Studi

Okmok berada di bagian timur laut Pulau Umnak, Kepulauan Aleut, Alaska. Kaldera memiliki diameter sekitar 10 km dan terbentuk melalui dua peristiwa letusan besar. Kerucut pascakaldera tersebar di sepanjang perimeter bagian dalam kaldera.

**Gambar yang relevan dalam artikel:**
- **Gambar 1, halaman 3:** peta relief Okmok, batas kaldera, kerucut pascakaldera, serta lokasi Okmok dalam Busur Aleut.
- **Gambar 2, halaman 4:** jaringan seismik dan sebaran hiposenter yang digunakan untuk inversi tomografi.
- **Gambar 9–10, halaman 12–13:** penampang horizontal dan vertikal anomali Vp, Vs, dan Vp/Vs.

## 5. Data Penelitian

### 5.1 Sumber dan cakupan data

Data berasal dari katalog Alaska Volcano Observatory (AVO), mencakup gempa lokal periode 2003–2017. Perekaman dilakukan oleh 13 stasiun telemetri permanen di sekitar Okmok:
- 4 stasiun broadband Guralp CMG-6T;
- 9 stasiun sensor short-period satu komponen L-4 (1 Hz).

Katalog awal berisi 4.174 kejadian gempa, 19.249 pick gelombang P, dan 14.278 pick gelombang S. Rata-rata awal adalah 8,03 pick per kejadian.

### 5.2 Seleksi data

Data untuk inversi diseleksi dengan kriteria:
1. Jumlah pick per kejadian sekurang-kurangnya 8.
2. Jarak horizontal kejadian ke stasiun terdekat kurang dari 20 km.
3. Residual waktu tiba setelah penentuan lokasi pada model awal 1D kurang dari 0,5 s untuk gelombang P dan 0,85 s untuk gelombang S.

Setelah seleksi, dataset akhir terdiri atas **2.869 kejadian**, **17.040 pick P**, dan **12.145 pick S**, dengan rata-rata 10,17 pick per kejadian.

## 6. Landasan Teori

### 6.1 Gelombang P dan S

Gelombang P (primer) merupakan gelombang kompresi yang merambat melalui perubahan volume medium. Gelombang S (sekunder) merupakan gelombang geser yang berkaitan dengan deformasi bentuk medium. Kecepatan keduanya dipengaruhi sifat elastik, densitas, komposisi, temperatur, fluida, dan keberadaan lelehan parsial.

### 6.2 Kecepatan Vp, Vs, dan rasio Vp/Vs

Vp dan Vs memberikan informasi yang saling melengkapi. Dalam interpretasi artikel, Vp terutama sensitif terhadap komposisi, sedangkan Vs lebih dipengaruhi keberadaan fase cair. Kombinasi Vp relatif tinggi dan Vs relatif rendah dapat menghasilkan Vp/Vs tinggi yang diasosiasikan dengan material magma, lelehan parsial, dan fluida terlarut.

Rasio dihitung dari kecepatan absolut:

\[
V_p/V_s = \frac{V_p}{V_s}
\]

Rasio Vp/Vs bukan bukti tunggal keberadaan magma. Interpretasi harus mempertimbangkan Vp, Vs, sebaran gempa, geologi, hasil uji resolusi, serta informasi geofisika dan petrologi lain.

### 6.3 Tomografi gempa lokal

Tomografi gempa lokal memperkirakan struktur kecepatan bawah permukaan dengan mencocokkan waktu tiba gelombang dari sumber gempa ke stasiun. Model awal kecepatan digunakan untuk menentukan lokasi sumber, kemudian lokasi gempa dan model kecepatan diperbarui secara iteratif.

Secara umum, waktu tempuh teoritis dapat ditulis:

\[
t = \int_{\text{ray}} \frac{1}{v(\mathbf{x})}\,ds
\]

dengan \(v(\mathbf{x})\) adalah kecepatan gelombang pada posisi \(\mathbf{x}\), dan integrasi dilakukan sepanjang lintasan sinar.

### 6.4 Inversi dan regularisasi

Masalah inversi mencari model kecepatan yang menjelaskan waktu tiba pengamatan. Artikel menggunakan least squares dengan faktorisasi QR/LSQR, disertai damping untuk mengendalikan amplitudo anomali dan flattening untuk mengendalikan gradien antar-node. Parameter regularisasi ditentukan berdasarkan pengujian sintetis.

## 7. Metodologi Penelitian

### 7.1 Pengolahan awal dan relokasi sumber

LOTOS memulai dengan penentuan lokasi absolut menggunakan grid search dan perhitungan waktu tempuh yang disederhanakan. Relokasi selanjutnya dilakukan pada model 3D yang diperbarui secara iteratif menggunakan ray tracing metode bending (Um & Thurber, 1987).

### 7.2 Parameterisasi model

Node model disusun dengan jarak horizontal dasar 1 km. Pada arah vertikal, node ditempatkan ke bawah mengikuti topografi. Jarak vertikal node bergantung pada cakupan sinar, sekitar 0,5–3 km. Node tidak ditempatkan pada area tanpa ray coverage.

Untuk mengurangi ketergantungan hasil terhadap orientasi grid, inversi dilakukan pada empat grid dengan orientasi azimut 0°, 22°, 45°, dan 66°, kemudian hasilnya dirata-ratakan.

### 7.3 Inversi tomografi

Inversi dilakukan secara simultan untuk anomali kecepatan Vp dan Vs serta koreksi parameter lokasi sumber (dx, dy, dz, dt). Penyelesaian matriks menggunakan least squares dengan QR factorization (LSQR). Proses iteratif mencakup relokasi sumber, pembentukan matriks, inversi pada empat orientasi grid, dan perhitungan model rata-rata. Penulis melakukan lima siklus iterasi.

### 7.4 Model awal

Model awal Vp ditetapkan pada kedalaman 1, 4, 7, 10, dan 30 km dengan kecepatan masing-masing 4,53; 4,73; 4,88; 5,11; dan 7,8 km/s. Model awal menggunakan rasio Vp/Vs konstan 1,75.

### 7.5 Uji sintetis dan resolusi

Penulis melakukan checkerboard test untuk menguji resolusi horizontal dan vertikal, serta model sintetis dengan geometri anomali realistis. Uji ini digunakan untuk mengidentifikasi bagian model yang dapat dipulihkan dan area yang interpretasinya harus lebih berhati-hati.

Checkerboard horizontal menggunakan anomali ±8%, ukuran sekitar 5 km, dan interval 1 km. Resolusi horizontal dinilai dapat memulihkan anomali hingga kedalaman setidaknya 7 km, walaupun amplitudo melemah pada kedalaman lebih besar. Resolusi vertikal lebih terbatas; lapisan di bawah 12 km pada salah satu uji tidak terpulihkan dengan baik.

### 7.6 Perhitungan rasio Vp/Vs

Setelah model kecepatan absolut diperoleh, rasio Vp/Vs dihitung melalui pembagian Vp absolut dengan Vs absolut. Rasio ini kemudian digunakan bersama model Vp dan Vs untuk interpretasi struktur magma.

## 8. Hasil Utama

### 8.1 Perbaikan residual

Setelah lima siklus inversi:
- residual P dalam norma L1 turun dari 0,1455 menjadi 0,1084 s (penurunan 25,51%);
- residual S turun dari 0,1968 menjadi 0,1381 s (penurunan 29,79%).

### 8.2 Konduit magma dalam

Anomali Vp/Vs tinggi di bawah kedalaman 10 km ditafsirkan sebagai konduit magma yang berumur panjang dan berperan dalam evolusi kompleks vulkanik Okmok. Dalam kesimpulan artikel, konduit utama berada di bawah bagian timur laut kaldera. Pada kedalaman sekitar 6–10 km, konduit tersebut terhubung dengan reservoir utama.

### 8.3 Reservoir utama dan zona ductile

Di atas konduit dalam, penulis mengidentifikasi sistem reservoir utama. Zona ductile pada kedalaman sekitar 2–5 km diperkirakan menjadi penghalang alami bagi magma yang bergerak vertikal. Magma dapat bergerak menyamping menuju reservoir lokal di sekitar tepi kaldera.

### 8.4 Reservoir di bawah Cone A

Anomali Vp/Vs tinggi di bawah Cone A ditafsirkan sebagai reservoir dangkal yang memasok sebagian besar erupsi historis Okmok. Batas atas anomali diperkirakan berada pada kedalaman beberapa ratus meter dan memanjang hingga sekitar 5–6 km.

### 8.5 Sistem di bawah Cone D dan Ahmanilix

Di bawah Cone D dan Ahmanilix teridentifikasi rangkaian anomali Vp/Vs tinggi yang berorientasi vertikal. Penulis menghubungkan sistem ini dengan kemungkinan jalur magma yang berhubungan lebih langsung dengan konduit dalam. Erupsi 2008 diperkirakan dipasok oleh diapir magma yang terbentuk di reservoir pusat, kemudian naik perlahan melalui lapisan ductile pada kedalaman sekitar 6–2 km.

### 8.6 Anomali di bawah Cone B

Anomali lain teridentifikasi di bawah Cone B, yang berkaitan dengan erupsi 1817. Struktur ini ditafsirkan sebagai reservoir lokal, tetapi lebih tidak jelas dibandingkan anomali di bawah Cone A.

## 9. Diskusi Kritis dan Keterbatasan

1. **Resolusi tidak seragam.** Resolusi bergantung pada distribusi stasiun dan ray coverage; area di luar jaringan memiliki ketidakpastian lebih besar.
2. **Struktur dalam perlu kehati-hatian.** Penulis menyatakan interpretasi di bawah 10 km harus dilakukan secara hati-hati karena keterbatasan uji resolusi.
3. **Area tepi model kurang terikat.** Struktur di sekitar Hot Springs Cove berada di luar jaringan stasiun dan resolusi vertikalnya buruk.
4. **Vp atau Vs secara terpisah ambigu.** Sedimen lunak dan reservoir magma dapat sama-sama menghasilkan anomali kecepatan rendah pada parameter tertentu. Rasio Vp/Vs membantu, tetapi tidak menghilangkan seluruh ketidakpastian.
5. **Interpretasi geologi merupakan inferensi.** Anomali Vp/Vs tinggi ditafsirkan sebagai sumber magma/fluida berdasarkan kombinasi atribut dan konteks, bukan pengukuran langsung magma.
6. **Validasi tambahan diperlukan.** Penulis menyarankan verifikasi reservoir dangkal dengan metode geofisika lain seperti seismik aktif atau elektromagnetik.

## 10. Kesimpulan Paper

Penelitian menghasilkan model tomografi seismik 3D Okmok yang lebih rinci dengan memanfaatkan data gempa lokal 2003–2017 dan algoritma LOTOS. Rasio Vp/Vs menjadi atribut utama untuk menafsirkan geometri sumber magma.

Model mengindikasikan konduit magma dalam di bawah bagian timur laut kaldera, reservoir utama pada kedalaman menengah, zona ductile sekitar 2–5 km, serta reservoir lokal di bawah beberapa pusat erupsi. Sebagian besar erupsi historis dikaitkan dengan reservoir di bawah Cone A, sementara erupsi 2008 dihubungkan dengan jalur magma menuju Ahmanilix.

Kesimpulan tersebut bergantung pada resolusi model dan interpretasi gabungan Vp, Vs, Vp/Vs, distribusi gempa, serta informasi geologi. Model tomografi tidak boleh dibaca sebagai citra langsung ruang magma.

## 11. Referensi Utama

- Kasatkina, E., Koulakov, I., Grapenthin, R., Izbekov, P., Larsen, J. F., Al Arifi, N., & Qaysi, S. I. (2022). Multiple magma sources beneath the Okmok caldera as inferred from local earthquake tomography. *Journal of Geophysical Research: Solid Earth, 127*, e2022JB024656. https://doi.org/10.1029/2022JB024656
- Koulakov, I. (2009). LOTOS code for local earthquake tomographic inversion: Benchmarks for testing tomographic algorithms. *Bulletin of the Seismological Society of America, 99*, 194–214. https://doi.org/10.1785/0120080013
- Um, J., & Thurber, C. (1987). A fast algorithm for two-point seismic ray tracing. *Bulletin of the Seismological Society of America, 77*, 972–986. https://doi.org/10.1785/bssa0770030972
- Paige, C. C., & Saunders, M. A. (1982). LSQR: An algorithm for sparse linear equations and sparse least squares. *ACM Transactions on Mathematical Software, 8*(1), 43–71. https://doi.org/10.1145/355984/355989

## 12. Dataset dan Reproduksibilitas

Artikel menyediakan tautan dataset dan kode LOTOS pada Zenodo: https://doi.org/10.5281/zenodo.6475984. Paket tersebut berisi kode LOTOS, data waktu tiba gelombang P dan S, serta README untuk menjalankan ulang tomografi. Notebook pendamping dalam paket ini berfungsi untuk audit data, ringkasan statistik, pemeriksaan model keluaran, perhitungan Vp/Vs, dan visualisasi. Notebook **tidak menggantikan** eksekusi Fortran LOTOS yang digunakan dalam paper.

---
# **PAPER 5**
<div align="center">

# PAPER NOTE

</div>

# Novel Techniques for In Situ Estimation of Shear-Wave Velocity and Damping Ratio through MASW Testing Part II: A Monte Carlo Algorithm for the Joint Inversion of Phase Velocity and Phase Attenuation

## Identitas paper
Aimar, M., Foti, S., & Cox, B. R. (2024). Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: A Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation. *Geophysical Journal International, 237*(1), 525–539. https://doi.org/10.1093/gji/ggae050

## Latar belakang dan tujuan
Paper membahas estimasi profil kecepatan gelombang geser (\(V_S\)) dan rasio redaman (\(D_S\)) pada regangan kecil melalui interpretasi lanjutan survei MASW. Data yang digunakan dalam inversi adalah kecepatan fase gelombang Rayleigh (\(V_R\)) dan atenuasi fase (\(\alpha_R\)). Kedua jenis data diinversi secara bersama untuk memperoleh model bawah permukaan terhadap kedalaman.

## Metode utama
Penulis mengembangkan pencarian global Monte Carlo dengan prosedur *smart sampling*. Model tanah percobaan dibangkitkan dari rentang parameter prior. Respons teoretis berupa kurva kecepatan fase dan atenuasi fase dibandingkan dengan data target. Paper memanfaatkan sifat penskalaan pada solusi persoalan eigen Rayleigh untuk mengubah model percobaan dan memperbaiki kecocokan terhadap data.

Parameter model yang dibahas meliputi ketebalan lapisan \(H\), massa jenis \(\rho\), kecepatan gelombang geser \(V_S\), kecepatan gelombang P \(V_P\) atau rasio Poisson \(\nu\), serta rasio redaman gelombang S dan P (\(D_S\), \(D_P\)). Paper menggunakan skema lapisan tetap pada contoh yang dibahas dan menghasilkan 10.000 model percobaan.

## Fungsi misfit
Persamaan (9) paper mengukur perbedaan logaritmik antara data teramati dan teoretis, dinormalisasi oleh simpangan baku logaritmik. Untuk penjelasan ringkas:

\[
S(m)=\frac{1}{2RW}\sum_{r=1}^{R}\sum_{w=1}^{W}
\left[
\frac{(\ln V_{w,r,e}-\ln V_{w,r,t})^2}{\sigma^2_{\ln V,w,r}}+
\frac{(\ln \alpha_{w,r,e}-\ln \alpha_{w,r,t})^2}{\sigma^2_{\ln \alpha,w,r}}
\right]
\]

\(m\) adalah model tanah; \(R\) jumlah mode; \(W\) jumlah frekuensi; \(V_e,\alpha_e\) data target; \(V_t,\alpha_t\) respons teoretis; dan \(\sigma\) ketidakpastian dalam domain logaritmik. Misfit lebih kecil menunjukkan kecocokan yang lebih baik.

## Data dan pengujian dalam paper
Paper menguji algoritma pada dua model sintetis (termasuk model normal-dispersif dan model dengan zona kecepatan rendah) serta data eksperimental Garner Valley Downhole Array. Data Garner Valley diekstrak dari proyek NSF dan tersedia melalui layanan web IRIS PH5. Penulis menyatakan data waveform sintetis dan kode tersedia atas permintaan kepada penulis.

## Batasan untuk implementasi tugas
Tugas ini tidak memiliki rekaman mentah MASW maupun kurva observasi \(V_R\) dan \(\alpha_R\). Karena itu, notebook menggunakan data sintetis yang dibangkitkan dari model tiga lapisan. Forward model dalam notebook merupakan pendekatan pedagogis berbasis pembobotan kedalaman, bukan penyelesaian numerik penuh persoalan eigen Rayleigh viskoelastik. Algoritma Monte Carlo dan misfit gabungan diadaptasi untuk menunjukkan alur inversi, tetapi tidak boleh disebut reproduksi numerik penuh algoritma paper.

## Kesimpulan paper
Hasil paper menunjukkan bahwa inversi gabungan kecepatan fase dan atenuasi fase dapat mengestimasi \(V_S\) dan \(D_S\) secara bersamaan. Penggabungan kedua data mempertimbangkan keterkaitan intrinsik antara parameter kekakuan dan disipasi. Paper juga menekankan bahwa ketidakpastian atenuasi dapat lebih besar dan bahwa resolusi kedalaman dibatasi oleh rentang panjang gelombang yang tersedia.
