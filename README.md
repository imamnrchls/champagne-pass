# Undangan Digital — Champagne Noir (Lembar Kabar)

Undangan pernikahan digital static HTML/CSS/Vanilla JS dengan **arsitektur 3 lapis** (Data · Skeleton · Theme), tanpa framework dan tanpa build step.

## Struktur Arsitektur 3 Lapis

```text
├── index.html                    # Shell utama (Open Graph, Google Fonts, loader)
├── kirim.html                    # Generator link ?to=Nama+Tamu & pesan WhatsApp massal
├── apps-script.gs                # Backend RSVP & ucapan via Google Sheets
├── data/
│   └── invitation.js             # Lapis 1 — DATA pasangan (tidak tahu tema apa)
├── core/
│   ├── skeleton.css              # Lapis 2 — SKELETON layout, aksesibilitas, responsif
│   └── skeleton.js               # Lapis 2 — SKELETON logika section 1–7, RSVP, kalender, audio
└── themes/
    ├── registry.js               # Kontrak pendaftaran tema (LKThemes)
    ├── champagne-noir/           # Lapis 3 — TEMA Champagne Noir
    │   ├── theme.css
    │   └── theme.js
    └── merah-delima/             # Lapis 3 — TEMA alternatif (verifikasi ganti kulit)
        ├── theme.css
        └── theme.js
```

## Cara Kustomisasi

1. **Ubah data pasangan**: buka `data/invitation.js` dan edit `window.INVITATION_DATA`.
2. **Ganti tema**: ubah `tema: "champagne-noir"` ke tema lain yang terdaftar (mis. `"merah-delima"`), atau pratinjau lewat URL `?tema=merah-delima`.
3. **Musik latar**: isi `musik.url` dan `musik.judul`. Jika dikosongkan, tombol musik tersembunyi otomatis tanpa error. Volume awal 60%.
4. **Section opsional**: kosongkan `galeri: []`, `cerita: []`, `amplop: []`, `alamat_kado: ""`, atau set `dress_code.aktif = false` untuk menyembunyikan section terkait tanpa meninggalkan ruang kosong. Set `tampilkan_foto_mempelai = false` untuk tampilan tipografi/monogram tanpa foto.
5. **RSVP Google Sheets**: pasang `apps-script.gs` di Google Sheet (instruksi ada di bagian atas file), lalu tempel URL Web App (`/exec`) ke `rsvp_endpoint` di `data/invitation.js`.

## Hosting

Siap deploy langsung ke Vercel (`vercel.json` sudah mengaktifkan `cleanUrls`) atau GitHub Pages tanpa proses build.

## Integrasi Buku Tamu Lembar Kabar

Dengan blok `guestbook`, ucapan dan RSVP tersimpan di buku tamu acara (Supabase), sehingga semua tamu melihat daftar yang sama, mempelai bisa memoderasi dan mengekspornya, dan tamu yang datang bisa check-in di kiosk dengan QR. Bila blok ini kosong, perilaku lama (penyimpanan lokal atau Google Apps Script) tidak berubah.

```js
guestbook: { url: "https://PROYEK.supabase.co", anonKey: "ANON_KEY", slug: "rizky-ayu", appUrl: "https://bukutamu.lembarkabar.web.id" }
```

Salin nilainya dari dasbor buku tamu, **Pengaturan > Integrasi undangan**. Acara perlu fitur `embed` (dan `rsvp` untuk konfirmasi kehadiran). `anonKey` adalah kunci publik Supabase yang memang boleh tampil di halaman. `slug` bawaannya `slug` di data undangan. Isi `appUrl` agar QR memuat tautan `/<slug>/u/<kode>`.

- **Tautan personal**: bila `?to=` berbentuk kode tamu (6 atau 8 karakter; tab *QR undangan* di dasbor), sampul menyapa tamu dengan namanya, nama terisi otomatis, jumlah tamu dibatasi jatahnya, ucapan ditautkan ke kodenya, dan muncul kartu **Kode check-in** berisi QR untuk meja penerima tamu (hanya bila paket acara menyertakan QR). Kode tak dikenal dan nama biasa disapa seperti biasa.
- Di mode ini ucapan wajib diisi, pilihan "Masih Ragu" disembunyikan (buku tamu hanya mengenal hadir atau tidak hadir), dan daftar ucapan menyegarkan diri tiap 30 detik. Bila acara belum mulai, sudah selesai, diarsipkan, atau fiturnya mati, formulir diganti kalimat singkat.
- Halaman harus dibuka lewat `http(s)` (bukan `file://`). Berkas di `vendor/` (`guestbook-client.js`, `qrcode.mjs`) adalah salinan tanpa perubahan; jangan diedit.

## Layar Ucapan Bertema (`C:/Program Files/Git/layar/`)

Layar proyektor untuk hari acara, bertema Champagne Noir (hitam dan emas champagne, ornamen Art Deco, segel emas). Mesinnya dipakai bersama dari buku tamu Lembar Kabar (`vendor/guestbook-layar.js`); tampilannya ada di `layar/`.

- Alamat: `C:/Program Files/Git/layar/`. Membaca blok `guestbook` di `data/invitation.js` yang sama dengan undangan. Acara perlu fitur **Layar ucapan** (`layar`) menyala.
- Dua tampilan: `spotlight` (satu ucapan besar, bawaan) dan `wall` (dinding 3x3 ucapan terbaru). Pilih lewat `?mode=wall` atau `?wall`. Papan ketik: `F` layar penuh, `M` ganti tampilan, `Spasi` ucapan berikutnya.
- Pratinjau tanpa server: `C:/Program Files/Git/layar/?demo` memutar umpan contoh. Tanpa blok `guestbook`, layar juga masuk mode demo. Alamat menerima `?poll=` dan `?dwell=` (milidetik).
- Pasang di dasbor buku tamu: **Pengaturan > Alamat layar ucapan bertema** isi `https://DOMAIN-UNDANGANC:/Program Files/Git/layar/`. Tombol "Layar ucapan" di tab Ringkasan lalu membuka layar ini.
- `vendor/guestbook-layar.js` (dan `.d.ts`) adalah salinan byte-identik dari `public/embed/` repo `lembar-digital-guestbook` (commit `f42b24a`); jangan diedit, timpa bila mesin diperbarui.
