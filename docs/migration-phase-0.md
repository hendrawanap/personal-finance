# Fase 0 — Fondasi (detail)

Bagian dari [migration-plan.md](migration-plan.md). Hasil akhir fase ini: repo
baru dari `dashboard-template` yang hanya berisi modul core, bisa registrasi dan
login, user baru otomatis dapat role `member`, dan akun Supabase sudah terbukti
bisa diimpor dengan password lama.

## Konteks yang dipakai

- Template: `~/Code/dashboard-template`, `HEAD` = `5a6c7298` (30 Nov 2026).
  Working tree template punya perubahan belum di-commit
  (`apps/*/package.json`, `turbo.json`, `tmp-preview/`) yang **tidak** ikut.
- Preseden: `~/Code/msb-inventory` dibuat dari template yang sama. Commit
  `6902cd8` ("remove the template's optional modules") adalah resep 0.2.
- Backup Supabase: `~/backups/personal-finance-supabase/20261205-213435/full.dump`.
- Aturan repo target: `AGENTS.md`/`CLAUDE.md` di root, `apps/backend/AGENTS.md`,
  `apps/frontend/AGENTS.md`. Wajib dibaca sebelum mengubah kode.

## Keputusan fase ini

| # | Keputusan |
| --- | --- |
| P0-1 | Repo baru di `~/Code/personal-finance-v2` (menjawab Q5 dengan D1). Hanya git lokal; repo GitHub dibuat sendiri oleh pemilik. |
| P0-2 | History template dipertahankan (clone, bukan copy), remote `origin` diganti nama jadi `template`, supaya pembaruan template bisa di-merge. |
| P0-3 | Locale default `id-ID`; `en` tetap ada. |
| P0-4 | Registrasi publik tetap memakai alur template (OTP email). Dev memakai Mailpit lewat SMTP; production menunggu Q2. |
| P0-5 | Penyimpanan file tetap RustFS (dipakai avatar di modul `files` core). |

## Task

Setiap task diakhiri commit Conventional Commits (bahasa Inggris, sesuai gaya
`git log` template), dan wajib lolos `pnpm lint`, `pnpm check`, `pnpm build`,
`pnpm test` sebelum commit.

### 0.1 Repo baru · S

1. `git clone ~/Code/dashboard-template ~/Code/personal-finance-v2`, lalu
   `git remote rename origin template` dan set URL `template` ke
   `https://github.com/hendrawanap/dashboard-template.git`.
2. Branch kerja `main`.
3. Ganti nama project `dashboard-template` → `personal-finance` di
   `package.json` root, README (judul + deskripsi singkat), `compose*.yml`
   (nama project/container/volume), `.env.example`, workflow `.github/`.
   Nama package workspace (`@repo/*`, `frontend`, `backend`) tidak diubah.
4. Hapus `.mcp.json`, `.code-review-graph/`, dan bagian "code-review-graph" di
   `AGENTS.md` kalau ikut ter-clone dan tidak relevan; pertahankan sisanya.

**Selesai kalau** `pnpm install && pnpm build && pnpm test` lolos.

### 0.2 Copot modul opsional · M · setelah 0.1

Ikuti `6902cd8` di msb-inventory sebagai daftar periksa (template sudah maju
sejak itu, jadi kerjakan ulang, jangan cherry-pick buta):

- Backend: kosongkan `optionalModules` di `src/optional-modules.ts`, hapus
  `src/integrations/{access,booking,cms,discussion,forms,helpdesk,payments}`,
  dependency `@repo/*` terkait, env dan config yang hanya dipakai modul itu,
  baris Dockerfile terkait. Notification catalog tinggal tipe core.
- Frontend: hapus route publik `app/[locale]/{b,f,pay,support,embed,my-booking,[slug]}`,
  `app/dashboard/[scope]/*`, `app/api/{cms,helpdesk,payments}`, komponen,
  action, `lib`, rewrite di `next.config.ts`, item sidebar, scope switcher, dan
  key messages modul itu.
- `packages/{access,booking,cms,discussion,forms,helpdesk,payments}-*` dihapus;
  `tsconfig.packages.json` dan `turbo.json` ikut dibersihkan.
- `scripts/migrate.ts` tidak lagi menjalankan migration package yang dibuang.
- `/dashboard` jadi halaman placeholder "Ringkasan" sampai Fase 1.7.

