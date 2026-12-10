<div align="center">

# **IMPLEMENTASI PLAN**

</div>

## **PAPER 1**
s
Implementation Plan ini menjelaskan rancangan penerapan metode *Linear Stress Inversion* yang dipadukan dengan *Fault Instability Analysis* untuk mengidentifikasi bidang sesar dari dua nodal plane pada setiap mekanisme fokus gempa. Proses utama dilakukan secara iteratif: mengestimasi kondisi tegasan, membandingkan nilai instabilitas kedua nodal plane, memilih bidang dengan instabilitas lebih tinggi, kemudian memperbarui hasil inversi sampai pemilihan bidang stabil.

Implementasi dirancang menggunakan Python dengan menggunakan data sintetik sebagai satu-satunya data masukan dalam pengujian. Dataset dibangkitkan berdasarkan tensor tegasan dan orientasi bidang sesar yang ditentukan terlebih dahulu, sehingga bidang sesar sebenarnya (*ground truth*) dapat diketahui. Data tersebut kemudian digunakan untuk menguji kemampuan metode dalam mengidentifikasi bidang sesar melalui proses *Linear Stress Inversion* dan *Fault Instability Analysis*. Pengujian juga dilakukan dengan beberapa tingkat penambahan noise untuk mengetahui pengaruh ketidakpastian data terhadap hasil pemilihan bidang sesar. 

### **1. Rancangan Umum Metode**

Metode disusun menjadi beberapa tahapan yang saling berhubungan:

1. Menyiapkan data mekanisme fokus gempa dan parameter analisis.
2. Memeriksa serta menyeragamkan format data.
3. Mengubah strike, dip, dan rake menjadi vektor normal bidang serta vektor arah slip.
4. Menentukan pemilihan nodal plane awal untuk memperoleh estimasi tegasan pertama.
5. Melakukan *Linear Stress Inversion* untuk memperoleh tensor tegasan.
6. Menghitung tegasan normal, tegasan geser, dan nilai instabilitas pada kedua nodal plane.
7. Memilih nodal plane dengan nilai instabilitas lebih tinggi.
8. Mengulangi inversi dan pemilihan bidang sampai hasil pemilihan konvergen atau batas iterasi tercapai.
9. Menghitung *Instability Ratio* (IR), mengevaluasi hasil, dan menyajikan visualisasi.

Alur utama:

**Data focal mechanism → pemeriksaan data → vektor bidang dan slip → inversi tegasan awal → perhitungan instabilitas → seleksi nodal plane → inversi ulang → uji konvergensi → evaluasi dan visualisasi.**


### **2. Data dan Parameter yang Dibutuhkan**

#### **2.1 Data Masukan**

Penelitian ini menggunakan data mekanisme fokus gempa sintetik yang dibangkitkan menggunakan Python. Pembangkitan data dilakukan dengan menetapkan kondisi tegasan awal dan orientasi bidang sesar sebenarnya, sehingga hasil pengolahan dapat dibandingkan dengan parameter yang telah ditentukan.

Dataset sintetik dibentuk melalui beberapa tahapan berikut:

1. Menentukan tensor tegasan awal beserta orientasi tiga tegasan utama.
2. Menentukan rasio tegasan ($R$) sebagai representasi kondisi medan tegasan.
3. Menentukan orientasi bidang sesar sebenarnya (*true fault plane*) menggunakan parameter strike, dip, dan rake.
4. Menghitung arah pergeseran berdasarkan tegasan geser yang bekerja pada bidang sesar dengan asumsi Wallace–Bott.
5. Membentuk pasangan nodal plane yang terdiri atas bidang sesar sebenarnya dan bidang auxiliary.
6. Menambahkan variasi noise pada parameter mekanisme fokus untuk menghasilkan beberapa kondisi pengujian.

Data yang dihasilkan terdiri atas parameter kedua nodal plane dan informasi bidang sesar sebenarnya. Informasi *ground truth* disimpan secara terpisah dari data masukan agar tidak digunakan dalam proses inversi maupun pemilihan bidang sesar.

Dengan rancangan tersebut, pengujian dapat dilakukan secara terkontrol karena kondisi tegasan dan bidang sesar sebenarnya telah diketahui sejak proses pembangkitan data.

#### **2.2 Struktur Tabel Data**

Data mekanisme fokus gempa sintetik disimpan dalam format CSV menggunakan Pandas. Setiap baris mewakili satu kejadian gempa dengan dua kemungkinan bidang nodal.

| Nama Kolom | Keterangan |
|---|---|
| `event_id` | Identitas kejadian gempa sintetik |
| `strike_1` | Strike nodal plane pertama |
| `dip_1` | Dip nodal plane pertama |
| `rake_1` | Rake nodal plane pertama |
| `strike_2` | Strike nodal plane kedua |
| `dip_2` | Dip nodal plane kedua |
| `rake_2` | Rake nodal plane kedua |
| `true_fault` | Identitas bidang sesar sebenarnya |
| `noise_level` | Tingkat noise yang diberikan pada data |

Informasi tensor tegasan awal, orientasi tegasan utama, rasio tegasan, dan orientasi bidang sesar sebenarnya disimpan sebagai parameter acuan (*ground truth*). Parameter tersebut digunakan pada tahap evaluasi untuk mengetahui perbedaan antara kondisi awal yang ditentukan dan hasil estimasi metode.

Kolom `true_fault` dan parameter *ground truth* tidak diperbolehkan masuk ke dalam proses inversi. Informasi tersebut hanya digunakan setelah proses pemilihan bidang selesai untuk mengevaluasi ketepatan hasil.

#### **2.3 Parameter Analisis**

Parameter yang digunakan dalam pembangkitan data sintetik dan penerapan metode meliputi:

| Parameter | Simbol | Rencana Penggunaan |
|---|---|---|
| Tensor tegasan awal | $\boldsymbol{\sigma}_{true}$ | Menentukan kondisi medan tegasan untuk membangkitkan data sintetik |
| Rasio tegasan | $R$ | Menentukan hubungan relatif antara tiga tegasan utama |
| Koefisien gesek | $\mu$ | Menghitung nilai instabilitas bidang |
| Orientasi bidang sesar | Strike, Dip, Rake | Menentukan geometri bidang sesar sebenarnya |
| Tingkat noise | $\eta$ | Mengatur besarnya gangguan pada data mekanisme fokus |
| Jumlah kejadian gempa | $N$ | Menentukan jumlah data sintetik yang dibangkitkan |
| Batas iterasi | $N_{max}$ | Membatasi jumlah pengulangan proses inversi |
| Toleransi konvergensi | $\varepsilon$ | Menentukan kriteria kestabilan hasil iterasi |
| Random seed | — | Menjaga reproduktibilitas pembangkitan data dan pemilihan awal nodal plane |

Nilai parameter ditetapkan sebelum proses pembangkitan data dan dicatat agar pengujian dapat direproduksi. Tingkat noise dan jumlah kejadian gempa dapat divariasikan untuk mengamati pengaruhnya terhadap kinerja metode. 

### **3. Persiapan dan Pemeriksaan Data**

Sebelum proses inversi dilakukan, dataset mekanisme fokus gempa sintetik diperiksa untuk memastikan seluruh parameter orientasi bidang telah terbentuk dengan benar. Data dibangkitkan dan dikelola menggunakan NumPy serta Pandas.

Pemeriksaan meliputi:

- Memastikan seluruh kejadian memiliki dua nodal plane dengan parameter strike, dip, dan rake yang lengkap.
- Memastikan nilai strike dan rake berada dalam rentang sudut yang sesuai serta dip berada pada rentang $0^\circ$–$90^\circ$.
- Memastikan seluruh parameter orientasi menggunakan satuan derajat.
- Memeriksa konsistensi pasangan nodal plane dan orientasi bidang sesar sebenarnya.
- Memeriksa tingkat noise yang diberikan pada setiap skenario pengujian.
- Memastikan parameter *ground truth* tersimpan secara terpisah dari data yang digunakan dalam inversi.

Data yang tidak memenuhi ketentuan akan ditandai untuk diperiksa kembali sebelum digunakan dalam tahapan analisis.


### **4. Konversi Parameter Mekanisme Fokus Gempa**

Setiap nodal plane direpresentasikan menggunakan orientasi strike, dip, dan rake. Ketiga parameter tersebut dikonversi menjadi:

1. **Vektor normal bidang** ($\mathbf{n}$), yaitu vektor yang tegak lurus terhadap bidang.
2. **Vektor arah slip** ($\mathbf{s}$), yaitu arah pergeseran pada bidang.

Konversi dilakukan untuk nodal plane pertama dan kedua dengan satu konvensi koordinat yang konsisten. Arah sumbu, urutan komponen, dan tanda vektor harus ditetapkan sejak awal karena akan memengaruhi hasil perhitungan tegasan.

Vektor yang dihasilkan digunakan sebagai masukan dalam proses inversi dan perhitungan instabilitas. Pemeriksaan dilakukan dengan memastikan vektor normal dan vektor slip telah ternormalisasi serta keduanya saling tegak lurus pada bidang yang sama.


### **5. Estimasi Tegasan Menggunakan Linear Stress Inversion**

#### **5.1 Inversi tegasan awal**

Pada tahap pertama, satu nodal plane dipilih dari setiap mekanisme fokus gempa secara acak dengan *random seed* yang ditetapkan. Pemilihan awal ini digunakan untuk memperoleh estimasi tensor tegasan pertama, bukan sebagai keputusan akhir mengenai bidang sesar.

#### **5.2 Penyusunan dan penyelesaian sistem inversi**

Inversi menggunakan hubungan antara tensor tegasan, vektor normal bidang, dan arah tegasan geser. Secara umum, traksi pada bidang dituliskan sebagai:

$$
\mathbf{T}=\boldsymbol{\sigma}\mathbf{n}
$$

Komponen tegasan normal:

$$
\sigma_n=\mathbf{n}^{T}\boldsymbol{\sigma}\mathbf{n}
$$

Vektor tegasan geser:

$$
\boldsymbol{\tau}=\mathbf{T}-\sigma_n\mathbf{n}
$$

Metode linear menggunakan asumsi besar tegasan geser maksimum yang dinormalisasi bernilai konstan, sehingga sistem persamaan dapat diselesaikan menggunakan pendekatan *least squares*. Implementasi perlu memperhatikan bahwa tensor tegasan bersifat simetris dan inversi ditujukan untuk memperoleh komponen tegasan deviatorik.

