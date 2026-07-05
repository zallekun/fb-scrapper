# Product Requirement Document (PRD)
## Project Name: FB Marketplace Personal Scraper & Comparator (FBM-PSC)

| Versi | Penulis | Tanggal | Status | Target Pengguna |
| :--- | :--- | :--- | :--- | :--- |
| v1.1 | Developer | 5 Juli 2026 | Approved | Personal (Internal) |

---

## 1. Latar Belakang & Tujuan (Overview)
Mencari barang bekas berkualitas di Facebook Marketplace secara manual sangat melelahkan karena inkonsistensi data, sulitnya membandingkan deskripsi, serta absennya filter jarak yang akurat dari lokasi rumah pengguna. 

**Tujuan Aplikasi:** Membangun web aplikasi personal berbasis **Laravel** yang terintegrasi dengan skrip **Scraper (Python/Node.js)** untuk mengotomatisasi pencarian barang di FB Marketplace, mengekstrak data, menghitung jarak real ke lokasi pengguna, menyajikannya dalam bentuk data table interaktif, serta menyediakan fitur ekspor ke spreadsheet untuk analisis data yang lebih mendalam.

---

## 2. Fitur Utama & Cakupan (Scope of Features)

### 2.1. Dashboard Utama & Pencarian (Web UI)
* **Form Pencarian:** Input kata kunci barang (keyword), batas harga (min/max), dan radius jarak maksimal (dalam km).
* **Tombol Trigger Scraping:** Tombol fisik untuk memicu jalannya skrip pencari data secara *real-time/on-demand*.
* **Ekspor Data (New):** Tombol "Export to Excel/CSV" untuk mengunduh data tabel aktif agar bisa diolah kembali di Google Sheets atau Microsoft Excel.

### 2.2. Engine Scraper (Core Engine)
* **Automated Browsing:** Membuka FB Marketplace via *headless browser* (Playwright/Puppeteer), menginput kata kunci, dan melakukan *scrolling* otomatis untuk memuat minimal 20-30 produk pertama.
* **Data Extraction:** Mengambil elemen data spesifik:
    * Judul Produk & Link URL Produk
    * Harga asli (di-cleansing menjadi angka/integer di database)
    * Lokasi Umum (misal: "Sukajadi, Bandung")
    * Foto Produk (Image URL)
    * Teks Deskripsi Lengkap

### 2.3. Komparator & Pengolah Data (Backend Laravel)
* **Perhitungan Jarak Otomatis:** Mengubah nama lokasi penjual menjadi koordinat menggunakan API gratis (Nominatim OpenStreetMap) lalu menghitung jarak dari koordinat rumah pengguna menggunakan **Haversine Formula**.
* **Analisis Deskripsi (Keyword Tagging):** Menyaring isi deskripsi untuk menandai kata kunci sensitif secara otomatis:
    * *Positif (Hijau):* "mulus", "fullset", "nego tipis", "nota ada", "iBox".
    * *Negatif (Merah):* "minus", "batangan", "shadow", "bypass", "retak", "hdp (hanya dapet hp)".
* **Penyaringan & Pengurutan (Sorting & Filtering):** Tabel interaktif di frontend menggunakan Tailwind CSS yang bisa diurutkan berdasarkan *Harga Termurah* atau *Jarak Terdekat*.

---

## 3. Alur Pengguna (User Flow)

1. Pengguna membuka Web Apps lokal (`localhost`).
2. Pengguna mengetik pencarian: `"iPhone 13"` -> Klik **"Cari & Bandingkan"**.
3. Laravel menjalankan skrip Scraper di *background*.
4. Scraper mengumpulkan data produk beserta deskripsinya, lalu menyimpannya ke database MySQL.
5. Laravel memproses koordinat lokasi, menghitung jarak, dan melakukan *parsing* kata kunci deskripsi.
6. Tampilan web memuat data baru ke dalam **Data Table** interaktif.
7. Pengguna mengklik tombol **"Export to Excel"** untuk mengunduh file `.xlsx` dan mengolahnya lebih lanjut di Google Sheets (membuat grafik sebar, filter tingkat lanjut, dll).

---

## 4. Persyaratan Teknis (Technical Architecture)

### 4.1. Teknologi yang Digunakan
* **Backend & Frontend:** Laravel 11 + Tailwind CSS + Livewire (opsional, untuk reaktivitas tabel).
* **Database:** MySQL (Menyimpan hasil pencarian agar bisa di-export kapan saja tanpa scraping ulang).
* **Scraper:** Python (Playwright) — *Dipilih karena persistensi session/cookies yang baik dan sulit terdeteksi sebagai bot*.
* **Geocoding API:** Nominatim (OpenStreetMap API) — Gratis tanpa token/API Key.
* **Excel Engine:** Package `maatwebsite/excel` untuk Laravel.

### 4.2. Struktur Tabel Database Utama (`market_items`)
| Field | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `id` | BigInt (PK) | Auto increment |
| `keyword` | Varchar | Kata kunci pencarian awal |
| `title` | Varchar | Judul iklan barang |
| `price` | Decimal | Harga barang (angka bersih untuk sorting) |
| `raw_location`| Varchar | Nama lokasi dari FB (contoh: "Sukajadi") |
| `distance_km` | Float | Hasil hitung rumus Haversine |
| `description` | Text | Isi deskripsi iklan |
| `product_url` | Text | Link langsung menuju FB Marketplace |
| `image_url` | Text | Link gambar produk |
| `created_at` | Timestamp | Waktu data diambil |

---

## 5. Strategi Anti-Banned & Penanganan Isu (Mitigation Plan)

* **Human Behavior Simulation:** Beri jeda acak (*sleep*) antara 2 hingga 5 detik di setiap aksi *scrolling* atau ekstraksi elemen halaman pada skrip Python.
* **Session Persistence:** Simpan berkas *cookies* browser setelah berhasil login di akun kloningan FB agar tidak memicu deteksi login mencurigakan secara berulang.
* **On-Demand Scrape:** Proses scraping hanya berjalan ketika tombol di web apps ditekan secara manual oleh pengguna.

---

## 6. Target Minimum Viable Product (MVP)
Aplikasi dianggap sukses didevelop dan siap digunakan jika:
1. Skrip Scraper sukses mengekstrak minimal 15 item dari FB secara utuh sesuai kata kunci.
2. Jarak (KM) berhasil terhitung secara otomatis dari titik rumah user.
3. Data tersaji dalam bentuk **Data Table** di browser lokal, bisa disorting, dan tombol **"Export to Excel"** menghasilkan file yang valid untuk Google Sheets.