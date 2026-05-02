# Fase 2 — Engine Akuntansi (CORE)

**Estimasi waktu:** 2–3 minggu
**Bobot:** **Berat — paling penting di seluruh modul**
**Bab buku terkait:** 5, 6

---

## Tujuan Fase Ini

Fase 1 menjawab "apa & siapa." Fase 2 menjawab "**bagaimana**."

Fase ini adalah **mesin** yang menghasilkan semua laporan keuangan. Setelah selesai fase ini, Anda akan paham:

1. Bagaimana setiap transaksi bisnis di-record
2. Mengapa setiap transaksi punya **dua sisi** (double-entry) dan kenapa ini desain genius
3. Bagaimana raw transactions di-aggregate jadi laporan keuangan
4. Beda fundamental antara *cash basis* dan *accrual basis* — dan kenapa accrual sangat penting

### Output Milestone

Setelah fase ini, Anda harus bisa:
- Menjelaskan kenapa "accounts" dalam akuntansi mirip dengan "tables" atau "categories" di software
- Menggambar di kepala alur transaksi dari kejadian bisnis → journal → ledger → trial balance → laporan keuangan
- Memprediksi efek transaksi terhadap accounting equation
- Menjelaskan dengan jelas kenapa "perusahaan untung tapi bangkrut" itu bisa terjadi

### ⚠️ Peringatan

Banyak engineer mau skip fase ini karena terdengar "akuntansi banget." **Jangan.** Tanpa pemahaman fase ini:
- Anda akan salah desain database schema untuk financial systems
- Anda akan tidak paham kenapa ada sistem yang pakai "double-entry" dan kenapa itu *secure*
- Anda akan kesulitan ngobrol dengan akuntan dan auditor

Ambil waktu yang dibutuhkan. Kalau perlu 4 minggu, ambil 4 minggu.

---

## 2.1 Bookkeeping vs Accounting

Sebelum mulai, klarifikasi terminologi yang sering dicampur:

- **Bookkeeping** = proses *recording* transaksi sehari-hari (data entry, jurnal, posting). Lebih clerical/operational.
- **Accounting** = ranah lebih luas: termasuk bookkeeping + analisis + interpretasi + reporting + advisory.

Buat engineer: bookkeeping = "data ingestion + storage layer." Accounting = "analytics + reporting + business intelligence layer." Modul ini cover keduanya, tapi Fase 2 fokusnya di mekanika bookkeeping.

---

## 2.2 Chart of Accounts — Taksonomi Akun

### Definisi

**Chart of Accounts (CoA)** = daftar terstruktur dari **semua akun** yang dipakai perusahaan untuk meng-classify transaksi keuangannya.

Bayangkan sebagai **taxonomy / labelling system** untuk mengkategorikan setiap dolar/rupiah yang masuk dan keluar perusahaan.

### Struktur Numerik Standar

Konvensi yang umum (boleh disesuaikan):

| Range Nomor | Tipe Akun | Contoh |
|-------------|-----------|--------|
| 1000–1999 | **Assets** (Aset) | Cash, Accounts Receivable, Inventory, Equipment |
| 2000–2999 | **Liabilities** (Utang) | Accounts Payable, Notes Payable, Accrued Wages |
| 3000–3999 | **Equity** (Modal) | Common Stock, Retained Earnings |
| 4000–4999 | **Revenue / Income** (Pendapatan) | Sales Revenue, Service Revenue |
| 5000–5999 | **Cost of Goods Sold (COGS)** | Direct Materials, Direct Labor |
| 6000–7999 | **Operating Expenses** (Biaya Operasi) | Rent, Utilities, Salaries, Marketing |
| 8000–9999 | **Non-operating** | Interest Income, Loss on Asset Sale |

Setiap akun punya nomor unik, dan dalam kategori bisa di-nest lebih detail (misal: 1010 Cash on Hand, 1020 Bank BCA, 1030 Bank Mandiri).

### Software Engineer's Mental Model

> Chart of Accounts = **enum / lookup table** untuk classification. Setiap journal entry me-reference satu atau lebih account_id. Bukan untuk store nilai — itu di ledger; CoA hanya define "kategori apa saja yang ada."

### Contoh Mini Chart of Accounts

```
1000 — Cash & Equivalents
  1010 — Petty Cash
  1020 — Bank Operasional (BCA)
  1030 — Bank Cadangan (Mandiri)
1100 — Accounts Receivable
1200 — Inventory
  1210 — Raw Materials
  1220 — Work in Process
  1230 — Finished Goods
1500 — Property, Plant & Equipment
  1510 — Land
  1520 — Buildings
  1530 — Equipment
2000 — Accounts Payable
2100 — Accrued Wages Payable
2500 — Long-term Debt
3000 — Common Stock
3100 — Retained Earnings
4000 — Sales Revenue
5000 — Cost of Goods Sold
6100 — Salaries Expense
6200 — Rent Expense
6300 — Utilities Expense
```