#### **5.3 Parameter utama hasil inversi**

Tensor tegasan yang diperoleh kemudian diuraikan untuk mendapatkan tiga tegasan utama, yaitu $\sigma_1$, $\sigma_2$, dan $\sigma_3$, beserta orientasinya. Rasio tegasan dihitung menggunakan:

$$
R=\frac{\sigma_1-\sigma_2}{\sigma_1-\sigma_3}
$$

Hasil tahap ini menjadi dasar untuk menghitung kondisi tegasan pada kedua nodal plane.


### **6. Perhitungan Fault Instability**

Setelah tensor tegasan diperoleh, nilai instabilitas dihitung untuk kedua nodal plane dari setiap mekanisme fokus gempa. Perhitungan didasarkan pada tegasan normal dan tegasan geser yang bekerja pada masing-masing bidang.

Chang (2024), dengan mengacu pada bentuk tegasan tereduksi dari Vavryčuk (2014), menggunakan persamaan:

$$
I=\frac{\tau-\mu(\sigma_n-1)}
{\mu+\sqrt{1+\mu^2}}
$$

Persamaan tersebut menggunakan normalisasi tegasan utama $\sigma_1=1$ dan $\sigma_3=-1$. Oleh karena itu, tensor tegasan harus dinormalisasi secara konsisten sebelum nilai instabilitas dihitung.

Nilai $I$ digunakan untuk membandingkan kecenderungan kedua bidang untuk mengalami pergerakan kembali. Pada setiap kejadian gempa, nodal plane dengan nilai instabilitas lebih tinggi dipilih sebagai kandidat bidang sesar.

#### **6.1 Pemilihan nodal plane**

Aturan pemilihan:

- Jika $I_1>I_2$, nodal plane pertama dipilih.
- Jika $I_2>I_1$, nodal plane kedua dipilih.
- Jika nilainya sama atau sangat berdekatan, hasil dicatat sebagai pemilihan dengan perbedaan instabilitas yang kecil.

Perbandingan dilakukan untuk seluruh kejadian gempa pada setiap iterasi.


### **7. Iterasi dan Uji Konvergensi**

Proses pemilihan bidang sesar diintegrasikan dengan inversi tegasan melalui langkah berikut:

1. Menggunakan hasil pemilihan nodal plane awal untuk menghitung tensor tegasan.
2. Menghitung nilai instabilitas kedua nodal plane berdasarkan tensor tegasan tersebut.
3. Memilih nodal plane dengan nilai instabilitas lebih tinggi pada setiap kejadian.
4. Menjalankan kembali *Linear Stress Inversion* menggunakan kumpulan bidang terpilih.
5. Menghitung ulang nilai instabilitas dan memperbarui pemilihan bidang.
6. Membandingkan hasil pemilihan bidang pada iterasi saat ini dengan iterasi sebelumnya.
7. Menghentikan iterasi apabila tidak ada lagi perubahan pemilihan bidang atau batas iterasi maksimum tercapai.

Konvergensi pemilihan bidang dinyatakan ketika:

$$
F^{(k)}=F^{(k-1)}
$$

dengan $F^{(k)}$ menyatakan kumpulan nodal plane terpilih pada iterasi ke-$k$.

Jika pemilihan bidang belum stabil hingga mencapai $N_{max}$, proses dihentikan dan status tersebut dicatat sebagai belum konvergen. Hasil akhir tidak boleh dinyatakan konvergen hanya karena batas iterasi telah tercapai.


### **8. Perhitungan Instability Ratio**

Setelah pemilihan bidang sesar diperoleh, nilai *Instability Ratio* dihitung untuk membandingkan instabilitas bidang terpilih dengan bidang pasangannya:

$$
IR=\frac{I_{\text{fault}}}{I_{\text{aux}}}
$$

Keterangan:

- $I_{\text{fault}}$ adalah nilai instabilitas nodal plane yang dipilih sebagai bidang sesar.
- $I_{\text{aux}}$ adalah nilai instabilitas nodal plane pasangannya.

Secara umum, $IR$ bernilai lebih besar dari 1 karena metode memilih bidang dengan instabilitas lebih tinggi. Nilai yang mendekati 1 menunjukkan bahwa perbedaan instabilitas kedua bidang relatif kecil sehingga pemilihannya masih memiliki ketidakpastian.

Chang (2024) menunjukkan bahwa nilai sekitar 1,4 dapat menjadi indikasi tambahan untuk menilai keandalan pemilihan bidang pada sebagian besar kasus yang diuji. Nilai tersebut bukan batas universal dan perlu ditafsirkan dengan mempertimbangkan kondisi tekanan pori serta karakteristik data.


### **9. Pengujian dan Evaluasi Metode**

Pengujian dilakukan menggunakan dataset sintetik yang dibangkitkan berdasarkan parameter tegasan dan orientasi bidang sesar yang telah ditentukan. Evaluasi bertujuan mengetahui kemampuan metode dalam mengidentifikasi bidang sesar, memperkirakan kondisi tegasan, serta mempertahankan hasil pemilihan ketika data mengalami gangguan.

#### **9.1 Pengujian Dasar Menggunakan Data Sintetik**

Pengujian pertama dilakukan menggunakan dataset sintetik tanpa penambahan noise. Skenario ini digunakan untuk mengetahui kemampuan dasar metode dalam mengidentifikasi bidang sesar berdasarkan kondisi data yang telah ditentukan.

Evaluasi dilakukan dengan membandingkan bidang sesar hasil pemilihan terhadap *ground truth*.

Parameter evaluasi meliputi:

- Jumlah bidang sesar yang berhasil dipilih dengan benar.
- Persentase ketepatan pemilihan bidang.
- Perbedaan orientasi tegasan utama hasil inversi terhadap parameter tegasan awal.
- Kesesuaian nilai rasio tegasan hasil inversi dengan nilai acuan.
- Jumlah iterasi hingga mencapai konvergensi.
- Distribusi nilai *Instability Ratio*.

Persentase ketepatan pemilihan bidang dihitung menggunakan:

$$
\text{Akurasi}=
\frac{\text{Jumlah bidang terpilih dengan benar}}
{\text{Jumlah seluruh mekanisme fokus gempa}}
\times 100\%
$$

#### **9.2 Pengujian Pengaruh Noise terhadap Hasil Inversi**

Pengujian kedua dilakukan dengan memberikan beberapa tingkat noise pada parameter mekanisme fokus gempa sintetik. Tujuannya adalah mengetahui perubahan hasil pemilihan bidang sesar ketika data mengalami gangguan orientasi.

Setiap tingkat noise menghasilkan dataset pengujian tersendiri. Selanjutnya, seluruh dataset diproses menggunakan tahapan inversi dan pemilihan bidang yang sama.

Hasil yang dibandingkan meliputi:

- Perubahan akurasi pemilihan bidang sesar.
- Perubahan orientasi tegasan utama.
- Perubahan nilai rasio tegasan.
- Perubahan distribusi nilai instabilitas dan *Instability Ratio*.
- Perubahan jumlah iterasi dan kestabilan konvergensi.

Hasil pengujian digunakan untuk mengetahui sejauh mana gangguan pada parameter mekanisme fokus memengaruhi kemampuan metode dalam mengidentifikasi bidang sesar sebenarnya.

#### **9.3 Evaluasi Kinerja dan Keterbatasan Metode**

Evaluasi akhir dilakukan dengan membandingkan seluruh hasil pengujian untuk mengetahui karakteristik dan keterbatasan metode *Linear Stress Inversion* dan *Fault Instability Analysis*.

Pembahasan difokuskan pada hubungan antara ketepatan pemilihan bidang, estimasi medan tegasan, nilai *Instability Ratio*, dan tingkat noise.

Selain itu, evaluasi mempertimbangkan beberapa asumsi dan keterbatasan, antara lain:

- Medan tegasan dianggap relatif seragam pada seluruh kejadian gempa.
- Ketidakpastian orientasi mekanisme fokus dapat memengaruhi hasil inversi.
- Pemilihan bidang berdasarkan instabilitas bergantung pada kondisi tegasan dan koefisien gesek yang digunakan.
- Konvergensi iterasi tidak selalu menjamin seluruh bidang sesar yang dipilih benar.
- Data sintetik belum sepenuhnya merepresentasikan kompleksitas kondisi geologi sebenarnya.

Dengan demikian, evaluasi tidak hanya menilai keberhasilan metode, tetapi juga mengidentifikasi kondisi yang dapat memengaruhi keandalan hasil pemilihan bidang sesar.

### **10. Rencana Visualisasi dan Keluaran**

| Keluaran | Bentuk Penyajian | Tujuan |
|---|---|---|
| Dataset mekanisme fokus sintetik | Tabel | Menampilkan parameter kedua nodal plane |
| Parameter *ground truth* | Tabel | Menampilkan kondisi tegasan dan bidang sesar sebenarnya |
| Orientasi bidang sesar | Diagram stereonet | Menggambarkan orientasi bidang sesar sintetik |
| Hasil inversi tegasan | Tabel dan stereonet | Menyajikan orientasi $\sigma_1$, $\sigma_2$, dan $\sigma_3$, serta nilai $R$ |
| Riwayat iterasi | Tabel dan grafik | Menunjukkan perubahan pemilihan bidang hingga konvergen |
| Instabilitas dua nodal plane | Grafik perbandingan | Menunjukkan dasar pemilihan bidang sesar |
| Instability Ratio | Histogram | Menampilkan distribusi nilai $IR$ |
| Akurasi pemilihan bidang | Grafik | Membandingkan hasil pemilihan dengan *ground truth* |
| Pengaruh noise | Grafik | Menunjukkan perubahan akurasi dan estimasi tegasan pada setiap tingkat noise |
| Perbandingan hasil inversi | Grafik atau tabel | Membandingkan parameter tegasan hasil inversi dengan parameter acuan |

Seluruh hasil perhitungan disimpan dalam tabel agar dapat ditelusuri berdasarkan identitas kejadian gempa dan skenario pengujian. Visualisasi digunakan untuk mendukung interpretasi terhadap kinerja metode.

---

## **PAPER 2**

### **1.1 Tujuan Implementasi**

