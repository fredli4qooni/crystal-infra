# DESIGN.md: CRYSTAL.AI

## Identitas Produk

**CRYSTAL.AI** (Credit Risk Analysis & Scoring Technology) adalah aplikasi web operasional untuk penilaian risiko kredit, peninjauan keberatan nasabah sesuai Pasal 10 UU No. 27 Tahun 2022 (UU PDP), pemantauan *drift* model di produksi, serta audit keadilan (*fairness*) model pembelajaran mesin. Pengguna utamanya terdiri dari petugas lini depan (*frontliner*), analis peninjauan kredit (*credit reviewer*), dan administrator MLOps serta manajemen risiko perbankan.

## Design Read & Dial Liveliness

Reading this as: Aplikasi web penilaian risiko kredit dan MLOps untuk tim risiko perbankan, dengan bahasa visual Institutional Risk Clarity, dial ENERGY 1 / RHYTHM 2 / MOTION 1.

Dial: ENERGY 1 / RHYTHM 2 / MOTION 1

- **ENERGY 1 (Tenang dan Institusional):** Permukaan bersih, kontras tegas, tanpa efek *glow*, tanpa gradien dekoratif biru-ungu, dan tanpa animasi mencolok. Otoritas perbankan dibangun lewat presisi tipografi dan kerapian tabel.
- **RHYTHM 2 (Seimbang dengan Variasi Hierarki):** Setiap layar memiliki satu titik fokus keputusan utama. Komposisi antarhalaman bervariasi mengikuti kebutuhan kerja nyata (form simulasi dan grafik SHAP di halaman penilaian, antrean tinjauan di halaman keberatan, panel kontrol *canary* di halaman MLOps, matriks *fairness* di halaman audit), bukan mengulang susunan empat kartu statistik identik.
- **MOTION 1 (Fungsional dan Tenang):** Hanya transisi *hover*, fokus, pembukaan *drawer/modal*, dan indikator proses pemuatan. Tanpa animasi berdenyut atau mengambang tanpa henti. Seluruh transisi non-esensial dimatikan saat pengguna mengaktifkan `prefers-reduced-motion: reduce`.

## Palet Warna (Terverifikasi WCAG AA)

Seluruh pasangan warna teks dan latar berikut diukur menggunakan skrip pemeriksa kontras (`contrast-check.py`, rumus WCAG 2.x). Batas kelulusan minimum: 4.5:1 untuk teks normal dan 3.0:1 untuk teks besar (18px+) serta batas komponen antarmuka.

### Light Mode (Tema Bawaan)

Tema terang menjadi bawaan karena pekerjaan utama pengguna melibatkan pembacaan tabel angka finansial, alasan keputusan kredit, dan dokumen *Model Card* dalam durasi panjang.

| Peran Token | Nilai Hex | Penggunaan | Pasangan Kontras Terukur |
| :--- | :--- | :--- | :--- |
| Canvas | `#F7F6F2` | Latar utama halaman (*Warm Alabaster*) | Teks utama `#111827`: 16.40:1 (PASS) |
| Surface | `#FFFFFF` | Panel form, tabel, dan dialog (*Crisp Paper White*) | Teks utama `#111827`: 16.82:1+ terhadap slate gelap; teks sekunder `#4B5563`: 7.56:1 (PASS) |
| Border | `#D6D3CD` | Garis pemisah struktural dan batas kartu (*Warm Stone*) | Komponen input dan fokus memakai batas kontras lebih tegas (`#0F4C5C` atau `#4B5563`) |
| Primary Text | `#111827` | Judul, isi utama, dan nilai keputusan | 16.40:1 di atas `#F7F6F2` (PASS) |
| Secondary Text | `#4B5563` | Label form, keterangan tabel, dan teks bantu | 6.99:1 di atas `#F7F6F2` (PASS); 7.56:1 di atas `#FFFFFF` (PASS) |
| Brand Primary | `#0F4C5C` | Tombol aksi utama, indikator navigasi aktif, dan marka merek (*Deep Petroleum Teal*) | Teks `#FFFFFF` di atas `#0F4C5C`: 9.51:1 (PASS); teks `#0F4C5C` di atas `#FFFFFF`: 9.51:1 (PASS) |
| Risk: `APPROVE` | `#15803D` | Status risiko rendah (wajib disertai label teks) | 5.02:1 di atas `#FFFFFF` (PASS) |
| Risk: `MANUAL_REVIEW` | `#B45309` | Status risiko menengah (wajib disertai label teks) | 5.02:1 di atas `#FFFFFF` (PASS) |
| Risk: `REJECT` | `#B91C1C` | Status risiko tinggi (wajib disertai label teks) | 6.47:1 di atas `#FFFFFF` (PASS) |