### Insight Praktis untuk Engineer

- **Setiap perusahaan punya CoA berbeda.** Software accounting harus configurable / customizable per tenant.
- **Pemberian nomor bukan untuk decoration** — banyak laporan auto-generate berdasarkan range nomor.
- **Tambah akun mudah, hapus akun susah** — karena sudah ada transaksi historis. Engineering pattern: soft-delete atau "is_active" flag, jangan hard-delete.

---

## 2.3 Accounting Equation — The Fundamental Invariant

### Definisi

**Accounting Equation** (juga: **Balance Sheet Equation**, **Fundamental Accounting Equation**):

```
Assets = Liabilities + Equity
```

Indonesia: Aset = Utang + Modal Pemilik.

Versi alternatif:

```
Net Assets = Equity
(Assets − Liabilities = Equity)
```

### Mengapa Ini Penting?

Persamaan ini **HARUS SELALU TRUE.** Ini bukan opsi. Ini adalah:

- **Definisi matematis** dari hubungan asset, utang, dan modal
- **Invariant** yang harus dipertahankan setiap kali ada transaksi
- **Konsistensi check** — kalau persamaan tidak balance, ada error somewhere

### Software Engineer's Mental Model

> Accounting equation = **invariant constraint** yang harus enforce di setiap state transition (= setiap transaksi). Mirip dengan:
>
> - Database constraint (`CHECK (assets_total = liabilities_total + equity_total)`)
> - Type system invariant
> - Property-based test yang harus pass setelah setiap mutation
>
> Setiap kali ada perubahan di ledger, equation harus tetap balance. Kalau gagal, *that's a bug* — atau sengaja, *that's fraud*.

### Definisi Komponen

- **Assets** — segala sesuatu yang dimiliki perusahaan dan punya nilai ekonomis. Bisa physical (kas, gedung, mesin) atau intangible (paten, software, brand).
- **Liabilities** — kewajiban perusahaan ke pihak luar (utang dagang, pinjaman bank, gaji belum dibayar, pajak terutang).
- **Equity** — sisa nilai untuk pemilik setelah semua utang dilunasi. = Assets − Liabilities. Komponennya: modal disetor pemilik (contributed capital), laba ditahan (retained earnings), minus distribusi (dividen).

### Contoh Numerik

Perusahaan punya:
- Kas: 100
- Inventory: 50
- Equipment: 200
- Total Assets = 350

- Utang ke bank: 100
- Utang dagang: 50
- Total Liabilities = 150

- Modal disetor: 100
- Laba ditahan: 100
- Total Equity = 200

Cek: Assets (350) = Liabilities (150) + Equity (200). ✓ Balance.

---

## 2.4 Double-Entry Bookkeeping — Setiap Transaksi Punya Dua Sisi

Ini adalah **konsep paling penting di seluruh modul ini.** Inti dari akuntansi modern.

### Inti Konsep

Setiap transaksi bisnis **selalu mempengaruhi minimal dua akun**, dengan total perubahan yang **sama besar** tapi **berlawanan sisi**. Inilah yang disebut **double-entry**.

Kenapa? Karena harus mempertahankan accounting equation balance. Kalau Anda nambah Assets di satu sisi, Anda harus juga:
- Nambah Liabilities atau Equity di sisi lain (sumber pendanaan), ATAU
- Kurangi Assets lain di sisi yang sama (re-allocation)

### Contoh Intuitive

**Skenario 1:** Perusahaan beli laptop tunai seharga 10jt.
- Cash (Asset) berkurang 10jt
- Equipment (Asset) bertambah 10jt
- **Total Assets tetap sama. Equation tetap balance.**

**Skenario 2:** Perusahaan beli laptop kredit (utang) seharga 10jt.
- Equipment (Asset) bertambah 10jt
- Accounts Payable (Liability) bertambah 10jt
- **Assets +10, Liabilities +10. Equation tetap balance.**

**Skenario 3:** Perusahaan jualan produk 50jt tunai (cost-nya 30jt).
- Cash (Asset) bertambah 50jt
- Sales Revenue (eventually Equity) bertambah 50jt
- Inventory (Asset) berkurang 30jt
- COGS (eventually reduce Equity) bertambah 30jt
- **Net effect: Assets +20, Equity +20. Balance.**

### Software Engineer's Mental Model

> Double-entry adalah **zero-sum constraint at transaction level.** Setiap "transaction" (kita sebut **journal entry**) terdiri dari multiple "lines" (kita sebut **debits** dan **credits**), dan jumlah debits harus = jumlah credits.
>
> Mirip dengan:
> - Sistem akuntansi blockchain (input value = output value, sisanya transaction fee)
> - Banking ledger systems (transfer dari satu account harus = deposit ke account lain)
> - Financial messaging systems (debit one, credit another)

