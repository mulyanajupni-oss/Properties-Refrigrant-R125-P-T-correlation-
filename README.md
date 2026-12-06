# Kurva Termodinamika R125 (Ideal, Boyle, Joule Inversion, Joule-Thomson) dengan CoolProp

Notebook Python (`R125.ipynb`) untuk menghitung dan memplot **kurva-kurva karakteristik termodinamika** fluida **R125 (pentafluoroetana)** pada diagram **T–p** (skala logaritmik), menggunakan pustaka [CoolProp](http://www.coolprop.org/) dan persamaan keadaan *Helmholtz energy* (backend `HEOS`).

---

## Daftar Isi

1. [Gambaran Umum](#gambaran-umum)
2. [Kurva yang Dihitung](#kurva-yang-dihitung)
3. [Cara Kerja Algoritma](#cara-kerja-algoritma)
4. [Struktur Kode](#struktur-kode)
5. [Prasyarat & Instalasi](#prasyarat--instalasi)
6. [Cara Menjalankan](#cara-menjalankan)
7. [Parameter yang Dapat Diubah](#parameter-yang-dapat-diubah)
8. [Keluaran](#keluaran)
9. [Catatan & Keterbatasan](#catatan--keterbatasan)
10. [Referensi](#referensi)

---

## Gambaran Umum

Pada diagram T–p suatu fluida nyata terdapat beberapa kurva yang menandai perubahan perilaku termodinamika, misalnya batas di mana gas nyata berperilaku seperti gas ideal, atau di mana proses *throttling* mengubah dari pendinginan menjadi pemanasan. Notebook ini:

- mendefinisikan kelas dasar `CurveTracer` yang menelusuri sebuah kurva berdasarkan fungsi tujuan (*objective function*) tertentu,
- membuat empat subkelas, masing-masing untuk satu jenis kurva,
- menghitung kurva saturasi (kesetimbangan uap–cair) sebagai pembanding,
- menampilkan semuanya dalam satu grafik.

Fluida yang digunakan adalah **R125**, namun kode dapat diadaptasi untuk fluida lain yang tersedia di CoolProp.

## Kurva yang Dihitung

Kurva dicari sebagai himpunan titik (T, p) yang membuat fungsi tujuan bernilai nol. Dengan Z = pv/(RT) sebagai faktor kompresibilitas:

| Kelas | Kurva | Kondisi (fungsi tujuan = 0) | Makna fisik |
|---|---|---|---|
| `IdealCurveTracer` | Ideal Curve | Z − 1 = 0 | Titik di mana Z = 1 (volume sama dengan gas ideal) |
| `BoyleCurveTracer` | Boyle Curve | (∂Z/∂v)ᵀ = 0 | Kemiringan isoterm pada diagram Z–v sama dengan nol |
| `JouleInversionCurveTracer` | Joule Inversion Curve | (∂Z/∂T)ᵥ = 0 | Titik inversi koefisien Joule |
| `JouleThomsonCurveTracer` | Joule-Thomson Inversion Curve | (∂Z/∂T)ₚ = 0 | Koefisien Joule-Thomson berubah tanda (pendinginan ↔ pemanasan saat *throttling*) |
| — | Saturation Curve | Q = 0 (cairan jenuh) | Garis kesetimbangan uap–cair dari titik triple hingga titik kritis |

## Cara Kerja Algoritma

1. **Titik awal.** Pada tekanan awal `p0`, suhu yang memenuhi kondisi kurva dicari dengan metode Newton (`scipy.optimize.newton`) mulai dari tebakan `T0`.
2. **Penelusuran.** Dari titik saat ini, sebuah lingkaran kecil dibuat pada ruang (ln T, ln p) dengan radius 0,1. Titik berikutnya adalah perpotongan lingkaran tersebut dengan kurva, dicari memakai `scipy.optimize.brentq` terhadap sudut `t` dalam rentang ±π/2 dari arah sebelumnya.
3. **Pengulangan.** Langkah 2 diulang hingga maksimum 1000 iterasi.
4. **Kriteria berhenti.** Penelusuran berhenti jika:
   - suhu turun di bawah suhu titik triple, atau
   - tekanan melebihi 1000 × tekanan kritis, atau
   - `brentq` gagal menemukan akar (`ValueError`), yang pesannya dicetak ke layar.

Penelusuran dilakukan pada koordinat logaritmik agar langkah tetap proporsional di seluruh rentang suhu dan tekanan yang sangat lebar.

## Struktur Kode

```
CurveTracer                      # kelas dasar: inisialisasi, pencarian titik awal, penelusuran kurva
├── IdealCurveTracer             # objective: Z - 1
├── BoyleCurveTracer             # objective: turunan Z terhadap v pada T tetap
├── JouleInversionCurveTracer    # objective: turunan Z terhadap T pada v tetap
└── JouleThomsonCurveTracer      # objective: turunan Z terhadap T pada p tetap
```

Metode penting pada `CurveTracer`:

| Metode | Fungsi |
|---|---|
| `__init__(backend, fluid, p0, T0)` | Membuat objek `AbstractState` CoolProp dan menghitung titik awal kurva |
| `objective_T(T, p, rho_guess)` | Fungsi tujuan sebagai fungsi suhu pada tekanan tetap (untuk titik awal) |
| `TPcoords(t, lnT, lnp, rlnT, rlnp)` | Mengubah sudut `t` menjadi koordinat (T, p) pada lingkaran di ruang log |
| `obj_circle(t, lnT, lnp)` | Fungsi tujuan yang dievaluasi di sepanjang lingkaran |
| `trace()` | Menjalankan penelusuran dan mengembalikan daftar `T` dan `P` |

Setiap subkelas hanya perlu mengimplementasikan `objective()` dan `starting_direction()`.

## Prasyarat & Instalasi

- Python 3.8 atau lebih baru
- Pustaka: `CoolProp`, `numpy`, `scipy`, `matplotlib`

```bash
pip install CoolProp numpy scipy matplotlib
```

Sel pertama notebook sudah memuat perintah `!pip install CoolProp`, sehingga notebook dapat langsung dijalankan di **Google Colab** atau Jupyter tanpa langkah tambahan (untuk `numpy`, `scipy`, dan `matplotlib` umumnya sudah tersedia di Colab).

## Cara Menjalankan

**Google Colab**
1. Unggah `R125.ipynb` ke Colab (atau buka langsung dari GitHub melalui *File → Open notebook → GitHub*).
2. Pilih *Runtime → Run all*.

**Jupyter lokal**
```bash
git clone <url-repository-anda>
cd <nama-repository>
pip install CoolProp numpy scipy matplotlib jupyter
jupyter notebook R125.ipynb
```

## Parameter yang Dapat Diubah

| Parameter | Nilai di notebook | Keterangan |
|---|---|---|
| `backend` | `'HEOS'` | Backend CoolProp (persamaan keadaan Helmholtz multiparameter) |
| `fluid` | `'R125'` | Nama fluida; ganti untuk fluida lain, misalnya `'R134a'` atau `'Water'` |
| `p0` | `1e5` Pa | Tekanan awal penelusuran |
| `T0` | 900 K (Ideal), 800 K (Boyle), 1800 K (Joule Inversion), 1800 K (Joule-Thomson) | Tebakan suhu awal pada `p0` |
| `rlnT`, `rlnp` | `0.1` | Radius lingkaran pada ruang log (langkah penelusuran) di `TPcoords` |
| iterasi maksimum | `1000` | Pada metode `trace()` |

> **Tips:** jika mengganti fluida, nilai `T0` kemungkinan perlu disesuaikan agar metode Newton konvergen ke akar yang benar. Mulailah dengan tebakan yang jauh lebih tinggi dari suhu kritis fluida tersebut.

## Keluaran

Grafik tunggal berisi lima kurva pada sumbu T (K) vs p (Pa), keduanya berskala logaritmik:

- Ideal Curve
- Boyle Curve
- Joule Inversion Curve
- Joule-Thomson Curve
- Saturation Curve

Selama eksekusi, notebook juga mencetak nama setiap kurva yang sedang dihitung (`Ideal`, `Boyle`, `Joule Inversion`, `Joule-Thomson`, `Saturation Curve`) serta pesan galat dari `brentq` bila penelusuran berhenti lebih awal.

<!-- Opsional: simpan grafik hasil sebagai gambar lalu tampilkan di sini
![Kurva termodinamika R125](hasil_R125.png)
-->

## Catatan & Keterbatasan

- Hasil bergantung pada persamaan keadaan R125 di CoolProp; pada suhu dan tekanan yang sangat jauh di luar rentang validitas persamaan, nilai merupakan ekstrapolasi.
- Konvergensi sensitif terhadap tebakan awal `T0` dan ukuran langkah (`rlnT`, `rlnp`).
- Penelusuran dapat berhenti lebih awal jika `brentq` tidak menemukan perubahan tanda pada rentang sudut yang dicari.
- Komentar *docstring* pada kode memakai notasi Z sebagai penyederhanaan; implementasi sebenarnya menggunakan turunan parsial CoolProp (`first_partial_deriv`).

## Referensi

- CoolProp: <http://www.coolprop.org/>
- Bell, I. H., Wronski, J., Quoilin, S., Lemort, V. (2014). *Pure and Pseudo-pure Fluid Thermophysical Property Evaluation and the Open-Source Thermophysical Property Library CoolProp*. Industrial & Engineering Chemistry Research, 53(6), 2498–2508.
- SciPy optimize: <https://docs.scipy.org/doc/scipy/reference/optimize.html>

## Lisensi

Tambahkan lisensi sesuai kebutuhan repository Anda (misalnya MIT).