### Dark Mode (Toggle Wajib Berfungsi Penuh)

Pengguna dapat beralih antara Light Mode dan Dark Mode lewat tombol pengubah tema di *header*. Seluruh warna, batas input, fokus *keyboard*, grafik, dan tabel wajib terverifikasi di kedua mode.

| Peran Token | Nilai Hex | Penggunaan | Pasangan Kontras Terukur |
| :--- | :--- | :--- | :--- |
| Canvas | `#0F1419` | Latar utama halaman (*Obsidian Slate*) | Teks utama `#F3F4F6`: 16.82:1 (PASS) |
| Surface | `#161E27` | Panel form, tabel, dan dialog | Teks utama `#F3F4F6`: 15.28:1 (PASS) |
| Secondary Text | `#9CA3AF` | Label form, keterangan tabel, dan teks bantu | 7.29:1 di atas `#0F1419` (PASS) |
| Brand Accent | `#2DD4BF` | Aksi utama, tautan aktif, dan indikator fokus | Teks `#0F1419` di atas `#2DD4BF`: 9.94:1 (PASS); teks `#2DD4BF` di atas `#161E27`: 9.03:1 (PASS) |
| Risk: `APPROVE` | `#4ADE80` | Status risiko rendah (wajib disertai label teks) | 9.65:1 di atas `#161E27` (PASS) |
| Risk: `MANUAL_REVIEW` | `#FBBF24` | Status risiko menengah (wajib disertai label teks) | 10.07:1 di atas `#161E27` (PASS) |
| Risk: `REJECT` | `#F87171` | Status risiko tinggi (wajib disertai label teks) | 6.08:1 di atas `#161E27` (PASS) |

**Catatan Kepatuhan Warna:**
- Warna semantik risiko tidak boleh berdiri sendiri (wajib dipasangkan dengan teks seperti `APPROVE`, `MANUAL_REVIEW`, atau `REJECT` beserta ikon/penanda bentuk yang relevan).
- Palet aktif dibatasi pada netral + satu warna inti merek (`#0F4C5C` / `#2DD4BF`) + tiga warna semantik risiko yang hanya muncul pada indikator keputusan dan grafik ambang batas.
- Batas elemen interaktif (input, select, tombol sekunder, indikator fokus) wajib memenuhi rasio kontras non-teks minimum 3.0:1 terhadap latar di sekitarnya.

## Tipografi & Alasan

- **Font UI dan Heading:** `Plus Jakarta Sans` (bobot 400, 500, 600, 700). Dipilih karena keterbacaan tinggi pada teks Bahasa Indonesia di layar kerja padat serta karakter humanis-profesional yang selaras dengan konteks institusi finansial (bukan pilihan bawaan generik seperti Inter atau Space Grotesk).
- **Font Data Tabular:** `IBM Plex Mono` dengan `font-variant-numeric: tabular-nums`. Dipakai **khusus** pada angka probabilitas gagal bayar, latensi (ms), skor PSI, rasio metrik evaluasi, dan string PII yang disamarkan (contoh: `3201********1234`), agar digit sejajar lurus saat dibandingkan di kolom tabel. Judul halaman tidak menggunakan monospace.
- **Skala Tipografi Responsif:** Ukuran judul memakai `clamp()` agar proporsional di ponsel, tablet, maupun desktop. Teks isi tidak boleh dipotong oleh container `overflow: hidden` dan tetap terbaca saat diperbesar hingga 200%.

## Logo & Aset Visual