---

## 2.5 Debits & Credits — Aturan yang Harus Dihafal

Ini bagian yang biasanya bikin orang frustrated. Tapi sebenarnya simpel kalau Anda hafal **satu tabel**.

### Aturan Fundamental

Setiap akun punya "natural side" — sisi mana yang menambah saldonya:

| Tipe Akun | Bertambah dengan | Berkurang dengan |
|-----------|------------------|------------------|
| **Assets** | Debit | Credit |
| **Expenses** | Debit | Credit |
| **Liabilities** | Credit | Debit |
| **Equity** | Credit | Debit |
| **Revenue / Income** | Credit | Debit |

**Mnemonic populer (dalam English):** "**DEAD CLER**" atau "**DEALER**"
- **D**ividends, **E**xpenses, **A**ssets — bertambah dengan **D**ebit
- **L**iabilities, **E**quity, **R**evenue — bertambah dengan **C**redit

Atau singkat: **DEA = Debit. LER = Credit.**

### Penting: Debit & Credit BUKAN sama dengan +/− atau Baik/Buruk

**Hilangkan pemahaman umum dari kartu kredit / rekening bank.** Di akuntansi:

- Debit (singkatan: "Dr") hanyalah **sisi kiri** dari journal entry
- Credit (singkatan: "Cr") hanyalah **sisi kanan**

Apakah debit "bertambah" atau "berkurang" tergantung **tipe akun**, bukan kata "debit" itu sendiri.

Contoh yang sering bikin bingung pemula:
- Bank kasih notifikasi "Akun Anda di-debit 100rb" → uang Anda berkurang
- Tapi di akuntansi perusahaan, "debit Cash account 100rb" → kas perusahaan **bertambah**

Kenapa beda? Karena **perspektif berbeda.** Di sistem bank, Anda adalah customer (Liability bagi bank). Di akuntansi perusahaan Anda sendiri, Cash adalah Asset Anda. Aturan debit/credit applied to *your* perspective.

### Kenapa Sistem Aneh Ini Masih Dipakai?

Sistem debit/credit invented oleh Luca Pacioli (1494). Sudah 500+ tahun. Kenapa tidak diganti +/− saja?

Karena **error detection.** Kalau pakai +/−, jumlah salah ketik gampang lolos. Kalau pakai debit/credit dengan rule "total debits = total credits per entry," setiap typo langsung ketahuan: trial balance tidak balance.

Ini sama spirit-nya dengan **checksum** atau **parity bit** di hardware.

### Software Engineer's Mental Model

> Debit & Credit bukan number sign — keduanya adalah **enum/label** untuk "which side of the journal entry this line is on." Yang menentukan apakah saldo bertambah atau berkurang adalah `(account_type, debit_or_credit)`-tuple.
>
> Banyak modern ledger systems internally pakai signed integer (positive/negative) untuk simplifikasi, tapi tetap expose debit/credit di UI/API untuk compliance dengan ekspektasi akuntan.

---

## 2.6 Journal Entries — Recording Setiap Transaksi

### Definisi

**Journal Entry** = record formal dari satu transaksi bisnis. Format-nya:

```
Date: <tanggal>
  Account A ............ Debit X
    Account B ............ Credit X
  Description: <penjelasan>
```

(Yang di-debit ditulis dulu, yang di-credit di bawahnya dengan sedikit indentasi — konvensi penulisan.)

### Aturan Wajib

1. **Total Debits = Total Credits** dalam satu entry. Selalu. Tanpa pengecualian.
2. **Bisa lebih dari 2 lines.** Selama total balance, OK. (Disebut **compound entry**.)
3. **Setiap entry harus punya date dan description.**
4. **Tidak boleh diubah/dihapus** setelah posted (audit trail). Koreksi dilakukan dengan **adjusting entry** atau **reversing entry**.

### Contoh-contoh Journal Entry

**1. Pemilik setor modal awal 100jt cash:**
```
Cash ........................... 100,000,000
    Common Stock ............... 100,000,000
  (Initial capital contribution from owner)
```
Effect: Asset +100jt, Equity +100jt. Balance.

**2. Beli inventory 30jt secara kredit:**
```
Inventory ...................... 30,000,000
    Accounts Payable ........... 30,000,000
  (Purchase inventory on account from supplier XYZ)
```
Effect: Asset +30jt, Liability +30jt. Balance.

**3. Jual produk seharga 50jt tunai (HPP 30jt):**

Ini sebenarnya **dua transaksi terpisah** yang harus dicatat bersamaan:

