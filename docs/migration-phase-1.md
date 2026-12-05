# Fase 1 — Modul bisnis (detail)

Bagian dari [migration-plan.md](migration-plan.md), setelah
[Fase 0](migration-phase-0.md). Repo target: `~/Code/personal-finance-v2`
(`main`, Fase 0 selesai di `bf87314f`). Hasil akhir: semua fitur app lama ada
di app baru, dengan aturan akses di backend, siap diisi data di Fase 2.

## Sumber perilaku

App lama (repo ini, branch `hendrawanap/narwhal`, commit `24585fc`) adalah
spesifikasi. Rujukan utama:

| Area | File app lama |
| --- | --- |
| Tipe & kategori | `types/finance.ts` |
| Saldo, CRUD, split bill, settle | `store/useFinanceStore.ts` |
| Pembagian share | `components/molecules/finance/splitBillModal.tsx` (`computedBreakdown`, validasi `handleSubmit`) |
| Ringkasan utang per orang, pengingat | `lib/splitBillCalculations.ts` |
| Format uang & mata uang | `lib/currency.ts` |
| Halaman | `app/dashboard/{page,accounts,transactions,budgets,analytics,split-bills,settings}` |
| API & aturan akses | `app/api/v1/finance/**`, `supabase/rls_strict_isolation.sql` |

## Aturan bisnis (wajib jadi unit test)

### Saldo akun
- Transaksi `income` menambah saldo akun, `expense` mengurangi.
- Ubah transaksi: efek lama dibatalkan, efek baru diterapkan (termasuk pindah
  akun). Hapus transaksi: efeknya dibatalkan.
- Saldo disimpan di `accounts.balance` dan diubah **dalam transaksi DB yang
  sama** dengan perubahan transaksinya.
- Status `pending` tetap memengaruhi saldo (perilaku lama; lihat Q7).

### Split bill: pembagian share
Total efektif = `total_amount`, kecuali `itemized`: Σ item + pajak + tip.
Minimal 2 peserta; itemized minimal 1 item, tiap item minimal 1 peserta.

| Metode | Rumus (app lama) |
| --- | --- |
| `equal` | `floor(total / n, 2 desimal)`; sisa sen ke peserta pertama. |
| `exact` | Diisi manual; Σ harus = total. |
| `percentage` | `round(total × pct / 100, 2)`; Σ pct harus 100. |
| `shares` | `round(total × shares / Σshares, 2)`; shares kosong = 1. |
| `itemized` | Per peserta Σ(`item / jumlah assignee`) + porsi pajak+tip sebanding subtotal item (rata kalau Σ item = 0); `round(…, 2)`. |

Perubahan (P1-2): `percentage`, `shares`, `itemized` membulatkan per peserta
sehingga Σ bisa selisih sen dari total. App baru memberi selisih itu ke peserta
pertama, sama seperti `equal`, sehingga Σ share = total **tepat**. `exact`
ditolak kalau Σ ≠ total (bukan toleransi ±0,01).

Semua hitungan memakai sen (bilangan bulat), bukan float.

### Split bill: pembayar, status, settle
- Pembayar selalu salah satu peserta (`paid_by_participant_id`). "Orang lain
  yang bayar" di form membuat peserta baru untuk orang itu (P1-3).
- Tepat satu peserta `is_current_user` = pemilik bill.
- Status bill dihitung dari peserta "debitur": semua peserta selain pembayar.
  Semua `paid` → `settled`; sebagian → `partial`; tidak ada → `pending`. Status
  dihitung ulang setiap peserta berubah, tidak diisi manual.
- Settle: tandai peserta `paid` (+`settled_at`) atau batal (`unpaid`, `settled_at`
  null). Opsi catat penggantian: buat transaksi `income` sebesar share ke akun
  pilihan, deskripsi `Reimbursement from <nama>: <judul>`.
- Settle semua untuk satu orang (dicocokkan seperti `matchesParticipant`):
  berlaku di semua bill terkait, dengan opsi satu transaksi penggantian total.
- Buat bill dengan opsi catat pengeluaran (kalau pemilik yang bayar): transaksi
  `expense` sebesar total ke akun pilihan, deskripsi `Split Bill: <judul>`,
  `linked_transaction_id` diisi, saldo ikut berubah.

### Ringkasan per orang
`computeParticipantSummaries`: utang ke saya / saya berutang / net, jumlah bill,
arah per bill (`they_owe_you`, `you_owe_them`, `settled_with_you`,
`other_payer`), urutan hasil, ambang 0,005. Pencocokan orang: `user_id`, lalu
email (kalau salah satu punya email, hanya email), lalu nama. Pesan pengingat
(`generateParticipantReminder`) dipertahankan, teksnya diterjemahkan lewat
messages.

### Akses (pengganti RLS)
- `accounts`, `transactions`, `budgets`, `friends`, `finance_profiles`: hanya
  pemilik. Id milik user lain → 404, bukan 403.
- Split bill: pemilik penuh. Peserta (cocok `user_id`, atau email peserta = email
  user login yang terverifikasi) bisa melihat bill + item, dan settle **dirinya
  sendiri** saja.