- **Wordmark & Ikon Merek:** Tipografi `CRYSTAL.AI` dipadukan dengan ikon prisma geometris satu warna (`#0F4C5C` pada Light Mode, `#2DD4BF` pada Dark Mode). Bentuk prisma merepresentasikan transparansi dan kemampuan menjelaskan keputusan model risiko kredit.
- **Tanpa Aset Palsu:** Tidak menggunakan foto stok, avatar wajah fiktif, atau ilustrasi karakter generik. Identitas pengguna pada antarmuka ditampilkan dengan teks peran/username atau inisial sederhana. Seluruh grafik, statistik, dan angka evaluasi berasal langsung dari respons API dan artefak evaluasi dataset UCI nyata (bukan angka contoh karangan).

## Struktur Navigasi & Keputusan Per Layar

Antarmuka memakai *shell* aplikasi dengan *sidebar* kiri yang dapat diciutkan (`aria-expanded`, label ikon tetap memiliki `aria-label` saat diciutkan) dan berubah menjadi *drawer* navigasi pada layar ponsel (dilengkapi tombol pemicu berlabel, penutupan dengan tombol `Escape`, serta pengembalian fokus ke pemicu).

| Halaman | Peran yang Mengakses | Satu Keputusan Utama Pengguna | Elemen Konten Inti |
| :--- | :--- | :--- | :--- |
| **Login** | Publik | Masuk dengan kredensial peran yang sesuai | Form username/email dan kata sandi standar dengan validasi dan pesan galat jelas. **Tanpa tombol *quick login*** (kredensial demo hanya didokumentasikan di `README.md`). |
| **1. Ringkasan Eksekutif & Telemetri Nyata** | Semua peran (data disesuaikan hak akses) | Apakah layanan penilaian kredit berjalan sehat, cepat, dan terkendali hari ini? | Ringkasan telemetri aktual (latensi p50/p95, *cache hit rate* Redis, pembagian trafik *Champion* vs *Challenger*, status PSI terbaru, status *Fairness Gate*), dan daftar event audit terbaru dari PostgreSQL. |
| **2. Simulasi Penilaian Kredit, PII Masking, SHAP & Batch Benchmark** | `frontliner`, `reviewer`, `admin` | Apa keputusan risiko untuk pengajuan ini dan apa alasan utamanya? | Form pengajuan kredit (termasuk kolom opsional NIK, nama, nomor rekening untuk pembuktian *masking* PII secara langsung), hasil *Risk Tier* (`APPROVE` / `MANUAL_REVIEW` / `REJECT`), probabilitas gagal bayar, pratinjau string PII ter-masking, grafik Top-5 kontribusi SHAP berbahasa Indonesia, tombol pengajuan keberatan (untuk `REJECT` / `MANUAL_REVIEW`), serta tab *Batch Benchmark* untuk membandingkan latensi *batch* ONNX Runtime. |
| **3. Antrean Keberatan Manusia (Human-in-the-Loop)** | `reviewer`, `admin` (serta `frontliner` untuk memantau status pengajuan miliknya) | Apakah keputusan otomatis yang diajukan banding perlu dipertahankan atau diubah? | Daftar antrean keberatan dengan kolom pengambil keputusan di depan (ID, tanggal, tier awal, skor, status, SLA), panel detail berisi alasan SHAP model dan catatan nasabah, serta form keputusan akhir (*Setujui / Tolak Banding / Minta Dokumen*) beserta catatan audit wajib. |
| **4. MLOps, Monitor Drift (PSI), Retraining & Kontrol Canary / Rollback** | `admin` (baca terbatas untuk `reviewer` bila diizinkan) | Apakah model produksi mengalami *drift* dan amankah mempromosikan kandidat *Challenger*? | Grafik PSI per fitur terhadap baseline (dengan penanda ambang 0.10 dan 0.25), kontrol simulasi *data drift* dan *concept drift*, pemicu *retraining* asinkron dengan status progres nyata, tabel perbandingan *Champion vs Challenger* pada data uji terpisah, *slider* pembagian trafik *Canary* (0% sampai 100%), tombol promosi yang dijaga *Fairness Gate*, serta tombol *1-Click Rollback*. |
| **5. Audit Fairness & Live Model Card** | Semua peran terautentikasi | Apakah model adil lintas kelompok demografi dan apa batasan penerapannya? | Analisis *Equal Opportunity* (TPR / *Recall* per kelompok `SEX`, `EDUCATION`, `MARRIAGE`, `AGE`), matriks korelasi deteksi variabel proksi, serta *Model Card* terstruktur yang menarik seluruh angka langsung dari artefak evaluasi asli (*single source of truth*). |