Bagian A — pengakuan sale:
```
Cash ........................... 50,000,000
    Sales Revenue .............. 50,000,000
  (Cash sale of merchandise)
```

Bagian B — pengakuan COGS:
```
Cost of Goods Sold ............. 30,000,000
    Inventory .................. 30,000,000
  (Recognize cost of merchandise sold)
```

Effect total: Cash +50jt, Inventory −30jt, Revenue +50jt, COGS +30jt (mengurangi laba). Net effect on Equity: +20jt (gross profit). Net effect on Assets: +20jt. Balance.

**4. Bayar gaji karyawan 10jt cash:**
```
Salaries Expense ............... 10,000,000
    Cash ....................... 10,000,000
  (Pay monthly salaries)
```
Effect: Asset −10jt, Expense +10jt (mengurangi Equity −10jt). Balance.

### Compound Entry: Lebih dari 2 Lines

Contoh: bayar gaji 10jt, tapi 2jt-nya dipotong untuk pajak (PPh 21) yang harus disetor ke kantor pajak nanti:

```
Salaries Expense ............... 10,000,000
    Cash ....................... 8,000,000
    Payroll Tax Payable ........ 2,000,000
  (Pay salaries, withhold PPh 21)
```

Total debits: 10jt. Total credits: 8jt + 2jt = 10jt. Balance. ✓

### Software Engineer's Mental Model

> Journal entry = **immutable transaction record** dengan multiple line items. Schema kira-kira:
> - `journal_entry`: id, date, description, posted_at, posted_by
> - `journal_line`: id, journal_entry_id, account_id, debit_amount, credit_amount
>
> Constraint: `SUM(debit_amount) = SUM(credit_amount)` per `journal_entry_id`.
>
> Once posted, **never UPDATE or DELETE.** Koreksi pakai entry baru (reversing entry). Ini adalah esensi **append-only log / event sourcing** yang sudah dipraktikkan akuntansi sejak abad ke-15.

---

## 2.7 General Ledger — The Master Database

### Definisi

**General Ledger (GL)** = kumpulan **semua akun** beserta **semua transaksi** yang mempengaruhi tiap akun, dalam satu accounting period.

Kalau journal adalah "**book of original entry**" (chronological, by date), ledger adalah "**book of accounts**" (organized by account).

### Hubungan Journal → Ledger

Proses-nya disebut **posting**:

1. Transaksi terjadi → di-record di **Journal** (sequential, by date)
2. Setiap line di journal di-**post** ke akun yang relevan di **Ledger**
3. Ledger menampilkan semua aktivitas per akun, dengan running balance

### Contoh Visualisasi

Misalkan ada 3 transaksi:

**Journal:**
| Date | Description | Debit Account | Debit Amt | Credit Account | Credit Amt |
|------|-------------|---------------|-----------|----------------|------------|
| Jan 1 | Setor modal | Cash | 100,000,000 | Common Stock | 100,000,000 |
| Jan 2 | Beli inventory cash | Inventory | 30,000,000 | Cash | 30,000,000 |
| Jan 3 | Jual produk cash | Cash | 50,000,000 | Sales Revenue | 50,000,000 |

**Ledger — Cash account (1010):**
| Date | Description | Debit | Credit | Balance |
|------|-------------|-------|--------|---------|
| Jan 1 | Setor modal | 100,000,000 | | 100,000,000 |
| Jan 2 | Beli inventory | | 30,000,000 | 70,000,000 |
| Jan 3 | Jual produk | 50,000,000 | | 120,000,000 |

**Ledger — Inventory account (1200):**
| Date | Description | Debit | Credit | Balance |
|------|-------------|-------|--------|---------|
| Jan 2 | Beli inventory | 30,000,000 | | 30,000,000 |

**Ledger — Common Stock account (3000):**
| Date | Description | Debit | Credit | Balance |
|------|-------------|-------|--------|---------|
| Jan 1 | Setor modal | | 100,000,000 | 100,000,000 |

**Ledger — Sales Revenue account (4000):**
| Date | Description | Debit | Credit | Balance |
|------|-------------|-------|--------|---------|
| Jan 3 | Jual produk | | 50,000,000 | 50,000,000 |

### Software Engineer's Mental Model

> Journal = **append-only event log**, sorted by time. (Like Kafka, like event store, like blockchain.)
>
> Ledger = **materialized view per account**, derived from the journal. Showing all events affecting that account + running balance.
>
> Di banyak modern accounting systems, ledger bukanlah tabel terpisah — ia adalah **query/view** atas journal lines, possibly cached/materialized untuk performance.

---

## 2.8 Trial Balance — Reconciliation Check

### Definisi

**Trial Balance** = list semua akun beserta saldo akhirnya pada satu titik waktu, dengan dipisah kolom Debit dan Credit.

**Tujuan:** verifikasi bahwa **total debit = total credit** secara aggregate.

