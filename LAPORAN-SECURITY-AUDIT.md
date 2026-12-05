# LAPORAN FINAL SECURITY AUDIT — WebApp A2 (Versi Demo)

**Repositori yang diaudit:** `WebApp-A2-Demo` (`/home/claude/demo/index.html`, 15.732 baris)
**Tanggal:** 6 Desember 2026
**Status produksi:** Repositori produksi **WebApp-A2 TIDAK disentuh** sama sekali. Audit & perubahan hanya pada file demo.
**Metode:** Pembacaan seluruh source (bukan hanya awal) + grep menyeluruh + pengujian runtime headless (Chromium/Playwright) dengan intersepsi **semua** request keluar.

---

## RINGKASAN EKSEKUTIF

> **AMAN untuk deploy ke Netlify.**
> Pada pengujian runtime — cold load tanpa akun, klik seluruh 18 tab/menu, buka Materi, masuk mode Edit (pengurus), dan refresh — **TIDAK ADA satu pun koneksi keluar** ke Firebase, Google API, Apps Script, Microsoft Graph, OneDrive, Discord, atau endpoint produksi lain. **Page error: 0.**
> Satu-satunya data pribadi asli yang ditemukan (NIM asli kamu) sudah **dihapus & diganti data dummy**.

Verifikasi runtime (ringkas):
```
COLD LOAD           : tidak ada layar login  ✓ (recruiter langsung masuk)
REFRESH             : tetap di aplikasi, bukan login/error  ✓
KLIK 18 TAB/MENU    : tidak ada crash  ✓
EDIT MODE (pengurus): dashboard admin tampil  ✓
EXTERNAL REQUESTS   : NONE (selain CSS Google Fonts)  ✓✓✓
PAGE ERRORS         : none  ✓
```

---

## 1. ISOLASI A2_DEMO (Prioritas #1 & #2) — LULUS

Firebase produksi **tidak pernah di-load**. Script compat Firebase (app/auth/database) & modul Firebase-AI sudah dihapus dari HTML. Sebagai gantinya, blok shim di awal file:

- `window.A2_DEMO = true`
- `window.FIREBASE_CONFIG = { apiKey:'demo', authDomain:'demo.firebaseapp.com', databaseURL:'https://demo.firebaseio.com', projectId:'demo' }` → **config palsu**, bukan project asli.
- `window.firebase` dipalsukan total: `initializeApp/auth/database` mengembalikan objek in-memory. Semua `FB.db.ref(...).once()/on()/set()/update()/remove()/transaction()/push()/onDisconnect()` membaca/menulis ke objek JS di memori — **tidak ada soket/HTTP ke Realtime Database**.
- `A2_DRIVE_MOCK` menyimpan materi & folder contoh; semua operasi Drive (list, baca lampiran, upload) dibelokkan ke mock.

**Kesimpulan C (tidak ada koneksi ke project Firebase produksi):** TERVERIFIKASI — baik secara kode maupun runtime (0 request ke `*.firebaseio.com` / `*.firebaseapp.com` / `*.googleapis.com`).

---

## A. DAFTAR SELURUH ENDPOINT EKSTERNAL YANG DITEMUKAN

