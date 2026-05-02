# Fase 1 — Fondasi Konseptual

**Estimasi waktu:** 1–2 minggu
**Bobot:** Ringan
**Bab buku terkait:** 1, 3, 4 (skip Bab 2)

---

## Tujuan Fase Ini

Sebelum membahas mekanika (cara kerja journal, debit/credit, dll), Anda perlu **gambaran besar dulu**. Fase ini menjawab tiga pertanyaan fundamental:

1. **Apa itu financial accounting?** Apa bedanya dengan tipe akuntansi lain?
2. **Siapa yang pakai laporan keuangan, dan untuk apa?** (Ini menentukan *requirement* software finance.)
3. **Siapa yang bikin aturan?** Regulator dan badan standar — yang aturannya akan jadi *business logic* di software Anda.

### Output Milestone

Setelah fase ini, Anda harus bisa:
- Menjelaskan dalam 30 detik apa fungsi tiap dari ketiga laporan keuangan utama
- Menyebutkan minimal 4 badan regulator/standar dan perannya
- Menjelaskan kenapa "compliance" jadi kata yang sangat penting di software finance
- Membuka laporan tahunan perusahaan publik (annual report / 10-K) tanpa panik

---

## 1.1 Apa Itu Financial Accounting?

### Definisi

**Financial accounting** adalah proses sistematis mencatat, mengklasifikasi, meringkas, dan melaporkan transaksi keuangan perusahaan kepada **pengguna eksternal** dalam format yang terstandar.

Kata kunci yang penting: **eksternal** dan **terstandar**.

### Eksternal vs Internal: Beda Tipe Akuntansi

Akuntansi punya beberapa "cabang" yang sering dicampur-aduk orang. Buat engineer, ini penting karena software yang Anda bangun mungkin melayani salah satu cabang spesifik:

| Tipe Akuntansi | Bahasa Indonesia | Pengguna Utama | Aturan Dibatasi? |
|----------------|------------------|----------------|------------------|
| **Financial Accounting** | Akuntansi Keuangan | Eksternal (investor, kreditur, regulator) | Ya — GAAP/IFRS |
| **Managerial Accounting** | Akuntansi Manajemen | Internal (manajemen, tim ops) | Tidak |
| **Tax Accounting** | Akuntansi Pajak | Otoritas pajak (IRS / DJP) | Ya — UU pajak |
| **Cost Accounting** | Akuntansi Biaya | Internal (operations, costing) | Tidak |
| **Auditing** | Audit | Eksternal (verifikasi independen) | Ya — standar audit |

**Insight engineer:** Software finance umumnya menyentuh financial accounting (karena harus comply dengan standar) **dan** managerial accounting (karena management butuh dashboard internal yang fleksibel). Tax features biasanya add-on. Cost accounting muncul di software manufaktur/F&B.

### Software Engineer's Mental Model

> Financial accounting itu seperti **public API** dengan **strict spec & schema validation**. Apa pun yang ditampilkan ke "external consumer" (investor, regulator) harus mengikuti format dan rule yang well-defined. Internal dashboards untuk management = private/internal endpoint, lebih bebas.

---

## 1.2 Siapa Pengguna Laporan Keuangan?

Memahami *siapa* yang baca laporan keuangan = memahami *requirement* dari software finance Anda.

### Pengguna Eksternal

1. **Investors / Shareholders** — pemegang saham. Mereka mau tahu: "Apakah uang saya tumbuh? Apakah saya dapat dividen?" Mereka melihat **profitability** dan **growth**.

2. **Creditors / Lenders** — bank dan pemberi pinjaman. Mereka mau tahu: "Apakah perusahaan ini bisa bayar utang? Bagaimana cash flow-nya?" Mereka melihat **liquidity** dan **solvency**.

3. **Regulators** — di AS: SEC, IRS. Di Indonesia: OJK, Bursa Efek Indonesia, Direktorat Jenderal Pajak. Mereka mau memastikan perusahaan **comply** dan tidak menipu publik.