### Contoh

Setelah 3 transaksi di atas, trial balance per Jan 3:

| Account | Debit Balance | Credit Balance |
|---------|---------------|----------------|
| Cash (1010) | 120,000,000 | |
| Inventory (1200) | 30,000,000 | |
| Common Stock (3000) | | 100,000,000 |
| Sales Revenue (4000) | | 50,000,000 |
| **TOTAL** | **150,000,000** | **150,000,000** |

✓ Balance.

### Apa Artinya Kalau Tidak Balance?

Ada error somewhere. Bisa karena:
- Salah ketik (typo)
- Hanya post satu sisi (lupa post lainnya)
- Salah jumlah debit vs credit

**Tapi:** trial balance balance ≠ tidak ada error. Tetap mungkin ada error yang lolos:
- Transaksi diinput dengan account yang salah (debit Cash padahal harusnya debit AR — keduanya asset, total tetap match)
- Transaksi lupa di-input sama sekali
- Angka salah di kedua sisi (debit & credit sama-sama 100jt, padahal seharusnya 10jt)

### Software Engineer's Mental Model

> Trial balance = **integrity check / consistency assertion** atas state ledger. Setara dengan running checksum di filesystem, atau invariant test setelah setiap mutation.
>
> Penting: ini necessary but not sufficient condition for correctness. Lulus trial balance ≠ tidak ada bug — tapi gagal trial balance = pasti ada bug.

---

## 2.9 The 5-Step Transaction Methodology

Setiap kali Anda menghadapi transaksi yang harus di-record, jalani 5 langkah ini:

1. **What's going on?** Kejadian bisnis apa yang memicu entry ini? (Beli inventory? Jual produk? Bayar gaji?)
2. **Which accounts are affected?** Identifikasi 2+ akun yang berubah, dan tipe-nya (Asset? Liability? dll)
3. **How are they affected — debit or credit?** Pakai aturan dari section 2.5.
4. **Do total debits = total credits?** Sanity check.
5. **Does this make sense?** Apakah entry ini reflect reality? (Misalnya, gak mungkin "credit Expense untuk record revenue.")

### Software Engineer's Mental Model

> Ini adalah **algorithm** untuk transaction recording. Di software, ini biasanya tidak dilakukan manual — ada layer **business logic** yang otomatis generate journal entries dari domain events (misalnya "OrderPlaced" event → auto-generate journal entry untuk record sale + COGS).
>
> Tapi *understanding* algoritma ini critical untuk Anda yang akan **mendesain** business logic tersebut.

---

## 2.10 Cash Basis vs Accrual Basis — Kapan Diakui?

Sekarang kita masuk konsep yang **mengubah cara Anda lihat dunia finance**.

### Pertanyaan Fundamental

Kapan revenue diakui? Kapan expense diakui?

Ada dua jawaban yang berbeda:

### Cash Basis (Basis Kas)

**Aturan:**
- Revenue diakui saat **kas diterima**.
- Expense diakui saat **kas dibayarkan**.

Sederhana. Mirip cara Anda lihat rekening bank pribadi.

**Contoh:**
- Anda kerjakan project, kirim invoice 10jt ke client. Di basis kas, Anda **belum** mencatat revenue — karena belum dapat duit.
- Client bayar 30 hari kemudian. Sekarang baru recorded sebagai revenue.

**Kelebihan:** simpel, mirroring cash flow.

**Kekurangan:** **tidak akurat menggambarkan kinerja periode.** Kalau Anda bekerja keras di Januari tapi baru dibayar Maret, bulan Januari kelihatan loss padahal aktivitas-nya tinggi.

### Accrual Basis (Basis Akrual)

**Aturan:**
- Revenue diakui saat **earned** (dihasilkan), regardless of kas.
- Expense diakui saat **incurred** (terjadi), regardless of kas.

Ini adalah basis yang **wajib** under GAAP / IFRS untuk perusahaan ukuran besar. Hampir semua software finance "real" pakai ini.

**Apa artinya "earned"?** Dua syarat (revenue recognition, di section berikutnya):
1. Vendor sudah menyelesaikan kewajibannya (deliver produk/service)
2. Ada expectation realistik untuk dibayar (collectibility)

**Contoh sebelumnya:**
- Anda kerjakan project, deliver hasilnya ke client di Januari. Anda **catat revenue 10jt di Januari**, walaupun belum dapat duit.
- Bersamaan, Anda catat **Accounts Receivable** (A/R) — piutang ke client.
- Saat client bayar di Maret, Anda kurangi A/R dan tambahin Cash. **No revenue recognition di Maret** (sudah recorded di Januari).

### Tabel Perbandingan

