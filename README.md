# Satu Data Kabupaten Pasaman

Halaman statis yang menampilkan data dari portal
[data.pasamankab.go.id](https://data.pasamankab.go.id/).

Dataset yang ditampilkan: **data-testing-publik**
([resource `cd192142-…`](https://data.pasamankab.go.id/dataset/data-testing-publik/resource/cd192142-c20b-4137-8389-19d9967279e3))

## Cara kerja

```
package_show          →  daftar dokumen (resource) dalam dataset
datastore_search      →  isi tabel dokumen terpilih
```

Semua data diambil **langsung dari API**, tidak ada yang disalin manual.

### Dokumen baru otomatis muncul

Kalau admin portal menambahkan dokumen baru ke dataset
`data-testing-publik`, halaman ini otomatis menampilkannya:

- 1 dokumen → tabel langsung tampil
- \>1 dokumen → muncul dropdown **"Pilih dokumen"**
- Dokumen yang belum diindeks sebagai tabel → diberi pesan jelas

**Tidak perlu mengubah kode apa pun.**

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

## Mengganti dataset

Ubah satu baris di dalam `<script>`:

```js
const DATASET_ID = 'data-testing-publik';
```

Semua dokumen di dalam dataset itu akan otomatis terdeteksi.

## Struktur

```
index.html       — seluruh halaman (HTML + CSS + JS)
background.webp  — gambar latar hero
logo-pasaman.png — logo
```