### A.1 Panggilan jaringan nyata di kode (`fetch`/`XHR`) — semua ter-gERBANG (gated)
| # | Endpoint | Fungsi | Status di demo |
|---|----------|--------|----------------|
| 1 | `www.googleapis.com/drive/v3/...` (baca lampiran) | info file Drive | **Mati** — di-handle `A2_DRIVE_MOCK` sebelum `fetch` |
| 2 | `www.googleapis.com/drive/v3/files?q=...` (list materi) | daftar folder/file | **Mati** — `driveList` return mock |
| 3 | `www.googleapis.com/drive/v3/.../export|alt=media` (print/unduh) | render/cetak | **Mati** — `printSource` return `{mock:true}` |
| 4 | `www.googleapis.com/.../files/{id}?fields=trashed` (cek tugas) | verifikasi file | **Mati** — guard `A2_DRIVE_MOCK` |
| 5 | `script.google.com/.../exec` (Apps Script) | submit, email, ics, kapasitas, tree, file-proxy | **Mati** — `DATA.info.submitUrl` kosong |
| 6 | Netlify Function `fnUrl` (submit resumable) | upload Service Account | **Mati** — `DATA.info.fnUrl` kosong; submit dibelokkan ke mock |
| 7 | `graph.microsoft.com/v1.0/...` (OneDrive) | baca file OneDrive | **Mati** — picker MS tak dikonfigurasi (`pkM()`=false) |
| 8 | `login.microsoftonline.com` + MSAL CDN | login Microsoft | **Mati** — `pkM()`=false |
| 9 | `accounts.google.com/gsi/client` + `apis.google.com/js/api.js` (Google Picker) | pilih file Drive | **Mati** — picker Google tak dikonfigurasi (`pkG()`=false) |
| 10 | `discord.com/api/guilds/{id}/widget.json` | widget Discord | **Mati** — id = `demo` → pakai data contoh `DC_DEMO()`, tanpa fetch |
| 11 | `www.gstatic.com/.../firebase-messaging-compat.js` (Push/FCM) | notifikasi HP | **Mati** — `fcmVapid()` kosong → berhenti sebelum load |
| 12 | `*.metered.live/api/.../turn/credentials` (TURN voice) | server panggilan | **Mati** — `turnUrl` kosong → `getIce` pakai STUN default saja |

### A.2 Resource statik / library publik (bukan endpoint produksi, tanpa kredensial/data)
| Host | Isi | Kapan | Catatan |
|------|-----|-------|---------|
| `fonts.googleapis.com` / `fonts.gstatic.com` | CSS & font | saat load | Hanya webfont; boleh dibiarkan |
| `cdnjs.cloudflare.com` | pdf.js, xlsx, mammoth | saat **cetak/ekspor** diklik | Kode library, bukan data. Standar. |
| `cdn.jsdelivr.net` | MSAL (OneDrive) | hanya jika OneDrive dipakai | Tidak terpakai di demo (picker mati) |

### A.3 Link (href) ke situs luar — dibuka hanya jika user klik, tanpa data kelas
`wa.me`, `chat.whatsapp.com`, `drive.google.com`, `docs.google.com`, `classroom.google.com`, `calendar.google.com`, `zoom.us`, `youtu.be`/`youtube-nocookie.com`, `discord.gg`, plus tautan referensi kimia/akademik (`pubchem`, `nist`, `chemspider`, `scholar.google`, `doi.org`, `sinta`, `garuda`, `doaj`, dll.). Semua ini **tautan biasa**, bukan koneksi otomatis.

---

## B. ENDPOINT: DINONAKTIFKAN vs MASIH AKTIF + ALASAN

**Dinonaktifkan / tidak pernah terpanggil (karena kredensial produksi dikosongkan atau dibelokkan ke mock):**
- Semua Apps Script (submit, email reminder, test-mail, kapasitas, kalender .ics, proxy materi) — `submitUrl` kosong.
- Netlify upload Function — `fnUrl` kosong; pengumpulan tugas disimulasikan (`A2_DRIVE_MOCK` → balas `{ok:true}` + link `drive.google.com` dummy).
- Google Drive REST & Google Picker — `A2_DRIVE_MOCK` aktif + picker tak dikonfigurasi.
- OneDrive / Microsoft Graph / MSAL — picker Microsoft tak dikonfigurasi.
- Push / FCM (gstatic) — VAPID kosong → fitur melapor "belum diaktifkan pengurus".
- TURN/voice (metered.live) — URL kosong → fallback STUN publik, tanpa kredensial.
- Discord widget — pakai data contoh in-memory (`id:"demo"`), tanpa hit `discord.com`.

**Masih aktif (sengaja, aman):**
- **Google Fonts** — tampilan tipografi. Tidak ada data, boleh dibiarkan. (Kalau mau 100% nol koneksi eksternal, font bisa di-host lokal.)
- **CDN library (pdf.js/xlsx/mammoth)** — hanya saat fitur cetak/ekspor dipakai; memuat kode library publik, bukan data kelas. Setara memuat Tailwind/React dari CDN.