| Kejadian | Cash Basis | Accrual Basis |
|----------|------------|---------------|
| Deliver service Jan, dibayar Mar | Revenue di Mar | Revenue di Jan, A/R di Jan |
| Beli inventory Jan, bayar Apr | Expense di Apr (saat bayar) | Inventory (asset) di Jan, A/P di Jan |
| Konsumsi inventory Feb (jualan) | (sudah expense di Apr — salah!) | COGS di Feb |
| Bayar sewa Des untuk Jan-Feb | Expense Des (12jt) | Prepaid Asset di Des, Expense Jan & Feb (6jt each) |
| Terima cash advance dari client Des, kerjakan Jan | Revenue di Des (12jt) | Deferred Revenue (liability) di Des, Revenue di Jan |

### Konsep Kunci di Accrual: Matching Principle

**Matching Principle** = expense harus di-match dengan revenue yang di-generate-nya, dalam periode yang sama.

Contoh: kalau di Februari Anda menjual produk yang di-produce di Januari, COGS dari produk tersebut harus di-recognize di Februari (matched dengan revenue), bukan Januari (saat produksi).

Ini kenapa software accounting harus track inventory dengan COGS method (FIFO/LIFO/weighted avg) — untuk match yang benar (lihat Fase 3).

### Konsep Kunci di Accrual: Revenue Recognition

Kapan boleh recognize revenue? Berdasarkan ASC 606 (US GAAP) / IFRS 15:

1. **Identify the contract** dengan customer
2. **Identify the performance obligations** dalam kontrak
3. **Determine the transaction price**
4. **Allocate price** ke performance obligations
5. **Recognize revenue** saat (atau seiring) obligasi terpenuhi

**Untuk software / SaaS:** ini krusial. Subscription bulanan 10jt: revenue di-recognize *over time* tiap bulan (10jt/12 = 833rb per bulan), bukan langsung 10jt di bulan pertama. Inilah kenapa SaaS company punya **deferred revenue** yang besar di balance sheet.

### Software Engineer's Mental Model

> **Cash basis** = "transactions are recorded at settlement time." Mirip dengan synchronous request/response logging.
>
> **Accrual basis** = "transactions are recorded at event time, with separate tracking for settlement." Mirip dengan **event sourcing** pattern: separate "what happened" (event) dari "when money moved" (settlement). Anda butuh **two timestamps minimum** untuk setiap economic event.
>
> Ini juga kenapa software finance harus support concept **"deferred revenue,"** **"accrued expenses,"** **"prepaid expenses,"** dll — semua ini adalah cara accrual track perbedaan timing antara economic event dan cash movement.

---

## 2.11 Mengapa "Untung tapi Bangkrut"?

Sekarang fenomena yang sering dibahas: perusahaan secara accrual basis **profitable**, tapi tetap collapse karena **kehabisan kas**. Mungkin?

**Sangat mungkin. Bahkan sering.**

### Skenario

PT Maju Mundur:
- Q1 jualan 1 milyar (semua kredit, payment terms 90 hari)
- COGS 600jt, expenses lain 300jt
- Net Income = 100jt ✓ Untung!

Tapi cash flow:
- Cash IN: 0 (belum ada yang bayar — masih dalam payment terms)
- Cash OUT: bayar supplier 600jt + bayar gaji & sewa 300jt = 900jt
- Cash flow = −900jt ✗ Bangkrut!

Walaupun net income +100jt, perusahaan kehabisan kas operasional.

### Ini Kenapa Cash Flow Statement Ada

Income statement (accrual) menjawab "Apakah perusahaan profit dari aktivitasnya?"
Cash flow statement menjawab "Apakah perusahaan punya kas untuk survive dan operate?"

Keduanya penting, dan keduanya bisa cerita berbeda.

### Implikasi untuk Software

Kalau Anda bangun fintech yang melakukan credit scoring atau financial health analysis, **jangan cuma lihat profitability.** Cash flow & liquidity ratios sama pentingnya. Banyak company yang "kelihatan sehat" di P&L tapi **distressed** di cash flow.

---

## 2.12 Conceptual Framework — Prinsip Pendukung

FASB punya framework prinsip yang underlying semua aturan akuntansi. Anda gak perlu hafal semua, tapi penting tahu beberapa kunci:

### Karakteristik Kualitatif Informasi Akuntansi

1. **Relevance** — informasi mempengaruhi keputusan user.
2. **Reliability / Faithful Representation** — informasi akurat dan verifiable.
3. **Comparability** — bisa dibandingkan antar perusahaan.
4. **Consistency** — perusahaan pakai metode yang konsisten dari periode ke periode.
5. **Understandability** — bisa dipahami user yang reasonable.
6. **Materiality** — fokus ke hal yang material (significant), abaikan yang trivial.

### Asumsi Dasar

