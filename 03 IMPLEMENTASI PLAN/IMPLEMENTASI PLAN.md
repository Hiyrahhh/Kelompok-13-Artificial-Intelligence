<div align="center">

# **IMPLEMENTASI PLAN**

</div>

## **PAPER 1**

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

## **2. PAPER 2**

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