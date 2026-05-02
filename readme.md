# Modul Pembelajaran: Financial Accounting untuk Software Engineer

**Sumber utama:** *Financial Accounting For Dummies* — Maire Loughran, CPA (Wiley, 2011)
**Target pembaca:** Software engineer yang ingin masuk ke dunia software finance / fintech / accounting SaaS / ERP / banking / trading systems.

---

## Tentang Modul Ini

Modul ini bukan ringkasan buku. Ini adalah **re-organisasi dan re-framing** materi buku tersebut khusus untuk engineer. Tujuannya: Anda paham *bahasa* dan *model data* finance dengan cukup dalam untuk membangun software yang benar — tanpa harus jadi akuntan profesional.

### Yang berbeda dari buku aslinya

1. **Difilter.** Materi soal karir akuntan, ujian CPA, dan teknis penulisan jurnal manual diabaikan. Yang dipertahankan: konsep yang harus ada di software.
2. **Re-framed untuk engineer.** Setiap konsep diberi *Software Engineer's Mental Model* — analogi dari dunia kita (event log, invariant, materialized view, dll).
3. **Bilingual.** Penjelasan dalam Bahasa Indonesia. Terminologi teknis tetap dalam English karena: (a) dokumen finance internasional pakai English, (b) library, framework, API, dan ERP yang Anda akan pakai semua pakai istilah English.
4. **Konseptual, bukan teknikal.** Tidak ada code. Fokus ke *understanding* dulu — implementasi datang nanti setelah konsep solid.

### Filosofi belajar

> "Akuntansi adalah event sourcing yang sudah ada sejak abad ke-15."

Kalimat di atas adalah inti modul ini. Akuntansi modern (sejak Luca Pacioli, 1494) sudah pakai prinsip yang baru di-*rediscover* di software era 2010-an: **append-only log, immutable transactions, double-entry sebagai invariant, dan materialized views (laporan keuangan) dari raw events.**

Kalau Anda terbiasa dengan event-driven architecture, ledger-based databases, atau distributed systems — Anda akan menemukan banyak konsep akuntansi sangat familiar. Yang berbeda hanya kosakatanya.

---

## Daftar File

| File | Fase | Estimasi Waktu | Bobot |
|------|------|----------------|-------|
| `00_README_Roadmap.md` | Index (file ini) | — | — |
| `01_Fase_1_Fondasi_Konseptual.md` | Fondasi: gambaran besar, regulator, 3 laporan utama | 1–2 minggu | Ringan |
| `02_Fase_2_Engine_Akuntansi.md` | **CORE.** Double-entry, journal, ledger, accrual | 2–3 minggu | Berat |
| `03_Fase_3_Anatomi_Laporan.md` | Detail Balance Sheet, Income Statement, Cash Flow | 2–3 minggu | Sedang |
| `04_Fase_4_Analisis_Laporan.md` | Ratio analysis, dashboards, 10-K reading | 1–2 minggu | Sedang |
| `05_Fase_5_Topik_Lanjutan.md` | M&A, taxes, leases, fraud, industri spesifik | Sesuai kebutuhan | Opsional |

**Total estimasi: 6–10 minggu** dengan investasi 1–2 jam/hari.

---

## Cara Menggunakan Modul

### Aturan Main

1. **Baca berurutan.** Konsep di Fase 2-5 bergantung pada pemahaman Fase 1. Jangan loncat.
2. **Jangan skip Fase 2** apa pun alasannya. Ini fondasi seluruh akuntansi modern. Engineer yang skip Fase 2 akan terus-terusan bingung di fase berikutnya.
3. **Setelah tiap fase, kerjakan self-check quiz.** Kalau jawaban benar < 70%, ulangi fase tersebut. Jangan lanjut.
4. **Latihan refleksi sebaiknya ditulis,** bukan dijawab di kepala. Buka note app, ketik jawaban Anda. Proses menulis memaksa Anda articulate pemahaman.
5. **Tidak ada batas waktu.** Kalau Fase 2 butuh 4 minggu untuk benar-benar "klik," ambil 4 minggu. Lebih baik lambat dan paham daripada cepat dan dangkal.

### Struktur Tiap File Fase

Setiap file fase punya struktur konsisten:

1. **Tujuan & Output Milestone** — apa yang Anda harus bisa setelah selesai fase ini
2. **Konsep Utama** — pokok bahasan, masing-masing dengan:
   - Penjelasan ID
   - English term & definition
   - *Software Engineer's Mental Model*
3. **Studi Kasus / Contoh** — skenario nyata
4. **Latihan Refleksi** — pertanyaan untuk dijawab tertulis
5. **Self-Check Quiz** — 5–10 pertanyaan dengan kunci jawaban di akhir
6. **Bridge ke Fase Berikutnya**

---

## Glossary Master (Referensi Cepat)

Daftar istilah yang paling sering muncul. Setiap istilah dijelaskan detail di fase yang relevan.

### Foundational

- **GAAP** (Generally Accepted Accounting Principles) — standar akuntansi yang berlaku di Amerika Serikat. Dianalogi: "spec wajib" yang harus dipatuhi software.
- **IFRS** (International Financial Reporting Standards) — standar internasional, dipakai di sebagian besar negara termasuk Indonesia (PSAK kita berbasis IFRS).
- **FASB** (Financial Accounting Standards Board) — badan yang menerbitkan GAAP US.
- **IASB** (International Accounting Standards Board) — badan penerbit IFRS.
- **SEC** (Securities and Exchange Commission) — regulator pasar modal AS, mewajibkan perusahaan publik filing laporan tertentu.
- **CPA** (Certified Public Accountant) — sertifikasi akuntan publik AS.
- **PSAK** (Pernyataan Standar Akuntansi Keuangan) — standar Indonesia, berbasis IFRS.