1. **Going Concern** — perusahaan dianggap akan terus exist (kecuali ada indikasi sebaliknya). Ini kenapa aset di-record at cost, bukan liquidation value.
2. **Economic Entity** — perusahaan = entitas terpisah dari pemiliknya. Transaksi pribadi pemilik tidak masuk pembukuan perusahaan.
3. **Monetary Unit** — semua di-record dalam satuan mata uang (Rupiah, USD). Asumsi nilai mata uang stabil (tidak benar dalam praktik, tapi simplification).
4. **Periodicity / Time Period** — aktivitas perusahaan dipotong jadi periode terbatas (kuartal, tahun) untuk reporting.
5. **Historical Cost** — aset di-record at acquisition cost, bukan current market value (dengan beberapa pengecualian).
6. **Conservatism** — saat ragu, pilih method yang menghindari overstating asset/income.

### Software Engineer's Mental Model

> Conceptual framework = **design principles / architectural guidelines** yang underlying spec. Kalau ada situasi yang tidak ter-cover by specific rule, fall back ke principles.
>
> Untuk engineer, principles ini juga bermanfaat saat **mendesain** software finance — mereka adalah constraint yang sebaiknya Anda enforce by default (misal: immutability untuk audit trail = consistency principle).

---

## Studi Kasus

**Skenario:** Anda jadi early engineer di startup B2B SaaS. PM kasih spec untuk "annual contract with monthly billing" — customer signs 12-month contract dengan harga total 12,000 USD, dibayar 1,000 USD per bulan.

**Pertanyaan:**

1. Saat customer sign contract di Januari (belum bayar apa-apa, belum service apa-apa), apakah ada journal entry yang perlu dibuat? Kenapa?

2. Saat customer bayar pertama kalinya di Februari (untuk bulan Februari) — **dan** Anda sudah deliver service Februari — journal entry apa yang dibuat? Berapa revenue yang di-recognize?

3. Kalau model-nya berubah jadi **annual prepaid** — customer bayar 12,000 USD di muka di Januari untuk 1 tahun service — bagaimana journal entry-nya saat receive payment, dan saat tiap bulan service di-deliver?

4. Mengapa software SaaS umumnya punya akun "deferred revenue" yang sangat besar di balance sheet?

**Jawaban contoh:**

1. **Tidak ada journal entry yang perlu dibuat saat signing.** Belum ada economic transaction (belum ada cash, belum ada service delivered, belum ada obligation matured). Contract jadi "off-balance-sheet commitment" — diungkapkan di footnote, bukan di journal. (Note: ada beberapa kasus contract yang harus di-recognize, tapi base case-nya tidak.)

2. Februari deliver service + receive payment 1,000 USD:
   ```
   Cash ........................... 1,000
       Service Revenue ............ 1,000
     (Receive monthly payment for Feb service)
   ```
   Revenue Feb = 1,000 USD. Sederhana karena cash & service match dalam periode yang sama.

3. **Annual prepaid** — terima 12,000 di Januari untuk service Jan-Des:

   Saat receive payment (Januari):
   ```
   Cash ........................... 12,000
       Deferred Revenue ........... 12,000
     (Receive annual prepayment from customer)
   ```
   Note: "Deferred Revenue" adalah **liability**, bukan revenue. Karena Anda **berutang service** ke customer untuk 12 bulan ke depan.

   Setiap akhir bulan (Jan, Feb, ..., Dec):
   ```
   Deferred Revenue ............... 1,000
       Service Revenue ............ 1,000
     (Recognize revenue earned for <month>)
   ```
   Per bulan, kurangi liability 1,000 dan recognize revenue 1,000.

4. Karena model bisnis SaaS sering involve **upfront payment for future services**. Cash sudah masuk, tapi service belum di-deliver, jadi belum boleh recognize sebagai revenue. Sisa-nya numpuk di akun Deferred Revenue. Investor SaaS sering perhatikan ini sebagai indicator of future revenue — "deferred revenue waterfall."

---

## Latihan Refleksi *(Tulis Jawaban Anda)*

1. **Map ke domain yang Anda kenal.** Pikirkan satu sistem software yang Anda pernah build/pakai (e-commerce, payment, gaming, content platform). Apa "events" di sistem itu yang setara dengan accounting transactions? Apa invariant-nya? Apakah ada konsep yang mirip dengan "double-entry"?

2. **Desain mental untuk schema.** Tanpa ngoding, bayangkan bagaimana Anda akan struktur tabel untuk minimum viable accounting system. Field apa yang harus ada di journal entries dan ledger?

3. **Cash vs Accrual untuk Anda pribadi.** Apakah Anda track keuangan pribadi pakai cash basis atau accrual basis? (Hampir semua orang pakai cash basis — wajar.) Pikirkan: kalau pakai accrual, gambaran finansial bulanan Anda akan lebih akurat? Misalnya, bonus tahunan, kontrak freelance dengan payment terms.

