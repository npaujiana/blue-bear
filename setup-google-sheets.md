# Setup Google Sheets sebagai Database

Ini panduan langkah demi langkah untuk menyimpan data nama beruang ke Google Sheets.

---

## Langkah 1: Buat Google Sheet

1. Buka [Google Sheets](https://sheets.google.com)
2. Buat spreadsheet baru
3. Di baris pertama (header), isi:
   - **A1**: `Nama`
   - **B1**: `Step`
   - **C1**: `Waktu`
4. Beri nama spreadsheet, misalnya: `Blue Bear Data`

---

## Langkah 2: Buat Google Apps Script

1. Di Google Sheet, klik menu **Extensions** → **Apps Script**
2. Hapus semua kode yang ada
3. Paste kode berikut:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);
    
    sheet.appendRow([
      data.name || '',
      data.screen || '',
      data.time || new Date().toISOString()
    ]);
    
    return ContentService
      .createTextOutput(JSON.stringify({ status: 'ok' }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: 'error', message: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = sheet.getDataRange().getValues();
  
  return ContentService
    .createTextOutput(JSON.stringify(data))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Klik **Save** (Ctrl+S), beri nama project: `Blue Bear API`

---

## Langkah 3: Deploy sebagai Web App

1. Klik **Deploy** → **New deployment**
2. Klik ikon gear ⚙️ → pilih **Web app**
3. Isi:
   - **Description**: `Blue Bear API`
   - **Execute as**: `Me`
   - **Who has access**: `Anyone`
4. Klik **Deploy**
5. Klik **Authorize access** → pilih akun Google kamu → **Allow**
6. **COPY URL** yang muncul (ini URL-nya!)

---

## Langkah 4: Paste URL ke HTML

Buka file `Ucapan Ulang Tahun.html`, cari bagian ini di atas:

```javascript
const SHEETS_URL = '';  // <-- PASTE URL GOOGLE APPS SCRIPT DI SINI
```

Ganti jadi (contoh):

```javascript
const SHEETS_URL = 'https://script.google.com/macros/s/ABCDEF.../exec';
```

---

## Selesai! 🎉

Sekarang setiap kali ada yang mengisi nama beruang, datanya otomatis masuk ke Google Sheets kamu.

### Cara lihat data:
- Buka Google Sheets → semua entry akan muncul di sana
- Kamu bisa hapus/edit row langsung dari spreadsheet

### Troubleshooting:
- Kalau data tidak masuk, pastikan URL sudah benar
- Kalau diminta authorize ulang: **Deploy** → **Manage deployments** → buat deployment baru
- Data tetap tersimpan di localStorage sebagai backup meskipun Google Sheets gagal