### Statements (Laporan)

- **Balance Sheet** / **Statement of Financial Position** — snapshot posisi keuangan pada satu titik waktu.
- **Income Statement** / **Profit & Loss (P&L)** / **Statement of Operations** — kinerja selama periode.
- **Cash Flow Statement** / **Statement of Cash Flows** — pergerakan kas selama periode.
- **Statement of Changes in Equity** — perubahan ekuitas pemilik selama periode.

### Mechanics (Mekanika)

- **Journal Entry** — record transaksi dengan format debit/credit.
- **General Ledger** — buku besar; agregat per akun dari semua journal entries.
- **Chart of Accounts** — daftar terstruktur semua akun yang dipakai perusahaan.
- **Trial Balance** — daftar saldo semua akun untuk verifikasi total debit = total credit.
- **Double-Entry Bookkeeping** — sistem akuntansi di mana setiap transaksi mencatat 2 sisi (debit & credit) yang harus seimbang.
- **Accounting Equation** — `Assets = Liabilities + Equity` (invariant fundamental).
- **Accrual Basis** — revenue diakui saat earned, expense diakui saat incurred (bukan saat kas berpindah).
- **Cash Basis** — revenue/expense diakui saat kas berpindah.

### Akun-Akun Utama

- **Assets** — sumber daya yang dimiliki perusahaan (kas, piutang, inventory, gedung, dll).
- **Liabilities** — utang perusahaan ke pihak lain.
- **Equity** — klaim pemilik atas perusahaan (asset - liability).
- **Revenue** / **Sales** — pendapatan dari aktivitas utama.
- **Expense** — biaya yang terjadi untuk menghasilkan revenue.
- **COGS** (Cost of Goods Sold) — biaya langsung produk yang terjual.
- **Net Income** — laba bersih (revenue - all expenses).
- **A/R** (Accounts Receivable) — piutang dagang.
- **A/P** (Accounts Payable) — utang dagang.
- **PP&E** (Property, Plant & Equipment) — aset tetap.
- **Retained Earnings** — laba ditahan (akumulasi net income yang tidak dibagikan).

### Cost Flow

- **FIFO** (First-In, First-Out) — asumsi inventory tertua keluar duluan.
- **LIFO** (Last-In, First-Out) — asumsi inventory terbaru keluar duluan (tidak diizinkan IFRS).
- **Weighted Average** — pakai biaya rata-rata.
- **Depreciation** — penyusutan aset tetap selama masa manfaatnya.
- **Amortization** — sama seperti depreciation, tapi untuk aset tidak berwujud (intangible).

---

## Catatan Penting Soal Standar (US GAAP vs IFRS vs PSAK)

Buku sumber kita pakai US GAAP. Indonesia pakai PSAK yang berbasis IFRS. Untungnya, **~80% konsep dasar identik** — accounting equation, double-entry, accrual, balance sheet structure, semua sama. Perbedaan baru relevan di topik lanjutan (Fase 5):

| Topik | US GAAP | IFRS / PSAK |
|-------|---------|-------------|
| Inventory | LIFO diperbolehkan | LIFO **dilarang** |
| Revaluation aset tetap | Tidak boleh (historical cost) | Boleh (revaluation model) |
| Lease | ASC 842 | IFRS 16 (ada perbedaan kecil) |
| Development cost | Di-expense | Bisa di-capitalize jika syarat dipenuhi |

Untuk fintech Indonesia, fokus utama Anda nanti adalah **PSAK / IFRS**. Tapi karena banyak software, training, dan dokumentasi finance internasional pakai US GAAP, pemahaman keduanya berguna.

---

## Setelah Modul Ini

Setelah selesai, langkah berikutnya:

1. **Pelajari PSAK Indonesia** secara spesifik — situs IAI (Ikatan Akuntan Indonesia) atau OJK.
2. **Pelajari teknologi spesifik bidang Anda:**
   - Banking → core banking systems (Temenos, Mambu), real-time gross settlement
   - Trading → market data feeds, order management, FIX protocol
   - Accounting SaaS → multi-currency, multi-entity consolidation, audit trails
   - Fintech / payments → ledger systems (Square's design, Stripe's architecture)
3. **Baca laporan tahunan** 2-3 perusahaan publik (BCA, Telkom, atau perusahaan teknologi global). Anda akan kaget betapa lebih *readable*-nya setelah modul ini.
4. **Build a toy ledger system** — proyek kecil untuk solidifikasi: append-only journal, account aggregation, balance report. Saat ini Anda sudah punya domain knowledge untuk desainnya.

---

## Disclaimer

Modul ini bukan pengganti sertifikasi akuntansi formal. Untuk pekerjaan yang menyangkut audit, tax filing, atau financial reporting publik, tetap konsultasi dengan akuntan/CPA bersertifikat. Modul ini melatih Anda jadi *engineer yang paham domain finance* — bukan jadi akuntan.

---

**Siap mulai? Buka `01_Fase_1_Fondasi_Konseptual.md`.**
