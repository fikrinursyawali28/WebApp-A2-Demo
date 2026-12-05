# WebApp A2 RPL Kimia — Versi Demo (Portofolio)

Demo statik dari portal kelas **A2 RPL Kimia UNJANI**. Dibuat untuk portofolio: jalan penuh di browser **tanpa akun, tanpa backend, tanpa koneksi ke layanan produksi**. Semua data (mahasiswa, NIM, dosen, tugas, materi) adalah **data contoh/fiktif**.

## Cara deploy ke Netlify

**Opsi A — drag & drop (paling cepat)**
1. Buka https://app.netlify.com/drop
2. Seret seluruh isi folder ini (bukan folder-nya, tapi file di dalamnya) ke area drop.
3. Selesai — Netlify kasih URL demo.

**Opsi B — dari Git / Netlify CLI**
- Publish directory: `.` (root)
- Build command: *(kosong)* — ini situs statik, tidak perlu build.
- Konfigurasi sudah ada di `netlify.toml`.

> Tidak perlu environment variable, secret, atau Netlify Function apa pun.

## Isi folder
| File | Fungsi |
|------|--------|
| `index.html` | Seluruh aplikasi (single-file, Tailwind sudah dikompilasi inline) |
| `manifest.webmanifest` | Metadata PWA (nama, ikon, warna) |
| `sw.js` | Service worker (offline + PWA installable; network-first HTML) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ikon PWA |
| `apple-touch-icon.png`, `favicon-32.png`, `favicon.ico` | Ikon iOS & tab browser |
| `netlify.toml` | Konfigurasi deploy (publish `.`, tanpa build, redirect SPA) |
| `LAPORAN-SECURITY-AUDIT.md` | Laporan audit keamanan lengkap |
| `README.md` | Dokumen ini |

## Keamanan (ringkas)
- **Tidak ada koneksi ke Firebase/Google/Apps Script/OneDrive/Discord produksi.** Firebase dipalsukan in-memory; semua endpoint produksi dikosongkan atau dibelokkan ke data contoh.
- **Tidak ada API key/secret/token asli** — config Firebase di file adalah placeholder `'demo'`.
- **Tidak ada data pribadi asli** — nama, NIM, email, nomor semuanya fiktif.
- **Tidak ada font eksternal** — memakai system font (tanpa panggilan ke Google Fonts).
- Perubahan di demo hanya tersimpan **lokal/in-memory** (localStorage/sessionStorage), hilang saat data situs dibersihkan.

Detail lengkap ada di `LAPORAN-SECURITY-AUDIT.md`.

## Cara mencoba
- Buka URL → langsung masuk sebagai **"Kamu (Demo)"**, tanpa login/password.
- Jelajah tab: Beranda, Perkuliahan (Jadwal/Materi/Tugas), Tentang Kelas, Pusat Informasi, Alat Belajar, Me.
- Tekan **✎ Edit** (kanan atas) untuk melihat sudut pandang pengurus (dashboard admin dummy).
- Coba **kumpulkan tugas** → upload disimulasikan (balas sukses, tanpa benar-benar mengirim ke mana pun).

## Catatan teknis
- Hash-routing (`/#tugas`, dll.) — `netlify.toml` sudah mengarahkan semua rute ke `index.html`.
- Suara efek (SFX) memakai suara sintetis bila file audio tidak ada — tidak memengaruhi fitur.
- Ini **demo**; bukan repositori produksi. Repositori produksi tidak disertakan dan tidak terhubung.