4. **Critique system yang Anda kenal.** Apakah ada software (bukan accounting software) yang Anda pakai dan implementasi-nya melanggar prinsip immutability/audit trail yang dipakai akuntansi? (Misalnya app yang allow edit/delete transaction history?) Apa risiko-nya?

5. **Compose journal entries.** Untuk tiap kejadian berikut, tulis journal entry-nya:
   - (a) Perusahaan terima pinjaman bank 500jt cash
   - (b) Perusahaan beli mobil operasional 200jt: 50jt cash, 150jt kredit
   - (c) Bayar utang ke supplier 30jt
   - (d) Recognize gaji bulanan 50jt yang akan dibayar bulan depan
   - (e) Bulan berikutnya, bayar gaji yang ter-accrue di poin (d)

---

## Self-Check Quiz

Target: minimal 7/10 benar. Kalau gagal, ulangi seksi yang relevan.

1. Apa beda fundamental antara journal dan ledger?

2. Sebutkan persamaan akuntansi fundamental.

3. Aturan: assets bertambah dengan ___, dan liabilities bertambah dengan ___.

4. Apakah "credit" selalu berarti "kurang"? Jelaskan.

5. Kalau perusahaan menerima cash advance 5jt dari customer untuk service yang akan dikerjakan bulan depan, apa journal entry-nya?

6. Apa fungsi trial balance? Apa keterbatasannya?

7. Sebutkan 5 langkah transaction methodology.

8. Beda revenue recognition antara cash basis dan accrual basis dengan satu contoh.

9. Apa itu matching principle, dan kenapa penting?

10. Mengapa accrual basis di-mandate oleh GAAP/IFRS untuk perusahaan publik (bukan cash basis)?

### Kunci Jawaban

1. Journal = chronological record of transactions, by date (book of original entry). Ledger = aggregated by account, showing all activity per account + running balance (book of accounts). Journal di-post ke ledger.

2. `Assets = Liabilities + Equity`.

3. Assets bertambah dengan **debit**, liabilities bertambah dengan **credit**. (Aturan lengkap: Assets & Expenses bertambah dengan debit; Liabilities, Equity, Revenue bertambah dengan credit.)

4. Tidak. Credit hanyalah "sisi kanan" dari journal entry. Apakah saldo bertambah atau berkurang tergantung tipe akun. Untuk Liability/Equity/Revenue, credit menambah. Untuk Asset/Expense, credit mengurangi.

5. ```
   Cash .......................... 5,000,000
       Deferred Revenue .......... 5,000,000
     (Receive cash advance from customer for future service)
   ```
   Bukan Revenue (belum earned), tapi liability — perusahaan "berutang service."

6. Fungsi: verifikasi total debit = total credit secara aggregate setelah semua posting. Keterbatasan: balance ≠ tidak ada error. Masih mungkin ada salah account, lupa input transaksi, atau salah amount di kedua sisi yang sama-sama balance.

7. (1) What's going on? (2) Which accounts affected? (3) Debit or credit? (4) Total debits = total credits? (5) Does it make sense?

8. Contoh: kerjakan project Januari, dibayar Maret 10jt.
   - Cash basis: Revenue 10jt di Maret (saat cash diterima).
   - Accrual basis: Revenue 10jt di Januari (saat earned), A/R 10jt di Januari. Saat Maret: Cash +10jt, A/R −10jt (settlement, no new revenue).

9. Matching principle: expense harus di-recognize di periode yang sama dengan revenue yang di-generate-nya. Penting karena ensures akurasi pengukuran profit per period — kalau gak match, periode yang sebenarnya profitable bisa kelihatan loss (atau sebaliknya).

10. Karena accrual lebih akurat menggambarkan **kinerja ekonomis** perusahaan dalam suatu periode, terlepas dari timing kas. Cash basis bisa misleading: perusahaan terlihat untung/rugi besar hanya karena timing payment, bukan karena performance sebenarnya. Untuk investor publik yang butuh comparability dan accurate performance assessment, accrual diperlukan.

---

## Bridge ke Fase 3

Anda sekarang punya engine: tahu cara record transactions (journal), tahu cara aggregate (ledger), tahu invariant (accounting equation), tahu accrual.

Yang belum: **detail anatomi** dari laporan keuangan output. Apa saja jenis Asset dan kenapa di-classify begitu? Apa sub-categories di Income Statement? Bagaimana Cash Flow Statement disusun dari ledger?

Itulah Fase 3. Ini lebih ringan secara konseptual — banyak hal hanya naming convention dan klasifikasi. Tapi penting untuk modeling data yang akurat di software finance Anda.

➡️ Lanjut ke `03_Fase_3_Anatomi_Laporan.md`