## Alasan Keputusan Desain Utama (R-31)

- **Mengapa basis `#F7F6F2` + `#0F4C5C`?** Netral hangat mengurangi silau saat membaca angka finansial panjang, dan petroleum teal memberi identitas institusional perbankan yang tenang serta lulus kontras WCAG AA 9.51:1.
- **Mengapa `Plus Jakarta Sans` + `IBM Plex Mono`?** Sans-serif yang jernih menjaga kenyamanan baca kalimat Bahasa Indonesia, sementara monospace tabular menjaga kesejajaran kolom probabilitas, latensi, dan PSI.
- **Mengapa *radius* kecil-sedang yang konsisten (6px input/tombol, 8px panel)?** Membedakan elemen aksi dari panel informasi dan menghindari tampilan kapsul seragam yang mengaburkan fungsi komponen.
- **Mengapa bayangan sangat tipis dan hanya pada *modal/drawer* serta *popover*?** Sebagian besar permukaan duduk rata dengan batas garis tegas agar fokus mata tertuju pada angka risiko dan alasan keputusan.
- **Mengapa tanpa *badge* dekoratif dan tanpa *status dot* berkedip?** *Badge* hanya dipakai untuk status nyata (`APPROVE`, `MANUAL_REVIEW`, `REJECT`, status antrean, status job *retraining*, dan hasil *Fairness Gate*) agar setiap sinyal visual bermakna operasional.

## Standar Kualitas Antarmuka, Aksesibilitas & Responsivitas

- **Bahasa Antarmuka:** Bahasa Indonesia profesional. Istilah teknis baku seperti `Recall`, `F1`, `PR-AUC`, `PSI`, `SHAP`, `ONNX Runtime`, `gRPC`, `Canary`, `Rollback`, `Equal Opportunity`, `JWT`, dan `RBAC` tetap dipertahankan.
- **Elemen Semantik & Interaksi (R-32, R-39):** Seluruh aksi memakai `<button type="button|submit">`, seluruh navigasi memakai `<a href>` atau kontrol tab/route semantik yang valid. Tidak ada `div` atau `span` yang berperan sebagai tombol. Setiap kontrol aktif menampilkan `cursor: pointer`, kontrol nonaktif menampilkan `cursor: not-allowed`.
- **Keyboard & Fokus (R-32):** Urutan `Tab` mengikuti urutan visual, tombol dan tautan aktif via `Enter` atau `Space`, dialog/*drawer* dapat ditutup dengan `Escape`. Dilarang menghapus *outline* tanpa pengganti `:focus-visible` ber-kontras minimal 3.0:1 di Light maupun Dark Mode.
- **Target Sentuh & Responsif (R-03):** Setiap tombol dan tautan memiliki area sentuh minimal 44x44px dengan jarak antarelemen. Tata letak memiliki transisi nyata di ponsel (satu kolom, *drawer* navigasi, tabel dalam pembungkus gulir horizontal aman), tablet/laptop kecil (dua kolom adaptif), dan desktop lebar (tata letak penuh tanpa meluap horizontal).
- **Tiga Status Data Wajib (R-27):** Setiap layar atau komponen pemuat data memiliki *empty state* (menjelaskan alasan kosong dan tindakan berikutnya), *loading state* (menyebut data yang sedang dimuat), dan *error state* (menjelaskan kegagalan dan tombol coba ulang), semuanya jelas secara teks dan tidak bergantung warna saja.
- **Integritas Bukti (R-17, R-36, R-38):** Tidak ada angka *dummy* yang disamarkan sebagai statistik produksi, tidak ada klaim kepatuhan bersertifikat palsu, dan tidak ada umpan aktivitas pengguna fiktif.