4. **Suppliers** — vendor yang memberi *credit terms*. Mereka cek: "Aman gak kasih barang dulu, dibayar belakangan?"

5. **Customers** — terutama untuk B2B kontrak jangka panjang. Mereka cek: "Apakah supplier ini akan tetap exist 5 tahun lagi?"

6. **Employees / Job seekers** — terutama untuk perusahaan publik. Cek kesehatan finansial sebelum apply atau menerima offer.

### Pengguna Internal

7. **Management** — eksekutif untuk pengambilan keputusan strategis.
8. **Operations team** — untuk monitoring kinerja per divisi/produk.

### Software Engineer's Mental Model

> Setiap user persona di atas = different "view" / different "report endpoint" dengan kebutuhan data yang berbeda. Investor butuh quarterly summary, regulator butuh detailed compliance reports, management butuh real-time dashboards. Same source data, different lenses.

---

## 1.3 Tiga Laporan Keuangan Utama (The Big Three)

Ini adalah jantung financial accounting. Semua software finance pasti akhirnya menghasilkan ketiga laporan ini (atau variant-nya).

### A. Balance Sheet *(Neraca)*

**English:** Balance Sheet, atau secara formal **Statement of Financial Position**.

**Apa yang ditampilkan:** Snapshot posisi keuangan perusahaan **pada satu titik waktu spesifik** (misalnya per 31 Desember 2024).

**Persamaan dasar yang harus selalu balance:**

```
Assets = Liabilities + Equity
```

(Aset = Utang + Modal Pemilik)

Inilah kenapa namanya "balance sheet" — sisi kiri (assets) harus selalu sama dengan sisi kanan (liabilities + equity).

**Mental model engineer:** Balance sheet = `SELECT * FROM accounts WHERE type IN ('asset', 'liability', 'equity') AS OF '2024-12-31'`. Ini adalah **snapshot / state** pada satu titik waktu.

### B. Income Statement *(Laporan Laba Rugi)*

**English:** Income Statement, juga sering disebut **Profit & Loss Statement (P&L)** atau **Statement of Operations**.

**Apa yang ditampilkan:** Kinerja perusahaan **selama satu periode** (misalnya selama Q1 2024, atau selama tahun 2024).

**Persamaan dasar:**

```
Revenue − Expenses = Net Income (Loss)
```

(Pendapatan − Biaya = Laba Bersih atau Rugi)

Kalau positif: laba (profit). Kalau negatif: rugi (loss).

**Mental model engineer:** Income statement = aggregate sum of all revenue/expense events selama periode tertentu. Ini adalah **flow / time-series aggregation**, bukan snapshot.

### C. Cash Flow Statement *(Laporan Arus Kas)*

**English:** Cash Flow Statement atau **Statement of Cash Flows**.

**Apa yang ditampilkan:** Pergerakan kas (uang tunai) masuk dan keluar **selama satu periode**.

Dipecah jadi 3 kategori:

1. **Operating Activities** — kas dari aktivitas bisnis utama (jualan produk, bayar gaji, dll)
2. **Investing Activities** — kas untuk beli/jual aset jangka panjang (beli mesin, beli saham perusahaan lain)
3. **Financing Activities** — kas dari/ke pemilik & kreditur (terbitkan saham, bayar dividen, ambil/lunasi pinjaman)

**Kenapa ada laporan terpisah untuk cash flow?** Karena laba ≠ kas. Perusahaan bisa laba di kertas tapi bangkrut karena kehabisan kas (banyak A/R yang belum tertagih, misalnya). Ini insight kritis di Fase 2 (accrual basis).

**Mental model engineer:** Cash flow statement = filter semua transaksi yang melibatkan akun "Cash," lalu kategorikan berdasarkan jenis aktivitas.

### Hubungan Antara Tiga Laporan

Ketiganya saling terkait, bukan independen:

- **Net Income** dari Income Statement masuk ke **Retained Earnings** di Balance Sheet (menambah equity).
- **Cash** di Balance Sheet adalah hasil akhir dari pergerakan di Cash Flow Statement.
- Perubahan akun-akun di Balance Sheet (A/R, A/P, inventory, dll) mempengaruhi reconciliation di Cash Flow Statement (indirect method).

Kalau Anda memodelkan ini di software, ketiganya **bukan tabel terpisah** — mereka adalah **3 view berbeda dari 1 underlying ledger.**

---

## 1.4 Standar & Regulator: Siapa yang Bikin Aturan?

Ini krusial untuk software finance: aturan-aturan yang Anda perlu encode jadi business logic semuanya datang dari badan-badan ini.

### US GAAP (Amerika Serikat)

**GAAP** = Generally Accepted Accounting Principles. Standar resmi di Amerika.

Yang menerbitkan:
- **FASB** (Financial Accounting Standards Board) — badan utama, sektor swasta
- **SEC** (Securities and Exchange Commission) — pemerintah, mewajibkan FASB compliance untuk perusahaan publik
- **AICPA** (American Institute of CPAs) — organisasi profesi akuntan publik
- **PCAOB** (Public Company Accounting Oversight Board) — regulator auditor

**Sumber resmi:** *FASB Accounting Standards Codification* (ASC) — kompilasi semua aturan, organized by topic. Sejak 2009 ini jadi single source of truth untuk US GAAP.

### IFRS (Internasional)

**IFRS** = International Financial Reporting Standards. Dipakai di 140+ negara.

Yang menerbitkan:
- **IASB** (International Accounting Standards Board)

**Indonesia pakai apa?** Indonesia pakai **PSAK** (Pernyataan Standar Akuntansi Keuangan), yang sebagian besar **konvergen dengan IFRS** sejak ~2012. Yang menerbitkan: **DSAK-IAI** (Dewan Standar Akuntansi Keuangan - Ikatan Akuntan Indonesia).

### Beda US GAAP vs IFRS — Sekilas

| Aspek | US GAAP | IFRS |
|-------|---------|------|
| Pendekatan | Rules-based (detail, banyak aturan spesifik) | Principles-based (lebih general, judgment lebih banyak) |
| LIFO inventory | Boleh | Tidak boleh |
| Revaluasi aset tetap | Tidak boleh | Boleh |
| Pengakuan biaya R&D | Umumnya di-expense | Bisa di-capitalize jika syarat tertentu dipenuhi |

**Untuk engineer Indonesia:** Fokus utama nanti pakai **PSAK/IFRS**, tapi pemahaman US GAAP berguna karena banyak software, dokumentasi, dan training internasional pakai itu.

### Software Engineer's Mental Model

> Bayangkan GAAP/IFRS sebagai **specification document** yang panjang sekali (ribuan halaman). FASB/IASB = **spec maintainers**. SEC/OJK = **enforcer / compliance auditor**. Auditor independen = **third-party validator** yang verifikasi laporan perusahaan match dengan spec.
>
> Software finance Anda = implementasi yang harus comply dengan spec. Setiap update spec (misalnya ASC 606 soal revenue recognition di 2018) = breaking change yang memaksa software industry-wide untuk update.

### Acronym Soup — Tabel Cepat

| Singkatan | Kepanjangan | Apa | Negara |
|-----------|-------------|-----|--------|
| GAAP | Generally Accepted Accounting Principles | Standar akuntansi | US |
| FASB | Financial Accounting Standards Board | Penerbit GAAP | US |
| SEC | Securities and Exchange Commission | Regulator pasar modal | US |
| AICPA | American Institute of CPAs | Organisasi profesi | US |
| PCAOB | Public Company Accounting Oversight Board | Regulator auditor | US |
| IFRS | International Financial Reporting Standards | Standar akuntansi | Internasional |
| IASB | International Accounting Standards Board | Penerbit IFRS | Internasional |
| PSAK | Pernyataan Standar Akuntansi Keuangan | Standar akuntansi | Indonesia |
| IAI | Ikatan Akuntan Indonesia | Organisasi profesi | Indonesia |
| DSAK | Dewan Standar Akuntansi Keuangan | Penerbit PSAK | Indonesia |
| OJK | Otoritas Jasa Keuangan | Regulator jasa keuangan | Indonesia |
| BEI | Bursa Efek Indonesia | Bursa saham | Indonesia |
| DJP | Direktorat Jenderal Pajak | Otoritas pajak | Indonesia |