Implementasi ini bertujuan menerapkan konsep dasar metode *Magnetic Radial Inversion* untuk memperkirakan geometri tiga dimensi sumber magnetik bawah permukaan menggunakan data anomali magnetik sintetis.

Metode mengacu pada penelitian Vital et al. (2021), yang merepresentasikan sumber magnetik menggunakan sekumpulan prisma tegak dengan penampang horizontal berbentuk poligon. Parameter geometri sumber diperkirakan melalui proses inversi nonlinear dengan mempertimbangkan kecocokan data dan keteraturan model.

Implementasi dilakukan menggunakan Python dengan ruang lingkup yang disesuaikan agar setiap tahapan dapat dijalankan secara numerik. Penyederhanaan dilakukan pada formulasi pemodelan ke depan dan regularisasi, tanpa menghilangkan konsep utama parameterisasi radial dan optimasi geometri.

### **1.2 Data dan Parameter Model**

#### **1.2.1 Data yang Digunakan**

Data yang digunakan merupakan data sintetis yang dibangkitkan melalui pemodelan magnetik numerik. Data dibuat dengan menentukan model sumber sebenarnya (*true model*), kemudian menghitung respons magnetik pada sejumlah titik pengamatan.

Data sintetis dipilih karena paper acuan tidak menyediakan data mentah yang dapat langsung digunakan untuk mereproduksi seluruh proses inversi. Dengan menggunakan model sintetis, geometri sumber sebenarnya dapat diketahui dan digunakan sebagai pembanding hasil inversi.

Data yang disiapkan meliputi:

1. Koordinat titik pengamatan dalam arah horizontal.
2. Data anomali magnetik sintetis.
3. Parameter geometri sumber sebenarnya.
4. Arah dan intensitas magnetisasi yang ditentukan.
5. Parameter geometri awal yang digunakan dalam proses inversi.

#### **1.2.2 Parameter Model**

Parameter model dibagi menjadi parameter yang ditetapkan dan parameter yang dioptimasi.

| Parameter | Keterangan | Perlakuan |
|---|---|---|
| $L$ | Jumlah prisma penyusun sumber | Ditentukan |
| $V$ | Jumlah titik sudut setiap prisma | Ditentukan |
| $r_j^k$ | Jari-jari titik sudut prisma | Dioptimasi |
| $x_0^k,y_0^k$ | Koordinat titik pusat prisma | Dioptimasi |
| $dz$ | Ketebalan prisma | Dioptimasi |
| $z_0$ | Kedalaman bagian atas sumber | Ditetapkan |
| $m_0$ | Intensitas magnetisasi total | Ditetapkan |
| $\hat{\mathbf{M}}$ | Arah magnetisasi total | Ditetapkan |

Untuk menjaga agar implementasi tetap terkontrol, kedalaman sumber, intensitas magnetisasi, dan arah magnetisasi ditetapkan terlebih dahulu. Optimasi difokuskan pada parameter geometri, yaitu jari-jari titik sudut, koordinat titik pusat, dan ketebalan prisma.

Dengan demikian, program dapat berfokus pada kemampuan parameterisasi radial dalam memperkirakan bentuk sumber magnetik.

### **1.3 Tahapan Implementasi**

#### **Tahap 1. Pembuatan Data Sintetis**

Tahap pertama dilakukan dengan menentukan area pengamatan dan membuat koordinat titik pengukuran dalam bentuk grid dua dimensi.

Selanjutnya, dibentuk model sumber magnetik sebenarnya menggunakan satu prisma tegak dengan penampang horizontal berbentuk poligon. Parameter geometri sumber ditentukan terlebih dahulu sebagai acuan dalam pengujian inversi.

Respons magnetik dihitung menggunakan pendekatan numerik berbasis diskretisasi sumber. Sumber dibagi menjadi elemen-elemen kecil yang masing-masing memberikan kontribusi terhadap medan magnet pada titik pengamatan. Seluruh kontribusi dijumlahkan untuk memperoleh anomali magnetik total.

Data yang dihasilkan digunakan sebagai data pengamatan sintetis dalam proses inversi.

**Keluaran:**
- Koordinat titik pengamatan.
- Model geometri sumber sebenarnya.
- Data anomali magnetik sintetis.
- Visualisasi distribusi anomali magnetik.

#### **Tahap 2. Inisialisasi Parameter dan Model Geometri**

Tahap kedua dilakukan dengan membentuk model awal menggunakan parameter radial. Jumlah titik sudut poligon ditentukan terlebih dahulu, kemudian setiap titik sudut diberikan nilai jari-jari awal.

Koordinat titik sudut dihitung menggunakan persamaan:

$$
x_j=x_0+r_j\cos\theta_j
$$

$$
y_j=y_0+r_j\sin\theta_j
$$

dengan:

- $x_0,y_0$ = koordinat titik pusat poligon;
- $r_j$ = jari-jari titik sudut ke-$j$;
- $\theta_j$ = sudut posisi titik sudut.

Model awal dibentuk dengan menggunakan nilai parameter yang berbeda dari model sebenarnya. Hal ini dilakukan agar proses inversi benar-benar menguji kemampuan program dalam memperkirakan kembali geometri sumber.

**Keluaran:**
- Parameter geometri awal.
- Koordinat titik sudut poligon.
- Visualisasi perbandingan model awal dan model sebenarnya.

#### **Tahap 3. Pemodelan Ke Depan (*Forward Modeling*)**

Tahap ketiga dilakukan untuk menghitung respons magnetik dari model geometri yang telah dibangun.

Dalam implementasi ini, sumber magnetik didiskretisasi menjadi elemen-elemen kecil. Setiap elemen dianggap sebagai dipol magnetik yang menghasilkan respons pada titik pengamatan.

Respons total dihitung dengan menjumlahkan kontribusi seluruh elemen sumber:

$$
\mathbf{B}_{total}=
\sum_{i=1}^{Q}\mathbf{B}_i
$$

dengan:

- $\mathbf{B}_{total}$ = medan magnet total hasil perhitungan;
- $\mathbf{B}_i$ = kontribusi medan magnet dari elemen ke-$i$;
- $Q$ = jumlah elemen diskret sumber.

Anomali medan magnet total dihitung berdasarkan proyeksi medan anomali terhadap arah medan magnet utama bumi.

Pendekatan ini digunakan sebagai penyederhanaan numerik agar pemodelan dapat dijalankan menggunakan Python tanpa harus membangun seluruh formulasi analitik prisma yang lebih kompleks.

**Keluaran:**
- Respons magnetik hasil pemodelan.
- Peta anomali magnetik.
- Kurva perbandingan respons model dan data sintetis.

#### **Tahap 4. Penyusunan Fungsi Objektif dan Regularisasi**

Tahap keempat dilakukan dengan menghitung perbedaan antara data anomali magnetik sintetis dan respons model awal.

Residual dihitung menggunakan:

$$
e_i=d_i^{obs}-d_i^{cal}
$$

Fungsi ketidakcocokan data dihitung menggunakan jumlah kuadrat residual:

$$
\phi(\mathbf{p})=
\sum_{i=1}^{N}
\left(d_i^{obs}-d_i^{cal}\right)^2
$$

Selanjutnya, fungsi ketidakcocokan digabungkan dengan kendala regularisasi sederhana untuk menjaga keteraturan geometri sumber.

Fungsi objektif yang digunakan dalam implementasi disederhanakan menjadi:

$$
\Gamma(\mathbf{p})=
\phi(\mathbf{p})+
\alpha_1\varphi_1+
\alpha_2\varphi_2+
\alpha_3\varphi_3
$$

dengan:

- $\varphi_1$ = kendala perubahan jari-jari antar titik sudut yang berdekatan;
- $\varphi_2$ = kendala terhadap besar nilai jari-jari;
- $\varphi_3$ = kendala terhadap perubahan parameter geometri.

Regularisasi tersebut digunakan sebagai penyederhanaan untuk menunjukkan pengaruh keteraturan model terhadap proses inversi. Implementasi ini tidak dimaksudkan untuk mereproduksi seluruh tujuh kendala regularisasi yang digunakan dalam paper acuan.

**Keluaran:**
- Nilai residual.
- Nilai fungsi ketidakcocokan data.
- Nilai regularisasi.
- Nilai fungsi objektif total.

#### **Tahap 5. Optimasi Parameter Geometri**

Tahap kelima merupakan proses utama inversi. Optimasi dilakukan untuk memperkirakan nilai parameter geometri yang menghasilkan respons magnetik mendekati data sintetis.

Parameter yang dioptimasi meliputi:

1. Jari-jari setiap titik sudut poligon.
2. Koordinat titik pusat poligon.
3. Ketebalan prisma.

Optimasi dilakukan menggunakan metode *nonlinear least squares* dengan batas parameter. Pendekatan ini dipilih agar optimasi dapat dijalankan secara praktis menggunakan pustaka SciPy.

Pada setiap iterasi, program akan:
- Membentuk kembali geometri sumber berdasarkan parameter terbaru.
- Menghitung respons magnetik melalui pemodelan ke depan.
- Menghitung residual terhadap data sintetis.
- Mengevaluasi fungsi objektif dan regularisasi.
- Memperbarui parameter geometri hingga memenuhi kriteria konvergensi.

**Keluaran:**
- Parameter geometri hasil inversi.
- Nilai fungsi objektif setelah optimasi.
- Riwayat konvergensi.
- Geometri sumber hasil inversi.

#### **Tahap 6. Evaluasi Hasil Inversi**

Tahap keenam dilakukan untuk mengevaluasi kemampuan program dalam memperkirakan kembali geometri sumber sebenarnya.

Evaluasi dilakukan dengan membandingkan model hasil inversi terhadap model sebenarnya yang digunakan dalam pembentukan data sintetis.

Perbandingan respons magnetik dilakukan melalui grafik data sintetis dan hasil pemodelan. Selain itu, residual dihitung untuk mengetahui perbedaan antara kedua respons.

Evaluasi tambahan menggunakan *Root Mean Square Error* (RMSE) dengan persamaan:

$$
RMSE=
\sqrt{
\frac{1}{N}
\sum_{i=1}^{N}
\left(d_i^{obs}-d_i^{cal}\right)^2
}
$$

Perbandingan parameter geometri juga dilakukan untuk mengetahui sejauh mana hasil inversi mendekati model sebenarnya.

