# Fair Value Calculator

Platform internal berbasis Django untuk mengelola data keuangan emiten, memproses laporan XBRL, dan menjalankan berbagai metode valuasi saham (PER, PBV, DCF, DDM, dan lainnya).

## Fitur Utama
- **Manajemen pengguna**: registrasi/login, profil, serta peran admin untuk mengontrol akses unggah data XBRL.
- **Data emiten & fundamental**: pencarian emiten, detail profil, dan histori `FundamentalSnapshot` yang otomatis menyimpan metrik turunan (EPS, BVPS, ROE, dsb.).
- **Ingest XBRL**: admin dapat mengunggah file XBRL, aplikasi mengekstrak metadata dan metrik lalu memperbarui snapshot fundamental.
- **Workbench valuasi**: form generik untuk memilih metode dan parameter, menyimpan asumsi, serta menampilkan hasil dengan perhitungan upside/downside.
- **Metode valuasi khusus**: halaman tersendiri untuk PER/PBV historis/industri/market, DCF, DDM, dan daftar hasil valuasi terdahulu.
- **Dashboard & log aktivitas**: ringkasan jumlah data, hasil terbaru, dan jejak tindakan kunci pengguna.

## Persyaratan
- Python 3.11+
- Django 4.x (lihat `requirements.txt`)
- SQLite bawaan untuk pengembangan (file `db.sqlite3`)

## Cara Menjalankan
1. Buat dan aktifkan virtual environment:
   ```bash
   python -m venv env
   env\Scripts\activate  # Windows
   ```
2. Instal dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Jalankan migrasi dan server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
4. Akses aplikasi melalui `http://localhost:8000/`.

## Struktur Proyek Singkat
- `fairvalue/` – paket Django utama berisi apps `accounts`, `emitter`, `fundamental`, `valuation`, `xbrl`, dan `reporting`.
- `fairvalue/templates/` – kumpulan template Bootstrap untuk halaman UI.
- `fairvalue/static/` – aset CSS/JS kustom (jika ada).
- `db.sqlite3` – basis data lokal.

## Catatan Pengembangan
- Pastikan file XBRL yang diunggah memiliki tag metadata yang diharuskan (EntityCode, EntityName, tanggal periode).
- Gunakan akun admin untuk mengakses modul XBRL dan editing data sensitif.
- Tambahkan metode valuasi baru dengan memperluas `valuation.services.calculate_fair_value` dan form/URL terkait.
"# idx-fair-value-calculator" 