---

## 1.5 Konsep Pendukung: Periode Akuntansi & Fiscal Year

### Accounting Period

Laporan keuangan selalu untuk **periode tertentu**. Periode standar:

- **Annual** — tahunan (yang paling sering dirilis ke publik)
- **Quarterly** — kuartalan (Q1, Q2, Q3, Q4)
- **Monthly** — bulanan (biasanya internal)

Perusahaan publik di AS wajib filing:
- **10-K** — laporan tahunan ke SEC
- **10-Q** — laporan kuartalan ke SEC
- **8-K** — laporan event material yang harus disclose segera

Di Indonesia, perusahaan publik filing ke OJK dan BEI dengan format yang ditentukan POJK.

### Fiscal Year (FY)

**Fiscal year** = tahun fiskal perusahaan. **Tidak harus** sama dengan tahun kalender (1 Jan – 31 Des).

Contoh:
- Apple: FY berakhir akhir September
- Microsoft: FY berakhir 30 Juni
- Sebagian besar perusahaan Indonesia: FY = tahun kalender

**Mental model engineer:** Fiscal year = ranged time partition. Software finance harus **configurable** untuk fiscal year start date — jangan pernah hardcode "January 1."

---

## Studi Kasus

**Skenario:** Anda baru join sebagai engineer di startup fintech Indonesia yang membangun platform investasi reksa dana. Hari pertama, PM kasih Anda task: "Tolong design ulang halaman 'Portfolio Performance' untuk user."

**Pertanyaan:**

1. Tipe akuntansi apa yang paling relevan dengan task ini? (Hint: pengguna laporan = retail investor, bukan regulator atau internal management.)

2. Dari ketiga laporan keuangan utama, mana yang paling mirip secara konsep dengan "portfolio performance"? Kenapa?

3. Apakah Anda perlu mempertimbangkan compliance regulator dalam desain ini? Regulator mana?

**Jawaban contoh:**

1. *Financial accounting* (untuk presentasi data ke external user / investor), tapi data sumber-nya datang dari valuasi internal yang lebih managerial.

2. Mirip dengan **Income Statement** (kinerja selama periode) — gain/loss selama periode tertentu — bukan Balance Sheet (snapshot). Tapi ada elemen Balance Sheet juga: nilai aset (NAV) per tanggal tertentu.

3. Ya — **OJK** (regulator pasar modal Indonesia). Banyak aturan ketat soal bagaimana performance investasi boleh ditampilkan ke investor (misalnya: harus disclose disclaimer, tidak boleh proyeksi return spesifik, harus tampilkan periode benchmark, dll).

---

## Latihan Refleksi *(Tulis Jawaban Anda)*

1. **Mapping pengguna ke kebutuhan data.** Pikirkan satu produk software finance yang Anda kenal (misal: Mekari/Jurnal, Xero, QuickBooks, Mint, Stripe Dashboard). List minimal 3 user persona yang berbeda dan kebutuhan data utama tiap persona.

2. **Eksplorasi laporan tahunan.** Buka annual report perusahaan publik favorit Anda (BCA, Telkom, Apple, atau yang lain). Cari ketiga laporan utama. Catat nama formal yang dipakai perusahaan tersebut (mungkin "Statement of Financial Position" atau "Neraca Konsolidasian" — bisa beda-beda).

3. **Compliance sebagai constraint.** Kalau Anda bangun software accounting untuk pasar Indonesia, regulator utama mana yang harus Anda pertimbangkan? List minimal 3 dan jelaskan singkat domain mereka.