**Keluaran:**
- Grafik anomali pengamatan dan hasil pemodelan.
- Peta residual.
- Nilai RMSE.
- Perbandingan parameter geometri sebenarnya dan hasil inversi.

#### **Tahap 7. Visualisasi Geometri Sumber Tiga Dimensi**

Tahap terakhir dilakukan dengan membangun visualisasi tiga dimensi dari model sumber sebenarnya, model awal, dan model hasil inversi.

Visualisasi dibangun berdasarkan koordinat titik sudut poligon dan kedalaman prisma. Setiap model ditampilkan agar perubahan geometri selama proses inversi dapat diamati dengan jelas.

Visualisasi ini digunakan untuk memperlihatkan kemampuan parameterisasi radial dalam memperkirakan bentuk dan ukuran sumber magnetik bawah permukaan.

**Keluaran:**
- Visualisasi model sumber sebenarnya.
- Visualisasi model geometri awal.
- Visualisasi model hasil inversi.
- Perbandingan geometri sumber dalam bentuk tiga dimensi.

### **1.4 Rencana Keluaran Implementasi**

| No. | Keluaran | Keterangan |
|---|---|---|
| 1 | Data sintetis | Data anomali magnetik hasil pemodelan |
| 2 | Model awal | Geometri prisma sebelum inversi |
| 3 | Peta anomali magnetik | Distribusi anomali pada area pengamatan |
| 4 | Hasil forward modeling | Respons magnetik model sumber |
| 5 | Fungsi objektif | Nilai ketidakcocokan data dan regularisasi |
| 6 | Hasil inversi | Parameter geometri setelah optimasi |
| 7 | Evaluasi model | Residual dan nilai RMSE |
| 8 | Visualisasi 3D | Perbandingan geometri sebenarnya, awal, dan hasil inversi |

### **1.5 Perangkat dan Pustaka Python**

Implementasi dilakukan menggunakan Python melalui Jupyter Notebook dengan pustaka berikut:

| Pustaka | Kegunaan |
|---|---|
| NumPy | Operasi numerik dan pengelolaan parameter |
| SciPy | Optimasi nonlinear dan perhitungan numerik |
| Matplotlib | Visualisasi peta anomali, residual, dan grafik |
| Pandas | Pengelolaan data hasil perhitungan |

Seluruh proses disusun secara bertahap dalam Jupyter Notebook agar setiap perhitungan dapat diperiksa dan hasilnya dapat divisualisasikan.

---


## **PAPER 3**
<div align="center">


</div>

# **PAPER — ERT Monitoring of Soil Saturation for Shallow Landslide Conditions**

> **Paper acuan:** Wicki, A., & Hauck, C. (2022). *Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography*. *Vadose Zone Journal, 21*, e20204. https://doi.org/10.1002/vzj2.20204  
> **Tujuan dokumen:** spesifikasi kerja untuk membangun implementasi komputasi yang terstruktur berdasarkan prinsip paper. Plan ini merupakan rancangan pekerjaan; bukan bukti bahwa data sudah diproses atau hasil sudah diperoleh.

## **1. Project Objective**

Mengimplementasikan alur pemantauan perubahan resistivitas dan kejenuhan tanah menggunakan Electrical Resistivity Tomography (ERT), dengan tujuan menganalisis respons infiltrasi yang relevan terhadap kondisi lereng rawan longsor.

Implementasi mengadaptasi alur utama paper, yaitu:

1. menyiapkan dan memeriksa data ERT;
2. melakukan filtering dan koreksi temperatur;
3. menghasilkan model resistivitas melalui inversi;
4. mengkalibrasi hubungan resistivitas–kelembapan menggunakan Archie’s law;
5. menghitung VWC dan derajat kejenuhan;
6. mengidentifikasi event infiltrasi;
7. menghitung antecedent saturation dan saturation increase;
8. membandingkan hasil ERT dengan sensor dan menganalisis variasi spasial-temporal.

**Batas klaim:** implementasi awal merupakan adaptasi metode pada data yang tersedia, bukan reproduksi penuh penelitian Napf. Reproduksi penuh memerlukan konfigurasi alat, data mentah, sensor, parameter petrofisika, dan kondisi lapangan yang sebanding.

## **2. Scope and Non-Goals**

### **2.1 Scope**

Pekerjaan mencakup:
- audit dan dokumentasi data ERT;
- pengelolaan koordinat elektroda, topografi, waktu, dan konfigurasi;
- quality control data resistivitas semu;
- koreksi temperatur bila data tersedia;
- inversi ERT menggunakan RES2DINV atau perangkat lunak/metode yang setara dan terdokumentasi;
- pengolahan hasil inversi menjadi seri waktu dan profil kedalaman;
- kalibrasi Archie’s law jika tersedia data sensor pembanding;
- perhitungan VWC, saturation, antecedent saturation, dan saturation increase;
- validasi statistik;
- visualisasi, ekspor tabel, dan penyusunan report.

### **2.2 Non-Goals**

Tahap awal **tidak** bertujuan:
- memprediksi waktu pasti terjadinya longsor;
- menghitung faktor keamanan lereng tanpa data geoteknik dan model stabilitas yang memadai;
- mengklaim bahwa resistivitas secara langsung sama dengan kadar air;
- menerapkan parameter Archie dari Swiss ke lokasi baru tanpa kalibrasi;
- mereproduksi semua hasil paper jika data asli tidak tersedia;
- mengganti sensor kelembapan/tensiometer dengan ERT tanpa validasi;
- menganggap nilai kejenuhan di atas 100% sebagai hasil fisik yang benar.

## **3. Required Inputs and Data Structure**

### **3.1 Required data**

| Data | Variabel minimum | Satuan / format | Prioritas |
|---|---|---|---|
| Data ERT mentah | waktu, A-B-M-N, arus, beda potensial, resistivitas semu, error/stack | Ω m, A, V, timestamp | wajib |
| Geometri lintasan | ID elektroda, jarak, koordinat, elevasi | m, koordinat | wajib |
| Topografi | elevasi sepanjang lintasan | m | wajib untuk inversi bertopografi |
| Data sensor kelembapan | VWC, kedalaman, waktu | m³/m³ atau %, m, timestamp | wajib untuk kalibrasi/validasi |
| Data EC dan dielectric permittivity | EC, ε, waktu, kedalaman | satuan sesuai sensor | diperlukan bila menghitung resistivitas air pori seperti paper |
| Data temperatur tanah | temperatur menurut kedalaman dan waktu | °C | diperlukan untuk koreksi temperatur |
| Data tensiometer | soil water potential | kPa atau satuan sensor | sangat dianjurkan |
| Data hujan | waktu dan jumlah/intensitas hujan | mm, mm/jam | wajib untuk identifikasi event |
| Sifat tanah | porositas, bulk density, tekstur, kandungan liat | fraksi, g/cm³, % | diperlukan untuk interpretasi dan Archie |
| Data longsor | waktu, lokasi, tipe kejadian | timestamp, koordinat, kategori | diperlukan untuk analisis keterkaitan longsor |

### **3.2 Suggested folder structure**

```text
ERT_LANDSLIDE_PROJECT/
│
├── data/
│   ├── raw/
│   │   ├── ert/
│   │   ├── electrodes/
│   │   ├── topography/
│   │   ├── soil_sensors/
│   │   ├── rainfall/
│   │   └── soil_properties/
│   ├── processed/
│   │   ├── ert_filtered/
│   │   ├── temperature_corrected/
│   │   ├── inversion/
│   │   └── saturation/
│   └── events/
│
├── notebooks/
│   └── REPORT_ERT_LANDSLIDE.ipynb
│
├── outputs/
│   ├── tables/
│   ├── figures/
│   ├── models/
│   └── logs/
│
├── docs/
│   ├── PAPER_NOTE.md
│   ├── SKILLS.md
│   ├── IMPLEMENTATION_PLAN.md
│   ├── HANDOVER.md
│   └── REPORT.md
│
└── README.md
```

Data mentah harus dipertahankan tanpa perubahan. Semua hasil pemrosesan disimpan di folder terpisah.

## **4. Methodological Framework**

Alur utama implementasi:

```text
Raw ERT + Electrode Geometry + Topography
                    |
                    v
          Data Audit and QC
                    |
                    v
       Apparent Resistivity Filtering
                    |
                    v
        Temperature Correction
                    |
                    v
              ERT Inversion
                    |
                    v
       Resistivity Model per Time
                    |
                    +---------------------+
                    |                     |
                    v                     v
          Soil Sensor Data        Rainfall / Temperature
                    |                     |
                    v                     v
       Petrophysical Calibration   Infiltration Event ID
                    |
                    v
       Archie’s Law: VWC / Saturation
                    |
                    v
     Antecedent Saturation and ΔS
                    |
                    v
       Spatial-Temporal Statistics
                    |
                    v
       Validation, Interpretation,
           Figures and Report
```

Koreksi temperatur secara prinsip dilakukan pada resistivitas sebelum interpretasi hidrologi. Jika perangkat inversi menerima data yang sudah dikoreksi, urutan koreksi harus konsisten dan didokumentasikan. Jangan melakukan koreksi yang sama dua kali.

## **5. Implementation Stages**

### **Stage 1 — Project Setup and Data Inventory**

**Tujuan:** menyiapkan lingkungan kerja, memeriksa ketersediaan data, dan menetapkan format input.

**Pekerjaan:**
1. Membuat folder proyek.
2. Menentukan bahasa implementasi (Python atau MATLAB).
3. Mencatat versi perangkat lunak dan pustaka.
4. Menginventarisasi file ERT, topografi, geometri elektroda, sensor, hujan, dan sifat tanah.
5. Memeriksa nama kolom, satuan, format waktu, nilai kosong, dan jumlah record.
6. Membuat metadata dataset.

**Output:**
- tabel inventaris data;
- ringkasan jumlah record;
- daftar data tersedia dan belum tersedia;
- file konfigurasi proyek.

**Acceptance criteria:**
- setiap file memiliki sumber dan satuan yang jelas;
- timestamp dapat dibaca;
- koordinat elektroda konsisten;
- data mentah tidak tertimpa.

### **Stage 2 — ERT Data Quality Control**

**Tujuan:** mengidentifikasi pengukuran yang tidak valid sebelum inversi.

