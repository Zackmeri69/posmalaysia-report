# Deploy Netlify — Sistem Laporan Pos Malaysia

Folder ini siap untuk dihoskan. Kandungan:

```
netlify-deploy/
├── index.html      ← aplikasi (salinan fail utama, dengan config.js disambung)
├── config.js       ← isi config Firebase anda di sini
├── netlify.toml    ← tetapan deploy
└── README.md
```

## 1. Sediakan Firebase (untuk simpanan rekod Auto-Save + log masuk e-mel)

1. Buka <https://console.firebase.google.com> → **Add project** (nama bebas).
2. **Build → Authentication → Sign-in method** → aktifkan **Email/Password**
   (bukan Anonymous).
3. **Build → Firestore Database → Create database** (pilih lokasi, mod production).
4. **Project settings (⚙) → Your apps → Web app (`</>`)** → salin objek `firebaseConfig`.
5. Buka `config.js` dan tampal nilai tersebut (ganti semua `ISI_...`).
   Kedua-dua format diterima:
   - `window.POS_FIREBASE_CONFIG = { … };` (disyorkan), atau
   - tampalan mentah `const firebaseConfig = { … };` — `index.html` mempunyai
     jambatan kecil yang menyalinnya ke `window.POS_FIREBASE_CONFIG`.
6. Selepas deploy, buka laman dan klik **"Daftar akaun baharu"** untuk mencipta
   akaun pertama. Untuk menambah staf lain: sama ada mereka daftar sendiri, atau
   anda tambah di **Authentication → Users → Add user**.
7. Jika guna domain sendiri (bukan `*.netlify.app`), tambah domain itu di
   **Authentication → Settings → Authorized domains**.

### Peraturan keselamatan Firestore (wajib)

Di **Firestore → Rules**, guna peraturan ini supaya setiap pengguna hanya boleh
membaca/menulis rekod sendiri:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/users/{userId}/pos_reports/{docId} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
  }
}
```

## 2. Deploy

**Cara paling pantas (drag & drop)**

1. Buka <https://app.netlify.com/drop>.
2. Seret folder `netlify-deploy` ke halaman itu.
3. Dapat URL seperti `https://nama-rawak.netlify.app` — siap.

**Cara Git**

1. Commit folder ini ke repo GitHub.
2. Netlify → **Add new site → Import from Git**.
3. Build command: *(kosongkan)*, Publish directory: `netlify-deploy`.

## 3. Semak selepas deploy

- Halaman akan memaparkan **borang "Log Masuk"**. Daftar akaun, kemudian log masuk.
- Selepas log masuk, lencana di bahagian "Pratonton Laporan" mesti menunjukkan
  **"Auto-Save Aktif"**, dan e-mel anda muncul di kanan atas header (dengan
  butang **Log Keluar**).
- Isi data, tukar tarikh → rekod sepatutnya muncul dalam jadual "Rekod Data
  Tarikh Sebelum".
- Log masuk dengan akaun yang sama pada telefon/komputer lain → rekod yang sama
  akan muncul (disegerak secara langsung).

## 4. Panel "Senarai Nama PSM"

Panel kecil di dalam kotak OUTSCAN PPL (bawah butang Import Excel) menyimpan
senarai nama yang menentukan kiraan **OUTSOURCE/INSOURCE PSM**.

- **Klik header panel** untuk buka/tutup.
- Masukkan **kod akses `DCS2026`** untuk membuka editor (nama boleh
  **ditambah** dan **dipadam**).
- Setiap perubahan memerlukan pengesahan: menekan **Tambah** atau **×** akan
  memunculkan popup yang memaparkan **nama yang dipilih** dan meminta
  **kod akses sekali lagi**. Kod salah → perubahan dibatalkan dan mesej ralat
  dipaparkan; **Batal** / kekunci Escape menutup popup tanpa perubahan.
- **Pulihkan senarai asal** untuk kembali kepada 26 nama asal;
  **Kunci semula** untuk menutup editor.
- Senarai disimpan dalam **localStorage pelayar** (kunci `pos_psm_names_v1`),
  jadi setiap pelayar/peranti mempunyai senarai sendiri. Jika fail Excel sudah
  dimuatkan, kiraan PSM dikemas kini secara automatik selepas nama berubah.
- **Lupa kod?** Butang *"Lupa kod? Hantar permintaan reset ke
  zackmeri69@gmail.com"* akan membuka aplikasi e-mel dengan draf permintaan
  reset. Kod akses tidak boleh direset sendiri dalam aplikasi — ia perlu
  ditukar dalam kod sumber (`PSM_ACCESS_CODE`) selepas permintaan disahkan.
- Nota keselamatan: kod ialah semakan di pihak pelayar sahaja (kod kelihatan
  dalam fail HTML). Ia menghalang edit tidak sengaja, bukan pengguna berniat
  jahat.

## Nota penting

- **Log masuk e-mel = rekod dikongsi antara peranti.** Semua rekod disimpan di
  bawah UID akaun e-mel anda, jadi telefon, komputer dan tablet yang log masuk
  dengan akaun sama akan nampak rekod yang sama.
- Rekod ditulis ke Firestore di bawah laluan
  `artifacts/{POS_APP_ID}/users/{uid}/pos_reports/{tarikh}` — jadi satu rekod
  untuk setiap tarikh, per akaun.
- Butang **"Teruskan tanpa log masuk"** pada borang log masuk membolehkan
  penggunaan tanpa simpanan (mod sesi) — berguna jika Firebase belum siap.
- Aplikasi ini menyimpan data di Firestore, bukan di server Netlify. Netlify
  hanya menghoskan fail statik — tiada kos fungsi untuk simpanan.
- **AI (Gemini) belum aktif.** `apiKey` dibiarkan kosong, jadi butang
  "Jana Laporan" menggunakan templat asas. Untuk mengaktifkan AI tanpa
  mendedahkan kunci, perlu Netlify Function sebagai proksi (beritahu saya jika
  mahu saya sediakan).
- Tailwind dimuat melalui CDN (amaran "production" di konsol) — berfungsi,
  tetapi boleh dikompil untuk versi lebih ringan jika perlu.