4. **Personal mental model.** Tulis dengan kata-kata Anda sendiri: "Apa beda Balance Sheet, Income Statement, dan Cash Flow Statement?" Coba pakai analogi non-finance (misalnya: bank account, monthly transaction list, dll).

---

## Self-Check Quiz

Jawab dulu, baru cek kunci di bawah. Target: minimal 7/10 benar.

1. Apa beda utama financial accounting dan managerial accounting?

2. Sebutkan 3 pengguna eksternal laporan keuangan dan apa yang mereka cari.

3. Persamaan dasar Balance Sheet adalah... (lengkapi)

4. Apakah Income Statement menampilkan data per satu titik waktu atau selama satu periode?

5. Cash Flow Statement dipecah jadi 3 kategori. Sebutkan.

6. Singkatan FASB dan IASB masing-masing kepanjangannya apa?

7. Mengapa Indonesia adopsi IFRS (via PSAK), bukan US GAAP?

8. "Net income tinggi tapi perusahaan bangkrut karena kehabisan kas" — fenomena ini dijelaskan oleh laporan yang mana? Kenapa bisa terjadi?

9. Apa itu fiscal year, dan kenapa engineer harus hati-hati dengan ini?

10. Apa peran auditor independen dalam ekosistem laporan keuangan?

### Kunci Jawaban

1. Financial accounting untuk eksternal (investor, kreditur, regulator) dengan format terstandar (GAAP/IFRS); managerial accounting untuk internal (manajemen) dengan format bebas sesuai kebutuhan.

2. Contoh: investors (cek profitability), creditors (cek kemampuan bayar utang), regulators (cek compliance), suppliers (cek credit-worthiness), customers (cek going concern).

3. `Assets = Liabilities + Equity` (Aset = Utang + Modal Pemilik).

4. Selama satu periode (misalnya 1 kuartal atau 1 tahun). Snapshot per titik waktu adalah Balance Sheet.

5. Operating Activities, Investing Activities, Financing Activities.

6. FASB = Financial Accounting Standards Board. IASB = International Accounting Standards Board.

7. Karena IFRS adalah standar internasional yang dipakai mayoritas dunia. Konvergensi memudahkan perusahaan Indonesia compete & raise capital di pasar internasional, dan investor asing membaca laporan Indonesia.

8. Cash Flow Statement (atau ketidakcocokan antara Income Statement dan Cash Flow Statement). Bisa terjadi karena revenue accrual: perusahaan mencatat sale & profit, tapi customer belum bayar (A/R menumpuk), sementara perusahaan harus tetap bayar gaji, sewa, supplier (kas keluar). Ini akan dibahas tuntas di Fase 2 (accrual basis).

9. Fiscal year = tahun fiskal perusahaan, tidak harus = tahun kalender. Engineer harus hati-hati: jangan hardcode "Jan 1" sebagai start of year. Software harus configurable per perusahaan.

10. Verifikasi independen bahwa laporan keuangan yang dipublish perusahaan sudah comply dengan standar (GAAP/IFRS) dan menggambarkan kondisi sebenarnya. Auditor menerbitkan opini (unqualified, qualified, adverse, disclaimer).

---

## Bridge ke Fase 2

Anda sekarang punya gambaran besar:
- Apa itu financial accounting & siapa pengguna-nya
- Tiga laporan utama dan apa yang masing-masing tunjukkan
- Siapa yang bikin aturan-nya

Yang **belum** Anda tahu: **bagaimana** angka-angka di laporan itu dihasilkan. Itulah Fase 2 — engine akuntansi: journal entries, double-entry bookkeeping, ledger, dan accrual.

Ini adalah fase paling padat tapi paling penting. **Jangan loncat.** Fondasi Fase 2 adalah segalanya untuk software finance.

➡️ Lanjut ke `02_Fase_2_Engine_Akuntansi.md`