**Pekerjaan:**
1. Memeriksa nilai resistivitas semu, arus, beda potensial, dan error pengukuran.
2. Memeriksa datum duplikat dan data kosong.
3. Mengidentifikasi deviasi pengukuran berulang.
4. Menandai nilai tidak fisik atau di luar rentang alat.
5. Menguji outlier berdasarkan distribusi dan tingkat kedalaman.
6. Menyimpan tabel data valid dan daftar datum yang dihapus.
7. Membuat grafik distribusi resistivitas sebelum dan sesudah filtering.

**Acuan paper:**
- deviasi pengukuran berulang >5% diperiksa/dihapus;
- resistivitas semu ≤0 Ω m atau >1.000 Ω m dihapus;
- deviasi relatif terhadap mean pada kedalaman yang sama >0,8 dihapus.

Ambang tersebut merupakan parameter paper dan hanya boleh digunakan setelah diuji kesesuaiannya dengan alat dan dataset baru.

**Output:**
- `ert_qc_summary.csv`;
- `ert_filtered.csv`;
- `ert_rejected_data.csv`;
- grafik QC.

**Acceptance criteria:**
- jumlah datum awal, valid, dan terbuang dapat direkonsiliasi;
- alasan penghapusan tercatat;
- tidak ada filtering tersembunyi.

### **Stage 3 — Electrode Geometry and Topography Preparation**

**Tujuan:** memastikan geometri model sesuai dengan posisi elektroda di lapangan.

**Pekerjaan:**
1. Membuat tabel ID dan posisi setiap elektroda.
2. Memeriksa jarak antar elektroda.
3. Memasukkan elevasi dan topografi lintasan.
4. Memeriksa urutan elektroda dan orientasi lintasan.
5. Memastikan geometri sama untuk setiap waktu pengukuran atau mencatat perubahannya.

**Output:**
- `electrode_geometry.csv`;
- profil topografi;
- skema lintasan dan elektroda.

**Acceptance criteria:**
- semua ID elektroda pada data akuisisi memiliki posisi;
- jarak dan elevasi dapat diverifikasi;
- tidak ada mismatch antara geometri dan data ERT.

### **Stage 4 — Temperature Correction**

**Tujuan:** mengurangi perubahan resistivitas yang disebabkan oleh variasi temperatur.

**Pekerjaan:**
1. Membaca temperatur tanah menurut waktu dan kedalaman.
2. Memeriksa missing data dan outlier temperatur.
3. Menginterpolasi temperatur pada kedalaman yang tidak memiliki sensor bila diperlukan.
4. Menghitung temperatur representatif untuk setiap tingkat kedalaman.
5. Menerapkan koreksi resistivitas berdasarkan metode yang dipilih.
6. Menyimpan nilai sebelum dan sesudah koreksi.

**Acuan paper:** temperatur 0–0,87 m diperkirakan dari sensor terdekat; kedalaman lebih besar diekstrapolasi dengan fungsi sinusoidal; nilai temperatur berbobot digunakan untuk koreksi.

**Output:**
- `temperature_profile.csv`;
- `ert_temperature_corrected.csv`;
- grafik temperatur dan dampak koreksi.

**Acceptance criteria:**
- rumus koreksi dan referensinya dicatat;
- satuan temperatur dan resistivitas konsisten;
- data sebelum dan sesudah koreksi tetap tersedia.

Jika data temperatur tidak tersedia, tahap ini harus diberi status `not performed`; jangan membuat nilai koreksi fiktif.

### **Stage 5 — ERT Inversion**

**Tujuan:** menghasilkan penampang distribusi resistivitas bawah permukaan untuk setiap waktu pengukuran.

**Pekerjaan:**
1. Menyiapkan data resistivitas semu yang telah lolos QC.
2. Menetapkan konfigurasi elektroda dan topografi.
3. Menjalankan inversi dengan RES2DINV atau perangkat lunak/metode lain yang terdokumentasi.
4. Menggunakan parameter inversi yang konsisten antarwaktu.
5. Mencatat jumlah iterasi, RMSE, damping/regularization, dan ukuran sel.
6. Memeriksa pseudosection, model inversi, dan residual.
7. Mengekspor model resistivitas per waktu ke format yang dapat dibaca notebook.

**Acuan paper:** RES2DINV, *smoothness-constrained least squares*, ukuran sel horizontal 0,125 m, maksimum lima iterasi, dan kriteria perubahan RMSE kurang dari 5%.

**Output:**
- model resistivitas tiap timestamp;
- `inversion_summary.csv`;
- pseudosection dan penampang inversi;
- log parameter inversi.

**Acceptance criteria:**
- setiap model memiliki timestamp dan parameter inversi;
- RMSE dan residual diperiksa, bukan hanya disimpan;
- topografi dan geometri elektroda diterapkan dengan benar;
- model yang gagal tidak digabungkan ke analisis kejenuhan tanpa penandaan.

### **Stage 6 — Soil Sensor Preparation and Alignment**

**Tujuan:** menyiapkan data pembanding untuk kalibrasi dan validasi.

**Pekerjaan:**
1. Membaca VWC, EC, dielectric permittivity, temperatur, dan SWP jika tersedia.
2. Memeriksa satuan dan kedalaman sensor.
3. Mengubah waktu ke zona waktu yang konsisten.
4. Mengagregasi data ke interval yang sebanding dengan waktu ERT.
5. Menentukan sel/lokasi ERT yang paling sesuai dengan sensor.
6. Menyusun pasangan data ERT–sensor per kedalaman dan waktu.

**Output:**
- `sensor_clean.csv`;
- `ert_sensor_pairs.csv`;
- grafik time series sensor dan ERT.

**Acceptance criteria:**
- pasangan data memiliki timestamp dan kedalaman yang jelas;
- tidak ada pencocokan sensor dengan sel ERT yang tidak berdekatan tanpa alasan;
- data yang hilang ditandai dan tidak diisi tanpa metode yang jelas.

Jika sensor tidak tersedia, kalibrasi dan validasi kuantitatif Archie tidak dapat diklaim setara dengan paper. Analisis perubahan resistivitas masih dapat dilakukan sebagai analisis geofisika, dengan batas interpretasi yang lebih ketat.

### **Stage 7 — Petrophysical Calibration Using Archie’s Law**

**Tujuan:** mengestimasi hubungan resistivitas dan kelembapan/kejenuhan berdasarkan kondisi tanah setempat.

**Persamaan:**

\[
\rho=\rho_w\Phi^{-m}S^{-n}
\]

\[
S=\left(\frac{\rho}{\rho_w\Phi^{-m}}\right)^{-1/n}
\]

\[
\theta_v=\Phi S
\]

**Pekerjaan:**
1. Menentukan porositas dari pengukuran tanah atau sumber yang dapat dipertanggungjawabkan.
2. Menentukan resistivitas air pori \(\rho_w\) dari data EC/sensor dengan pendekatan yang sesuai.
3. Menentukan pasangan data ERT dan VWC sensor.
4. Menetapkan rentang pencarian \(m,n\) berdasarkan sifat tanah dan literatur.
5. Melakukan pencarian parameter (misalnya grid/random search dengan seed tetap).
6. Menghitung prediksi VWC untuk setiap kombinasi parameter.
7. Memilih parameter berdasarkan metrik kalibrasi yang ditentukan.
8. Menguji parameter pada data validasi yang tidak digunakan dalam kalibrasi.
9. Memeriksa nilai saturation di luar rentang fisik dan menyelidiki penyebabnya.

**Acuan paper:** 10.000 kombinasi acak; rentang \(m=1,3\)–3,0 dan \(n=0,1\)–4,0; porositas 0,31–0,32. Nilai tersebut adalah rentang dan hasil studi Napf, bukan parameter wajib untuk lokasi baru.

**Output:**
- tabel parameter Archie;
- `archie_calibration.csv`;
- grafik prediksi ERT vs sensor;
- metrik RMSE, MAE, bias, dan R².

**Acceptance criteria:**
- parameter dan satuannya tercatat;
- kalibrasi dan validasi dipisahkan;
- hasil diperiksa per kedalaman;
- ketidakpastian dan keterbatasan konduksi lempung dijelaskan;
- saturation >100% tidak diterima sebagai hasil fisik tanpa investigasi.

### **Stage 8 — VWC and Degree of Saturation Mapping**

**Tujuan:** mengubah model resistivitas menjadi produk hidrologi.

**Pekerjaan:**
1. Menerapkan parameter Archie yang telah dikalibrasi.
2. Menghitung saturation pada setiap sel model yang memenuhi syarat.
3. Menghitung VWC dari porositas dan saturation.
4. Menandai sel dengan kualitas rendah atau di luar rentang kalibrasi.
5. Menyusun penampang VWC dan saturation untuk setiap timestamp.
6. Menghitung perubahan relatif/absolut terhadap waktu acuan.

**Output:**
- penampang VWC;
- penampang saturation;
- tabel time series per kedalaman/area;
- peta perubahan kejenuhan.

**Acceptance criteria:**
- semua peta menggunakan skala dan koordinat yang konsisten;
- sel tidak valid ditandai;
- satuan dan rentang nilai dicantumkan;
- tidak ada ekstrapolasi diam-diam di luar rentang kalibrasi.

### **Stage 9 — Infiltration Event Detection**

**Tujuan:** mengidentifikasi event pembasahan dan menghitung parameter hidrologi yang digunakan paper.

**Pekerjaan:**
1. Mengolah data hujan dan menetapkan periode event.
2. Memeriksa respons resistivitas, VWC, saturation, dan SWP.
3. Menentukan awal event \(t_0\) dan akhir event \(t_{end}\).
4. Menghitung antecedent saturation.
5. Menghitung saturation increase.
6. Mencatat durasi, total hujan, intensitas, dan kondisi awal tanah.
7. Memeriksa event secara visual agar perubahan akibat noise tidak salah diidentifikasi sebagai infiltrasi.

**Persamaan:**

\[
S_{antecedent}=S(t_0)
\]

\[
\Delta S=S(t_{end})-S(t_0)
\]

**Output:**
- `infiltration_events.csv`;
- grafik setiap event;
- tabel antecedent saturation dan saturation increase.

**Acceptance criteria:**
- definisi awal dan akhir event konsisten;
- event didukung data hujan dan/atau respons sensor;
- event yang tidak pasti diberi label;
- tidak mengasumsikan semua penurunan resistivitas sebagai infiltrasi.