- Daftar split bill menampilkan bill milik sendiri dan bill yang saya ikuti
  (ditandai), seperti app lama.
- Pencarian user (untuk friends) hanya mengembalikan id, nama, email; minimal 3
  karakter; tidak mengembalikan diri sendiri.

## Keputusan fase ini

| # | Keputusan |
| --- | --- |
| P1-1 | Logika murni (share, status bill, ringkasan per orang, efek saldo, format uang) di package baru `packages/finance-core`, dipakai backend (resmi) dan frontend (live di form), pola `booking-core` template/`msb-core`. |
| P1-2 | Σ share = total tepat untuk semua metode (lihat di atas). |
| P1-3 | Pembayar selalu peserta. |
| P1-4 | Uang `numeric(15,2)` di DB; di kode sebagai sen (`bigint`/number aman) atau string desimal, jangan float. |
| P1-5 | Kategori tetap daftar tetap dari `types/finance.ts` (enum), bukan tabel. |
| P1-6 | Mata uang per profil (`currency_code`), daftar dari `SUPPORTED_CURRENCIES`; tidak ada konversi. |
| P1-7 | Mode offline/localStorage tidak dibawa (D7). Backup JSON lewat 1.8. |
| P1-8 | Halaman unscoped `/dashboard/<fitur>`, folder didaftarkan di `RESERVED_SLUGS`. Layout = layout template (sidebar responsif); bottom nav mobile app lama tidak dibawa di fase ini (Q6). |
| P1-9 | Modul di `apps/backend/src/modules/*`, permission dideklarasikan per modul dan diberikan ke role `member`. |

## Task

Definition of done setiap task: ikuti `AGENTS.md` repo target (backend: domain /
application / infrastructure / presentation, Drizzle schema di modul pemilik,
migration di-generate; frontend: data source `http` + `mock`, server action,
`DataTable`, `FormSheet`, `useConfirm`, `toast`, messages `id-ID` + `en`,
`usePermission`), unit test untuk aturan yang disentuh termasuk jalur akses
ditolak, dan `pnpm lint && pnpm check && pnpm build && pnpm test` lolos. Satu
commit per task.

| # | Task | Isi | Ukuran |
| --- | --- | --- | --- |
| 1.0 | Fondasi | `packages/finance-core` dengan semua rumus di atas + test (kasus: sisa sen equal, percentage tidak 100, shares kosong, itemized item dibagi 3, pajak+tip, Σ item 0, status bill per kombinasi, ringkasan per orang dengan pembayar lain). Transaction runner bersama kalau template belum punya. Permission dasar + pemberian ke `member`. Grup menu sidebar "Keuangan". | M |
| 1.1 | Profil keuangan | `finance_profiles` (dibuat saat sign-up, lewat hook yang sama dengan pemberian role di 0.4): mata uang, target tabungan bulanan. Halaman pengaturan keuangan. Formatter uang frontend membaca mata uang profil. | S |
| 1.2 | Akun | CRUD akun (tipe, institusi, nomor, aksen, saldo awal). Hapus akun yang masih dipakai transaksi/bill: tolak dengan pesan jelas. | S |
| 1.3 | Transaksi | CRUD + efek saldo (aturan di atas), filter tanggal/tipe/kategori/akun/status, search, sort, paging, export. | M |
| 1.4 | Anggaran | CRUD; pemakaian = Σ expense kategori itu dalam periode berjalan (Weekly/Monthly/Yearly) — samakan dengan perhitungan halaman budgets lama. | S |
| 1.5 | Teman | CRUD teman (nama, email, tautan ke user terdaftar), pencarian user. | S |
| 1.6 | Split bill | Schema (`split_bills`, `split_bill_participants`, `split_bill_items`, `split_bill_item_assignees`), CRUD dengan validasi + share dihitung ulang di server, settle satu / settle semua per orang, catat expense/penggantian (transaksi + saldo dalam satu transaksi DB), akses peserta, daftar "milik saya / saya ikuti", halaman ringkasan per orang + salin pesan pengingat. Form dengan total & share live dari `finance-core`. | L |
| 1.7 | Ringkasan & analitik | `/dashboard` (saldo total, pemasukan/pengeluaran bulan ini, progres target tabungan, anggaran, split bill tertunda) dan `/dashboard/analytics` (samakan isi halaman lama). Endpoint agregat di backend. Baca skill `dataviz` sebelum membuat chart. | M |
| 1.8 | Backup JSON | Export semua data user ke JSON (format kompatibel dengan `StoredFinanceData` lama, `version` naik) dan import (ganti semua data user, dalam satu transaksi, dengan konfirmasi). Hapus semua data user. | S |

Urutan: 1.0 → 1.1 → 1.2 → 1.3 → (1.4, 1.5) → 1.6 → 1.7 → 1.8. Dikerjakan
berurutan di `main` (semua menyentuh menu, permission, messages, lockfile).

## Pertanyaan terbuka (tidak memblokir; default di atas berlaku)

| # | Pertanyaan |
| --- | --- |
| Q6 | Bottom nav mobile ala app lama perlu dibawa ke layout template? |
| Q7 | Transaksi `pending` tetap mengubah saldo (perilaku lama) atau baru setelah `paid`? |