Tidak ada endpoint **produksi** yang masih aktif.

---

## C. VERIFIKASI: TIDAK ADA KONEKSI KE FIREBASE PRODUKSI
Terverifikasi dua lapis:
1. **Statik:** tidak ada `apiKey` asli (`AIza…`), tidak ada project id asli, tidak ada script Firebase nyata. Config = `'demo'`.
2. **Runtime:** intersepsi semua request selama load + navigasi penuh + edit + refresh → **0 request** ke host Firebase/Google API mana pun.

---

## D. (dokumen ini)

## E. HASIL PENGUJIAN FITUR DEMO
| Uji | Hasil |
|-----|-------|
| Buka tanpa akun (recruiter) | ✓ langsung masuk, tanpa password asli |
| Refresh halaman | ✓ tetap di app (sessionStorage `a2-auth=1`), tanpa error |
| Navigasi 18 tab/menu | ✓ tanpa crash |
| Beranda: deadline, dosen (nama fiktif) | ✓ tampil |
| Perkuliahan → Tugas | ✓ tugas aktif tampil (difraktogram, SOAL UTS, studi kasus laju) |
| Logika Aktif/Selesai per-mahasiswa | ✓ 2 tugas (Kristalografi, Redoks) tersembunyi dari "Aktif" karena sudah dikumpulkan |
| Materi (data dummy) | ✓ folder & file contoh |
| Mode Edit / dashboard pengurus | ✓ kontrol admin tampil (dummy, tanpa hak produksi) |
| Pengumpulan tugas | ✓ disimulasikan → balas sukses + link dummy, tanpa jaringan |
| Notifikasi | ✓ simulasi (melapor belum diaktifkan; tak ada panggilan FCM) |
| **Koneksi keluar selama semua uji** | ✓ **NONE** |
| **Page error** | ✓ **0** |

## F. KESIAPAN DEPLOY NETLIFY (independen)
- File **tunggal, berdiri sendiri** (`index.html`) — Tailwind sudah dikompilasi inline, tidak butuh build step, env var, secret, atau backend.
- Tidak ada `netlify/functions`, tidak butuh `GOOGLE_SA_KEY` atau env produksi apa pun.
- Repo demo **tidak bergantung** pada repo/Netlify site produksi.
- Aset pelengkap opsional: `manifest.webmanifest`, `icon-192.png`, `apple-touch-icon.png`, `/sw.js`, `/sfx/*.mp3`. Tanpa aset ini pun app tetap jalan (hanya 404 lokal ringan untuk ikon/sfx — tidak memengaruhi fitur).

---

## PERUBAHAN YANG DILAKUKAN PADA AUDIT INI
1. **Hapus data pribadi asli:** `OWNER_NIM = '2650078164'` (NIM asli kamu) → `'2650078001'` (NIM dummy demo).
2. **Aktifkan preview Discord simulasi:** `info.discord = { id:'demo' }` → kartu Discord tampil dengan data contoh **tanpa** memanggil `discord.com` (menjaga fitur visual, backend disimulasikan).

## CATATAN / REKOMENDASI OPSIONAL (bukan blocker)
- `SITE_URL` / `WA_WEB` masih menunjuk `a2rplkimia202627.netlify.app` (dipakai untuk teks "bagikan"). Bukan koneksi otomatis & bukan kredensial; ganti ke domain demo bila ingin benar-benar lepas dari produksi.
- Tombol "Google Drive"/"OneDrive" di menu lampiran tetap terlihat; bila diklik hanya membuka kotak "tempel link" yang tidak memproses apa pun (tanpa koneksi produksi). Dibiarkan agar fitur visual utuh.
- Untuk nol koneksi eksternal mutlak: host Google Fonts secara lokal.

**Pernyataan akhir:** Tidak ada koneksi produksi yang belum terverifikasi. Demo dinyatakan **AMAN** untuk dipublikaslikan di portofolio & Netlify.