### **Stage 10 — Spatial and Temporal Statistical Analysis**

**Tujuan:** mengevaluasi variasi kejenuhan dalam waktu dan sepanjang lintasan.

**Pekerjaan:**
1. Menghitung mean, median, dan standard deviation kejenuhan.
2. Membagi lintasan menjadi area fokus berdasarkan geometri dan tujuan penelitian.
3. Menghitung statistik setiap area fokus.
4. Membuat grafik mean–SD untuk event infiltrasi.
5. Membandingkan statistik ERT dan sensor.
6. Menghitung RMSE, MAE, bias, dan R² per kedalaman serta keseluruhan.
7. Mengevaluasi kondisi sangat jenuh secara terpisah.
8. Menguji sensitivitas hasil terhadap parameter Archie dan filtering.

**Output:**
- tabel statistik spasial-temporal;
- scatter plot ERT–sensor;
- grafik time series;
- grafik mean–SD;
- tabel evaluasi per kedalaman.

**Acceptance criteria:**
- jumlah pasangan data dan rentang nilainya dilaporkan;
- metrik tidak hanya disajikan sebagai satu angka agregat;
- hasil kedalaman dengan korelasi rendah tetap dilaporkan;
- ketidakpastian pada kondisi sangat jenuh dibahas.

### **Stage 11 — Landslide Context and Interpretation**

**Tujuan:** menafsirkan hasil hidrologi dalam konteks potensi longsor dangkal.

**Pekerjaan:**
1. Menggabungkan waktu hujan dan event infiltrasi.
2. Membandingkan kondisi antecedent saturation antar-event.
3. Memeriksa data SWP/tensiometer jika tersedia.
4. Menghubungkan kondisi hidrologi dengan catatan kejadian longsor.
5. Membahas kondisi lereng, tanah, dan geologi.
6. Memisahkan indikasi kondisi kritis dari bukti kejadian longsor.

**Output:**
- tabel perbandingan event hujan dan kondisi tanah;
- interpretasi hidrologi lereng;
- bagian diskusi dan keterbatasan.

**Acceptance criteria:**
- klaim pemicu longsor didukung data;
- korelasi tidak ditulis sebagai sebab-akibat tanpa bukti;
- tidak mengklaim prediksi waktu longsor dari ERT saja.

### **Stage 12 — Final Visualization, Export, and Report**

**Tujuan:** menghasilkan artefak analisis yang dapat diperiksa dan diulang.

**Pekerjaan:**
1. Membuat visualisasi lokasi dan geometri lintasan.
2. Menyusun penampang resistivitas per waktu.
3. Menyusun penampang saturation/VWC.
4. Membuat grafik sensor–ERT dan statistik event.
5. Mengekspor tabel hasil dalam CSV.
6. Menyimpan gambar dalam PNG/TIFF dengan resolusi memadai.
7. Menyusun Report berdasarkan tahapan, pembahasan, dan kesimpulan.
8. Mencatat versi kode, pustaka, parameter, dan status eksekusi.

**Output:**
- notebook implementasi;
- tabel CSV;
- gambar hasil;
- log eksekusi;
- report akhir.

**Acceptance criteria:**
- notebook dapat dijalankan dari awal sampai akhir;
- semua tabel dan gambar berasal dari kode/data yang terdokumentasi;
- tidak ada angka hasil yang diketik manual tanpa sumber;
- report membedakan hasil paper dan hasil implementasi.

## **6. Planned Notebook Structure**

Notebook utama yang direncanakan:

| Bagian | Isi |
|---|---|
| 0 | Judul, paper acuan, tujuan, dan batas implementasi |
| 1 | Skills |
| 2 | Implementation Plan |
| 3 | Report — setup dan konfigurasi |
| 4 | Tahap 1: inventaris dan pembacaan data |
| 5 | Tahap 2: quality control ERT |
| 6 | Tahap 3: geometri elektroda dan topografi |
| 7 | Tahap 4: koreksi temperatur |
| 8 | Tahap 5: inversi ERT dan evaluasi RMSE |
| 9 | Tahap 6: pengolahan sensor dan pencocokan waktu |
| 10 | Tahap 7: kalibrasi Archie |
| 11 | Tahap 8: estimasi VWC dan saturation |
| 12 | Tahap 9: identifikasi infiltration events |
| 13 | Tahap 10: statistik spasial-temporal |
| 14 | Tahap 11: interpretasi dalam konteks longsor |
| 15 | Tahap 12: ekspor hasil dan visualisasi akhir |
| 16 | Pembahasan |
| 17 | Keterbatasan |
| 18 | Kesimpulan |
| 19 | Referensi |

Urutan kode dapat sedikit berbeda bila ada dependensi komputasi, tetapi urutan pelaporan harus tetap mudah ditelusuri.

## **7. Planned Outputs and Naming Convention**

| Jenis | Nama file yang disarankan |
|---|---|
| Ringkasan QC | `ert_qc_summary.csv` |
| Data ERT tersaring | `ert_filtered.csv` |
| Data ERT terkoreksi temperatur | `ert_temperature_corrected.csv` |
| Ringkasan inversi | `inversion_summary.csv` |
| Parameter Archie | `archie_calibration.csv` |
| Pasangan ERT–sensor | `ert_sensor_pairs.csv` |
| Hasil VWC | `vwc_estimates.csv` |
| Hasil saturation | `saturation_estimates.csv` |
| Event infiltrasi | `infiltration_events.csv` |
| Statistik spasial-temporal | `saturation_statistics.csv` |
| Grafik QC | `fig_01_ert_quality_control.png` |
| Penampang resistivitas | `fig_02_resistivity_sections.png` |
| Penampang kejenuhan | `fig_03_saturation_sections.png` |
| Validasi sensor | `fig_04_ert_sensor_validation.png` |
| Event infiltrasi | `fig_05_infiltration_events.png` |
| Statistik mean–SD | `fig_06_mean_sd_analysis.png` |

## **8. Risks and Mitigation**

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Data ERT mentah tidak lengkap | Inversi tidak dapat direproduksi | Gunakan hasil inversi yang tersedia dan nyatakan batasannya |
| Metadata elektroda tidak cocok | Geometri model salah | Audit ID, spasi, dan koordinat sebelum inversi |
| Kontak elektroda buruk | Datum outlier dan model tidak stabil | QC, pengukuran ulang bila memungkinkan, dan dokumentasi |
| Data temperatur tidak tersedia | Perubahan temperatur dapat tercampur dengan respons air | Nyatakan koreksi tidak dilakukan dan evaluasi dampaknya |
| Sensor pembanding tidak tersedia | Kalibrasi Archie tidak tervalidasi | Batasi interpretasi pada perubahan resistivitas; jangan klaim validasi kejenuhan |
| Kandungan lempung tinggi | Archie’s law dapat menyimpang | Karakterisasi tanah, kalibrasi lokal, dan analisis sensitivitas |
| Nilai saturation >100% | Estimasi tidak fisik | Periksa parameter, porositas, \(\rho_w\), inversi, dan kualitas data |
| Kondisi sangat jenuh | Resistivitas kurang sensitif dan ketidakpastian meningkat | Evaluasi terpisah dan laporkan ketidakpastian |
| Interval ERT jarang | Puncak infiltrasi dapat terlewat | Tingkatkan frekuensi pengukuran saat hujan bila memungkinkan |
| Perbedaan waktu sensor dan ERT | Validasi tidak sebanding | Sinkronisasi timestamp dan agregasi yang terdokumentasi |

## **9. Decision Log**

Keputusan berikut harus ditulis dan diperbarui selama implementasi:

| ID | Keputusan | Prinsip |
|---|---|---|
| D1 | Bahasa komputasi | Python atau MATLAB dipilih sebelum implementasi |
| D2 | Perangkat inversi | RES2DINV atau alternatif harus disebutkan dan versinya dicatat |
| D3 | Konfigurasi elektroda | Mengikuti akuisisi lapangan; tidak boleh direkayasa dari data yang tidak tersedia |
| D4 | Filtering | Ambang paper diuji terhadap distribusi dan kualitas dataset baru |
| D5 | Koreksi temperatur | Hanya dilakukan bila sumber temperatur dan rumus koreksi tersedia |
| D6 | Kalibrasi Archie | Dilakukan dengan data lokal; parameter Napf hanya referensi |
| D7 | Validasi | Pisahkan data kalibrasi dan validasi bila jumlah data memungkinkan |
| D8 | Infiltration event | Aturan awal/akhir event ditetapkan sebelum membandingkan event |
| D9 | Kondisi sangat jenuh | Analisis ketidakpastian dilaporkan terpisah |
| D10 | Klaim ilmiah | Tidak menyebut implementasi sebagai reproduksi penuh tanpa data dan prosedur lengkap |

## **10. Acceptance Criteria — Project Completion**

Implementasi dinyatakan selesai apabila:

1. Semua data input dan metadata memiliki sumber, satuan, dan timestamp yang jelas.
2. Data mentah dipertahankan dan seluruh langkah QC terdokumentasi.
3. Geometri elektroda dan topografi konsisten dengan akuisisi.
4. Hasil inversi disimpan bersama parameter dan RMSE.
5. Koreksi temperatur dilakukan atau secara eksplisit dinyatakan tidak tersedia.
6. Kalibrasi Archie menggunakan parameter lokal dan data pembanding, atau keterbatasan tanpa sensor dijelaskan.
7. VWC dan saturation diperiksa terhadap rentang fisik.
8. Event infiltrasi memiliki definisi dan tabel parameter yang dapat ditelusuri.
9. Validasi dilakukan per kedalaman dan metrik yang relevan.
10. Variasi spasial dan temporal disajikan dalam grafik/tabel.
11. Kondisi sangat jenuh dan area dengan kualitas data rendah dibahas.
12. Notebook berjalan dari awal sampai akhir tanpa error yang tidak ditangani.
13. Semua hasil dapat diekspor dan dibuat ulang.
14. Report tidak mencampurkan angka paper Wicki & Hauck (2022) dengan angka implementasi baru.

## **11. Relationship to the Original Paper**

