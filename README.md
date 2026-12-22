# Satu Data Kabupaten Pasaman

Halaman statis yang menampilkan data dari portal
[data.pasamankab.go.id](https://data.pasamankab.go.id/).

Dataset yang ditampilkan:

| Dataset | Dokumen | Format |
|---|---|---|
| `data-testing-publik` | Data Testing.xlsx | XLSX |
| `jumlah-permohonan-informasi-publik-testing` | Jumlah Permohonan Informasi Publik.csv | CSV |

## Cara kerja

```
package_show       →  daftar dokumen (resource) dari tiap dataset
datastore_search   →  isi tabel dokumen terpilih
```

Semua data diambil **langsung dari API**, tidak ada yang disalin manual.

### Format file tidak berpengaruh

**Excel dan CSV sama-sama bisa tampil.** Yang menentukan adalah
`datastore_active` pada resource tersebut. Kalau true, isinya bisa dibaca
lewat API `datastore_search` dan ditampilkan sebagai tabel. Kalau false,
dokumen itu tidak ditampilkan.

Saat ini di seluruh portal hanya **2 resource** yang punya datastore aktif
— keduanya sudah tampil di halaman ini.

### Menambah dokumen baru

Ada dua cara, keduanya **tanpa mengubah logika kode**:

1. **Dokumen baru di dataset yang sudah terdaftar** → otomatis muncul.
2. **Dataset baru** → tambahkan satu baris di `DATASET_IDS`:

```js
const DATASET_IDS = [
  'data-testing-publik',
  'jumlah-permohonan-informasi-publik-testing',
  'nama-dataset-baru',   // tambahkan di sini
];
```

Hanya resource dengan `datastore_active: true` yang akan tampil.

### Pembersihan baris otomatis

File yang di-upload dari Excel/CSV sering membawa sisa header dan catatan
ke datastore. Baris seperti ini dibuang otomatis:

- Baris nomor kolom: `(1) (2) (3)`
- Baris kosong
- Baris catatan di bawah tabel (`Sumber:`, `Metadata`, `Konsep :`, `Satuan :`, …)

Dikenali dari cirinya: hanya kolom pertama yang terisi, kolom isi lain kosong.
Baris data sungguhan selalu mengisi lebih dari satu kolom.

### Kenapa JSONP, bukan `fetch`?

Portal CKAN ini **tidak mengirim header `Access-Control-Allow-Origin`**,
jadi `fetch()` biasa akan diblokir browser. Untungnya API-nya mendukung
**JSONP** (`&callback=...`), sehingga tetap bisa dipanggil dari halaman
statis:

| Endpoint | JSONP |
|---|---|
| `package_show` | ✅ |
| `datastore_search` | ✅ |
| file mentah (`/download/...`) | ❌ tidak dipakai |

Karena itu halaman ini **tidak butuh server, proxy, atau build step**.

## Deploy ke GitHub Pages

1. Push semua file ke repo GitHub
2. **Settings → Pages → Source: Deploy from a branch**
3. Pilih branch `main` dan folder `/ (root)`
4. Selesai — dalam ±1 menit halaman live di
   `https://<username>.github.io/<repo>/`

Tidak ada konfigurasi lain yang diperlukan: tidak ada `npm install`,
tidak ada proxy, tidak ada environment variable.

### Sudah diuji jalan di

- ✅ `http://127.0.0.1:8000` (HTTP lokal)
- ✅ `http://localhost:8000` (origin lain)
- ✅ `file://` (origin `null`)
- ✅ tanpa permintaan ke `/proxy` — murni JSONP

## Struktur

```
index.html       — seluruh halaman (HTML + CSS + JS)
background.webp  — gambar latar hero
logo-pasaman.png — logo
```