**Selesai kalau** lint/check/build/test lolos, `grep -ri` nama ketujuh modul di
`apps/` dan `packages/` tidak menyisakan referensi kode, dan migration ke
database kosong hanya membuat tabel core.

### 0.3 Konfigurasi app · S · setelah 0.2

- `defaultLocale = 'id-ID'` di `apps/frontend/i18n/config.ts` (tambahkan
  locale `id-ID` kalau belum ada, dengan `messages/id-ID.json` lengkap untuk
  key core yang tersisa).
- Nama app default "Personal Finance" di branding/seed, timezone
  `Asia/Jakarta`.
- `compose.yml`: tambah service `mailpit` (SMTP `1025`, UI `8025`) untuk dev,
  dan `.env.example` backend memakai `MAIL_PROVIDER=smtp` ke Mailpit.

**Selesai kalau** `docker compose up --build` menjalankan Postgres, migrate,
backend, frontend, RustFS, Mailpit; halaman login tampil dalam Bahasa Indonesia.

### 0.4 Registrasi + role `member` · S · setelah 0.2

Temuan: `RegisterUserUseCase` tidak memberi role apa pun; role `isDefault`
hanya dipakai `CompleteOAuthUseCase`.

- Role `member` (`isDefault: true`) disinkronkan lewat mekanisme role sync
  template. Permission-nya kosong dulu; modul Fase 1 menambahkan
  `finance:*`/`split_bills:*` ke role ini.
- Registrasi email memberi semua role `isDefault`, sama seperti OAuth. Ambil
  logikanya ke satu tempat yang dipakai keduanya.
- Halaman registrasi frontend bisa diakses dari halaman login (cek apakah
  template sudah punya; kalau ada, cukup pastikan tautannya tampil).
- Unit test: user hasil registrasi mendapat role default; user OAuth tetap
  sama perilakunya.

**Selesai kalau** di stack lokal: daftar → OTP masuk Mailpit → verifikasi →
login → `GET /auth/me` menunjukkan role `member`.

### 0.5 Spike import akun Supabase · S · setelah 0.2

Membuktikan D4 sebelum Fase 1: hash bcrypt Supabase (`$2a$10$`) bisa dipakai
login template.

- Script `apps/backend/scripts/import-supabase/` (pola
  msb-inventory `scripts/import-legacy/`): baca dari `SUPABASE_SOURCE_URL`
  (Postgres tempat `full.dump` di-restore), tulis lewat schema Drizzle.
- Schema `legacy`, tabel `legacy.id_map(source_table, legacy_id, new_id)`.
  ObjectId baru memakai timestamp `created_at` baris lama. Run kedua dengan
  sumber sama menghasilkan id yang sama.
- Fase ini hanya mengimpor `auth.users` → `users` (email, nama dari
  `raw_user_meta_data`/`profiles`, `password_hash` apa adanya,
  `is_verified = email_confirmed_at is not null`, `created_at`), plus role
  default. User dengan email yang sudah ada di-upsert (id tetap).
- Laporan `import-report.json`: jumlah dibaca/ditulis/dilewati + alasan.
- Test: fixture user dengan hash `$2a$10$` dari password yang diketahui → setelah
  import, `LoginUseCase` menerima password itu.
- Dokumentasi menjalankan: restore `full.dump` ke Postgres sementara (perlu
  role Supabase dibuat dulu, lihat
  `~/backups/personal-finance-supabase/README.md`), lalu jalankan script.

**Selesai kalau** test lolos, dan import dari backup asli ke database lokal
menghasilkan 2 user tanpa yang dilewati. Login dengan password asli dicek
manual oleh pemilik akun.

## Urutan dan eksekusi

```text
0.1 → 0.2 → 0.3
          ↘ 0.4
          ↘ 0.5
```

0.3, 0.4, 0.5 dikerjakan berurutan di repo yang sama (semuanya menyentuh
`pnpm-lock.yaml`, `.env.example`, atau modul auth), masing-masing satu commit.

## Di luar fase ini

Modul bisnis, import data keuangan, dan cutover (Fase 1–3). Data production
tidak disentuh: script 0.5 hanya membaca dari Postgres lokal hasil restore.