| Aspek | Paper Wicki & Hauck (2022) | Rencana implementasi |
|---|---|---|
| Lokasi | Napf, Swiss | Lokasi proyek harus ditetapkan |
| Sistem | Syscal Junior | Mengikuti alat dan data yang tersedia |
| Konfigurasi | Wenner–Schlumberger | Mengikuti konfigurasi akuisisi |
| Elektroda | 48 per lintasan, spasi 0,25 m | Mengikuti geometri aktual |
| Inversi | RES2DINV, smoothness-constrained least squares | RES2DINV atau metode setara yang dicatat |
| Koreksi temperatur | Dilakukan | Dilakukan jika data temperatur tersedia |
| Kalibrasi Archie | 10.000 kombinasi acak dengan sensor | Kalibrasi lokal dan validasi terpisah |
| Sensor | VWC, EC/dielectric permittivity, tensiometer | Mengikuti data yang tersedia |
| Statistik | Antecedent saturation, saturation increase, mean–SD | Diadaptasi sesuai kelengkapan data |
| Hasil longsor | Satu kejadian sekitar 300 m dari lokasi pemantauan | Tidak diasumsikan; dianalisis jika ada data kejadian |

## **12. Preserve and Implementation Rules**

- Jangan mengubah atau menimpa data mentah.
- Jangan menyamakan resistivitas semu dengan resistivitas hasil inversi.
- Jangan menyamakan VWC dengan derajat kejenuhan.
- Jangan menggunakan parameter Archie paper sebagai nilai universal.
- Jangan menghapus nilai saturation di atas 100% tanpa investigasi dan dokumentasi.
- Jangan mengklaim koreksi temperatur jika tidak ada data atau metode yang mendukung.
- Jangan menyebut hasil sebagai prediksi longsor hanya karena kejenuhan meningkat.
- Pisahkan hasil artikel asli dan hasil implementasi pada semua tabel, grafik, dan narasi.
- Setiap tahap harus memiliki input, proses, output, dan kriteria selesai.

**Status awal Implementation Plan:** `planned`. Data ERT dan sensor untuk lokasi implementasi belum disediakan dalam berkas yang diperiksa. Tahap pertama saat memulai pekerjaan adalah menginventarisasi data dan memastikan ketersediaan metadata akuisisi.


---

## **PAPER 4**
<div align="center">


</div>

# IMPLEMENTATION PLAN — Local Earthquake Tomography Beneath Okmok Caldera

> **Paper acuan:** Kasatkina et al. (2022), *Multiple Magma Sources Beneath the Okmok Caldera as Inferred From Local Earthquake Tomography*. https://doi.org/10.1029/2022JB024656  
> **Dataset/kode:** https://doi.org/10.5281/zenodo.6475984  
> **Tujuan:** merancang reproduksi dan analisis pendamping berbasis data dan kode yang disediakan penulis. Plan ini bukan bukti bahwa inversi LOTOS sudah dijalankan.

## 1. Project Objective

Membangun workflow yang dapat diaudit untuk:
1. memeriksa katalog gempa lokal dan waktu tiba P/S;
2. menerapkan kriteria seleksi event dan pick;
3. memetakan jaringan stasiun dan sebaran hiposenter;
4. menjalankan tomografi dengan LOTOS sesuai dokumentasi penulis;
5. memeriksa residual dan ray coverage;
6. mengevaluasi resolusi melalui synthetic tests;
7. menganalisis model Vp, Vs, dan Vp/Vs;
8. memvisualisasikan penampang horizontal dan vertikal;
9. menafsirkan struktur magma dengan menyertakan ketidakpastian.

## 2. Scope and Non-Goals

### 2.1 Scope
- Menggunakan data Okmok yang dirilis penulis.
- Menjaga data mentah tetap utuh.
- Mereproduksi kriteria seleksi data.
- Menjalankan kode LOTOS resmi.
- Menganalisis keluaran model dan uji resolusi.
- Membuat tabel, grafik, dan notebook pelaporan.

### 2.2 Non-Goals
- Menulis ulang seluruh LOTOS solver di Python.
- Mengklaim hasil inversi baru tanpa menjalankan LOTOS.
- Menganggap rasio Vp/Vs tinggi sebagai bukti langsung magma.
- Menginterpretasikan area tanpa ray coverage sebagai struktur yang terpetakan dengan baik.
- Menghasilkan prediksi erupsi atau waktu erupsi dari tomografi saja.

## 3. Required Inputs

| Input | Isi minimum | Status/sumber |
|---|---|---|
| LOTOS source package | Kode Fortran dan konfigurasi | Zenodo 10.5281/zenodo.6475984 |
| Arrival-time data | Event, stasiun, fase P/S, waktu tiba | Arsip Zenodo |
| Station metadata | ID, koordinat, elevasi | Arsip Zenodo |
| Initial velocity model | Vp dan rasio Vp/Vs awal | Paper/README |
| Relocation output | Koordinat dan kedalaman hiposenter | Hasil LOTOS |
| Tomography output | Vp, Vs, node coordinates, depth | Hasil LOTOS |
| Ray coverage | Densitas/coverage node atau lintasan | Hasil LOTOS |
| Synthetic test output | Checkerboard dan model realistis | Hasil LOTOS |
| Paper figures/tables | Acuan pemeriksaan | PDF artikel |

## 4. Recommended Folder Structure

```text
OKMOK_TOMOGRAPHY/
├── data/
│   ├── raw/
│   │   └── LOTOS_OKMOK.zip
│   ├── extracted/
│   ├── processed/
│   └── exports/
│       ├── events.csv
│       ├── picks.csv
│       ├── stations.csv
│       ├── vp_model.csv
│       ├── vs_model.csv
│       └── ray_coverage.csv
├── lotos/
│   └── [folder hasil ekstraksi kode resmi]
├── notebooks/
│   └── REPORT_OKMOK.ipynb
├── outputs/
│   ├── figures/
│   ├── tables/
│   └── logs/
└── docs/
    ├── PAPER_NOTE_OKMOK.md
    ├── SKILLS_OKMOK.md
    ├── IMPLEMENTATION_PLAN_OKMOK.md
    └── HANDOVER_OKMOK.md
```

## 5. Workflow Overview

```text
Zenodo LOTOS package + paper
             |
             v
      Archive extraction
             |
             v
    Data dictionary / audit
             |
             v
 Event-pick-station validation
             |
             v
   Apply paper selection rules
             |
             v
   Run official LOTOS workflow
             |
             v
   Relocation + ray tracing
             |
             v
  3D Vp and Vs inversion (4 grids)
             |
             v
   Average model / 5 iterations
             |
             v
 Synthetic resolution assessment
             |
             v
    Vp/Vs and model visualization
             |
             v
 Scientific interpretation + report
```

## 6. Implementation Stages

### Stage 1 — Environment and Archive Setup

**Tasks**
1. Buat folder proyek.
2. Unduh arsip `LOTOS_OKMOK.ZIP` dari halaman Zenodo.
3. Catat ukuran, versi, tanggal unduh, dan checksum bila tersedia.
4. Ekstrak arsip tanpa mengubah file sumber.
5. Baca README resmi dan catat compiler Fortran, OS, serta dependensi.
6. Simpan salinan PDF paper sebagai sumber acuan.

**Output**
- arsip asli;
- folder hasil ekstraksi;
- `environment_notes.txt`;
- ringkasan struktur file.

**Acceptance criteria**
- arsip dapat dibuka;
- README dan data input ditemukan;
- kode sumber tidak diubah tanpa pencatatan.

### Stage 2 — Data Inventory and Dictionary

**Tasks**
1. Identifikasi file katalog event, pick fase, stasiun, model awal, dan konfigurasi.
2. Catat delimiter, header, satuan, format waktu, dan sistem koordinat.
3. Pastikan ID event dan stasiun konsisten.
4. Hitung jumlah event, pick P, pick S, dan stasiun.
5. Periksa missing value, duplikasi, serta rentang koordinat.

**Paper benchmark**
- 4.174 event awal;
- 19.249 pick P;
- 14.278 pick S;
- 13 stasiun.

**Output**
- data dictionary;
- inventaris CSV;
- laporan validasi ID dan nilai kosong.

### Stage 3 — Event and Pick Selection

**Rules from paper**
- pick count per event ≥8;
- horizontal distance from event to nearest station <20 km;
- P residual <0.5 s;
- S residual <0.85 s.

**Tasks**
1. Hitung jumlah pick per event.
2. Hitung jarak event ke stasiun terdekat dengan sistem koordinat/proyeksi yang benar.
3. Terapkan batas residual P dan S.
4. Simpan alasan lolos/tidak lolos untuk setiap event/pick.
5. Bandingkan jumlah hasil seleksi dengan benchmark paper.

**Paper benchmark after selection**
- 2.869 event;
- 17.040 pick P;
- 12.145 pick S;
- rata-rata 10,17 pick/event.

**Acceptance criteria**
- hasil seleksi dapat diulang;
- setiap ambang terdokumentasi;
- perbedaan dari jumlah paper dijelaskan, bukan dipaksa sama.

### Stage 4 — Station Network and Seismicity Visualization

**Tasks**
1. Plot lokasi 13 stasiun.
2. Plot episenter dengan simbol/warna berdasarkan kedalaman.
3. Buat penampang longitude–depth dan latitude–depth.
4. Tampilkan batas kaldera/topografi jika tersedia dari sumber data.
5. Tandai area di dalam dan di luar jaringan.

**Output**
- `station_event_map.png`;
- `event_depth_sections.png`;
- tabel statistik sebaran event.

**Acceptance criteria**
- koordinat dan satuan benar;
- skala peta dan kedalaman jelas;
- keterbatasan area luar jaringan disebutkan.

### Stage 5 — LOTOS Tomographic Inversion

**Tasks**
1. Baca README dan ikuti urutan workflow resmi.
2. Siapkan model awal 1D.
3. Jalankan grid-search lokasi sumber awal.
4. Jalankan relokasi dengan ray tracing bending.
5. Jalankan inversi simultan dVp, dVs, dan parameter relokasi.
6. Jalankan empat orientasi grid 0°, 22°, 45°, 66°.
7. Rata-ratakan hasil grid.
8. Ulangi hingga lima siklus sebagaimana paper.
9. Simpan log parameter dan residual tiap iterasi.

**Paper parameters**
- horizontal node spacing: 1 km;
- vertical node spacing: adaptif 0,5–3 km menurut ray coverage;
- initial Vp: 4,53; 4,73; 4,88; 5,11; 7,8 km/s pada kedalaman 1, 4, 7, 10, 30 km;
- initial Vp/Vs: 1,75;
- four grid orientations: 0°, 22°, 45°, 66°;
- five iteration cycles;
- least-squares with QR/LSQR, damping, and flattening.

**Output**
- relocated event catalog;
- Vp and Vs models;
- inversion logs;
- residual summary;
- node/ray coverage information.

**Acceptance criteria**
- kode selesai tanpa error;
- semua input dan parameter tercatat;
- output memiliki koordinat dan kedalaman;
- residual diperiksa terhadap benchmark paper.

### Stage 6 — Synthetic Resolution Tests

**Tasks**
1. Jalankan checkerboard horizontal sesuai konfigurasi paper.
2. Jalankan uji resolusi vertikal.
3. Jalankan synthetic models dengan geometri anomali realistis.
4. Bandingkan model sintetis awal dengan hasil pemulihan.
5. Identifikasi smearing, pelemahan amplitudo, dan area yang tidak pulih.

**Paper benchmark**
- checkerboard ±8%;
- ukuran anomali sekitar 5 km;
- interval horizontal 1 km;
- resolusi horizontal cukup baik hingga setidaknya 7 km;
- resolusi vertikal lebih lemah, dengan lapisan di bawah 12 km tidak terpulihkan pada salah satu pengujian.

**Acceptance criteria**
- setiap klaim struktur dikaitkan dengan bukti resolusi;
- area beresolusi buruk diberi mask/peringatan;
- tidak menafsirkan struktur yang tidak terpulihkan.

### Stage 7 — Vp, Vs, and Vp/Vs Analysis

**Tasks**
1. Pastikan apakah output berupa kecepatan absolut atau anomali persen.
2. Jika berupa anomali, konversi ke kecepatan absolut menggunakan model referensi yang benar.
3. Pasangkan node Vp dan Vs pada koordinat serta kedalaman yang sama.
4. Hitung Vp/Vs = Vp_abs / Vs_abs.
5. Mask nilai kosong, Vs tidak positif, dan node yang tidak memiliki dukungan data.
6. Buat peta horizontal pada level kedalaman terpilih.
7. Buat penampang vertikal mengikuti lintasan artikel.
8. Buat colorbar dan satuan yang konsisten.

**Output**
- `vp_vs_ratio.csv`;
- horizontal slices;
- vertical sections;
- ringkasan anomali.

**Acceptance criteria**
- rasio berasal dari kecepatan absolut;
- tidak ada pembagian nilai yang tidak kompatibel;
- satuan dan koordinat terdokumentasi.

### Stage 8 — Interpretation of Magma Plumbing System

**Tasks**
1. Identifikasi anomali Vp/Vs tinggi.
2. Periksa apakah anomali berkorespondensi dengan Vp/Vs, Vp, Vs, dan ray coverage.
3. Bandingkan posisi anomali dengan Cone A, B, D, dan Ahmanilix.
4. Periksa kedalaman dan kesinambungan anomali pada penampang.
5. Bandingkan dengan sintesis interpretasi artikel.
6. Pisahkan hasil observasi model dari interpretasi geologi.

**Paper interpretation anchors**
- deep conduit beneath northeastern caldera;
- main reservoir around 6–10 km;
- ductile layer around 2–5 km;
- shallow reservoir beneath Cone A, top at a few hundred meters and base around 5–6 km;
- vertical anomaly chain beneath Cone D/Ahmanilix.

**Acceptance criteria**
- interpretasi disertai bukti dari beberapa atribut;
- ketidakpastian resolusi dicantumkan;
- tidak menyatakan magma teramati langsung.

### Stage 9 — Reporting and Reproducibility

**Tasks**
1. Simpan data mentah dan hasil proses pada folder terpisah.
2. Simpan notebook dengan urutan eksekusi yang jelas.
3. Simpan tabel dan gambar dengan nama file deskriptif.
4. Catat versi LOTOS/compiler/Python.
5. Catat parameter inversi dan kriteria seleksi.
6. Bedakan paper benchmark dari hasil re-run.
7. Tulis diskusi dan keterbatasan.

**Outputs**
- notebook final;
- CSV hasil;
- PNG figure;
- log;
- report akhir.

## 7. Notebook Contents

`REPORT_OKMOK.ipynb` dirancang untuk:
1. menjelaskan konteks dan benchmark paper;
2. menetapkan direktori input/output;
3. memeriksa file dataset dan struktur arsip;
4. memuat tabel event, pick, dan stasiun bila sudah diekspor;
5. menerapkan/mengevaluasi kriteria seleksi;
6. membuat peta dan penampang sebaran gempa;
7. memuat model Vp dan Vs hasil LOTOS;
8. menghitung Vp/Vs dari kecepatan absolut;
9. membuat peta penampang horizontal/vertikal;
10. menyimpan hasil dan ringkasan keterbatasan.

## 8. Risks and Mitigation

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Format data tidak terdokumentasi | Salah membaca kolom/waktu | Baca README dan buat data dictionary |
| ID event/stasiun tidak konsisten | Join data salah | Validasi ID sebelum analisis |
| Jaringan stasiun tidak merata | Resolusi spasial tidak seragam | Gunakan ray coverage dan synthetic tests |
| Model berupa anomali persen | Rasio Vp/Vs salah | Konversi ke kecepatan absolut terlebih dahulu |
| LOTOS gagal dikompilasi | Inversi tidak berjalan | Ikuti compiler/platform pada README |
| Data luar jaringan | Hiposenter/model kurang akurat | Tandai sebagai area interpretasi kualitatif |
| Over-interpretasi anomali | Kesimpulan geologi terlalu kuat | Gabungkan Vp, Vs, Vp/Vs, resolusi, dan bukti lain |

## 9. Acceptance Criteria — Overall

Implementasi dianggap siap dilaporkan apabila:
1. sumber dan versi data diketahui;
2. kriteria seleksi dapat direproduksi;
3. jumlah event/pick setelah seleksi dapat dibandingkan dengan paper;
4. inversi LOTOS selesai dan parameter terdokumentasi;
5. residual dan synthetic tests dievaluasi;
6. Vp/Vs dihitung dari kecepatan absolut yang kompatibel;
7. setiap gambar dapat dihasilkan ulang dari notebook;
8. area beresolusi buruk ditandai;
9. hasil re-run dipisahkan dari angka artikel;
10. interpretasi tidak melampaui dukungan data.

## 10. Reference

Kasatkina, E., Koulakov, I., Grapenthin, R., Izbekov, P., Larsen, J. F., Al Arifi, N., & Qaysi, S. I. (2022). Multiple magma sources beneath the Okmok caldera as inferred from local earthquake tomography. *Journal of Geophysical Research: Solid Earth, 127*, e2022JB024656. https://doi.org/10.1029/2022JB024656

Dataset: Kasatkina, E., & Koulakov, I. (2022). *Data and program codes to reproduce the results of seismic tomography for Okmok*. Zenodo. https://doi.org/10.5281/zenodo.6475984


---

## **PAPER 5**

# IMPLEMENTATION PLAN — Demonstrasi Inversi Gabungan Monte Carlo untuk Estimasi Profil $V_S$ dan $D_S$ dari Data MASW Sintetis

### **1. Nama Proyek**
Demonstrasi Inversi Gabungan Monte Carlo untuk Estimasi Profil $V_S$ dan $D_S$ dari Data MASW Sintetis.

### **2. Tujuan**
Membuat demonstrasi komputasi yang menunjukkan bagaimana data kecepatan fase dan atenuasi fase dapat digunakan bersama untuk mencari model bawah permukaan tiga lapisan.

### **3. Ruang Lingkup**
- Menggunakan data sintetis, bukan data pengukuran lapangan.
- Menggunakan model tiga lapisan dengan parameter ketebalan, $V_S$, dan $D_S$.
- Menghasilkan kurva target sintetis dan noise.
- Melakukan pencarian Monte Carlo dan menghitung misfit gabungan dalam domain logaritmik.
- Menampilkan model referensi, model estimasi, dan kurva target-prediksi.

### **4. Asumsi dan Batasan Ilmiah**
1. Model bawah permukaan terdiri dari tiga lapisan dengan lapisan ketiga diperlakukan sebagai half-space.
2. Parameter densitas, $V_P$, dan rasio Poisson tidak diinversi dalam demonstrasi ini.
3. Forward model menggunakan bobot kedalaman yang bergantung pada panjang gelombang sebagai pendekatan ilustratif sensitivitas gelombang permukaan.
4. Forward model bukan solver eigen Rayleigh viskoelastik. Karena itu, hasil hanya menguji alur optimasi dan bukan estimasi geoteknik kuantitatif yang tervalidasi.
5. Hasil bergantung pada rentang prior, jumlah sampel, noise, dan seed acak.

### **5. Tahapan Kerja**

| Tahap | Kegiatan | Keluaran |
|---|---|---|
| 1 | Meninjau paper dan mengidentifikasi parameter | Paper Note |
| 2 | Menentukan kebutuhan komputasi dan batasan | Skills |
| 3 | Menetapkan model tiga lapisan dan rentang prior | Konfigurasi model |
| 4 | Membuat kurva sintetis $V_R$ dan $\alpha_R$ | Data target |
| 5 | Menjalankan Monte Carlo | Kumpulan model dan misfit |
| 6 | Memilih model dengan misfit minimum | Model estimasi |
| 7 | Membandingkan model dan kurva | Grafik dan tabel |
| 8 | Mencatat hasil, kendala, dan kelanjutan | Handover dan PPT |

### **6. Kriteria Penerimaan**
- Notebook dapat dijalankan dari awal hingga akhir tanpa input eksternal.
- Data sintetis dan seed acak dicatat.
- Misfit menggunakan kontribusi kecepatan fase dan atenuasi fase.
- Grafik model dan kurva target-prediksi tersedia.
- Keterbatasan forward model dijelaskan secara eksplisit.
- Tidak ada klaim bahwa hasil merupakan data lapangan atau reproduksi penuh paper.

### **7. Struktur Keluaran**
- `Paper_Note.md`
- `Skills.md`
- `Implementation_Plan.md`
- `Handover.md`
- `MASW_Monte_Carlo_Inversion.ipynb`
- `Presentasi_MASW.pptx`
