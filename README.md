# GoPay Merchant Gateway

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-18.x-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Auth-OTP%20Based-00AED9" alt="OTP Auth" />
  <img src="https://img.shields.io/badge/QRIS-EMVCo-red" alt="QRIS" />
  <img src="https://img.shields.io/badge/Deploy-VPS%20%7C%20cPanel%20%7C%20Pterodactyl-orange" alt="Deploy Options" />
</p>

<p align="center">
  <a href="https://t.me/ahmadzakiyo">
    <img src="https://img.shields.io/badge/Telegram-Chat%20Owner-2CA5E0?logo=telegram&logoColor=white&style=for-the-badge" alt="Chat Owner" />
  </a>
  &nbsp;
  <a href="https://t.me/nuxysproject">
    <img src="https://img.shields.io/badge/Telegram-Channel%20Updates-2CA5E0?logo=telegram&logoColor=white&style=for-the-badge" alt="Channel" />
  </a>
</p>

API Gateway self-hosted berbasis Node.js untuk otomatisasi cek transaksi dan cetak QRIS dinamis dari akun **GoPay / GoFood Merchant** kamu.

---

> [!NOTE]
> 💬 **HUBUNGI OWNER & BERGABUNG CHANNEL:**
> - 👤 **Developer / Owner:** [@ahmadzakiyo](https://t.me/ahmadzakiyo)
> - 📢 **Channel Update & Project:** [@nuxysproject](https://t.me/nuxysproject)

> [!TIP]
> 📣 **PENGUMUMAN & UPDATE TERBARU: Sistem Login OTP Terminal & Auto-Refresh Token**
> Gateway ini sekarang menggunakan sistem autentikasi **OTP Terminal** (`node login.js`). Kamu tidak perlu lagi copy-paste cookie browser atau memasukkan password. Cukup masukkan nomor HP GoBiz & kode OTP 1 kali saja — token akan tersimpan dan **otomatis di-refresh oleh server di background** setiap 6 jam tanpa perlu login ulang!

> [!CAUTION]
> 🚨 **PERSYARATAN DEPLOYMENT (VPS / cPanel / Pterodactyl Panel)**
> Gateway ini **dapat di-deploy di VPS, cPanel Hosting, maupun Pterodactyl Panel (Node.js Egg v18.x/v20.x)** yang memiliki penyimpanan permanen 24/7.
> **DILARANG MENGGUNAKAN HOSTING SERVERLESS GRATISAN** (seperti Render Free, Vercel, Netlify) karena container akan *sleep* dan menghapus file sesi (`.GOPAY_SESI_JANGAN_DIHAPUS.json`), yang mengakibatkan sesi hangus dan harus login OTP ulang.

> [!WARNING]
> ⚠️ **DISCLAIMER PROYEK TIDAK RESMI:**
> Project ini **tidak berafiliasi** dengan PT GoTo Gojek Tokopedia Tbk / GoPay. Gunakan dengan bijak. Polling yang terlalu agresif bisa memicu pembatasan akun. Risiko ditanggung pengguna sepenuhnya. Seluruh data berjalan 100% aman di server Anda sendiri tanpa dikirim ke pihak ketiga.

---

## ✨ Fitur Utama

- 🔐 **Login OTP Terminal** — Login resmi via SMS/WA (`node login.js`) menggunakan nomor HP GoBiz.
- 🔄 **Auto-Refresh Token (Set-and-Forget)** — Token diperbarui otomatis di background. Login cukup **1 kali saja**.
- 🧾 **QRIS Dinamis (EMVCo)** — Generate QRIS nominal custom dari QRIS statis merchant secara lokal dengan parser EMVCo presisi tinggi (CRC16).
- 📱 **Halaman Checkout QRIS Interaktif** — UI web modern siap pakai dengan timer hitung mundur 5 menit, tombol cek manual anti-banned, & auto-polling opsional (8s).
- ✅ **Cek Pembayaran Real-Time** — Cocokkan nominal + waktu transaksi secara otomatis. Setiap payment memiliki `trx_id` unik sehingga **dua payment nominal sama tidak akan saling klaim** (anti duplikat klaim per TRX-ID).
- 📋 **Riwayat Mutasi Transaksi** — Ambil daftar mutasi QRIS/GoPay/Kartu dalam rentang waktu tertentu.
- 🌐 **Dua Cara Request (GET & POST)** — Bisa dipanggil via URL query di browser atau JSON body dari backend web store.
- 🔒 **Proteksi API Key & Public QR API** — Endpoint backend dilindungi `API_KEY` rahasia, serta mendukung endpoint check status public aman untuk frontend UI.
- 🐳 **Docker, PM2 & Pterodactyl Ready** — Siap di-deploy ke VPS Linux, cPanel, atau Pterodactyl Panel dalam hitungan menit.

---

## 📱 Tampilan Frontend

Halaman pembeli siap pakai, dioptimalkan untuk layar ponsel. Semua tampilan ada di satu URL (`/qr/<kode>`) dan berganti otomatis sesuai status pembayaran.

<p align="center">
  <img src="docs/mockups/showcase.png" alt="Mockup halaman pembayaran QRIS, pembayaran berhasil, kedaluwarsa, dan dibatalkan" width="100%" />
</p>

<table>
  <tr>
    <th align="center">💳 Pembayaran QRIS</th>
    <th align="center">✅ Pembayaran Berhasil</th>
    <th align="center">⏰ Kedaluwarsa</th>
    <th align="center">❌ Dibatalkan</th>
  </tr>
  <tr>
    <td><img src="docs/mockups/pembayaran.png" alt="Halaman pembayaran QRIS" width="200" /></td>
    <td><img src="docs/mockups/sukses.png" alt="Resi pembayaran berhasil" width="200" /></td>
    <td><img src="docs/mockups/kedaluwarsa.png" alt="Halaman waktu pembayaran habis" width="200" /></td>
    <td><img src="docs/mockups/dibatalkan.png" alt="Halaman pembayaran dibatalkan" width="200" /></td>
  </tr>
  <tr>
    <td valign="top">QR dinamis, nama merchant & NMID, nominal, hitung mundur 5 menit, tombol bagikan/unduh QR, dan cek status manual.</td>
    <td valign="top">Resi lengkap: ID transaksi & order GoPay, penerbit, waktu bayar, watermark <b>LUNAS</b>, dan tombol cetak/simpan.</td>
    <td valign="top">Nominal disembunyikan agar tidak dikira tagihan aktif. Tombol <i>"Saya sudah bayar"</i> tetap bisa memverifikasi pembayaran sebelum batas waktu.</td>
    <td valign="top">Tampilan sudah tersedia untuk status <code>CANCELLED</code>/<code>FAILED</code>. Gateway belum mengirim status ini karena API GoPay hanya membaca mutasi sukses.</td>
  </tr>
</table>

> Mockup memakai **data demo** (merchant, NMID, dan ID transaksi fiktif). QR pada gambar bukan QRIS sungguhan dan tidak bisa dipakai membayar.

---

## 💻 Persyaratan System

- **VPS / Dedicated Server** dengan Linux (Ubuntu 20.04/22.04, Debian, AlmaLinux, dll) & Node.js ≥ 18.
- Akun GoBiz / GoFood Merchant aktif yang terdaftar dengan nomor HP.
- QRIS statis dari aplikasi GoBiz (untuk fitur generate QRIS dinamis).

---

## 🛠️ Quick Start (Pengujian Lokal)

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/ahmadzakiyox/gopay-api-gateaway.git
cd gopay-api-gateaway
npm install
```

### 2. Konfigurasi `.env`
Salin template `.env.example` ke `.env`:
```bash
cp .env.example .env
```
Isi variabel di file `.env`:
```env
PORT=3000
API_KEY=YOUR_API_KEY_HERE
QRIS_STATIC=YOUR_QRIS_STATIC_HERE
GOPAY_MERCHANT_ID=YOUR_MERCHANT_ID_HERE
```

### 3. Login OTP di Terminal (1 Kali Saja)
```bash
node login.js
```
- Masukkan nomor HP GoBiz (contoh: `085119772671`).
- Masukkan kode OTP (4 digit) yang dikirimkan via SMS/WA.
- Sesi login akan disimpan secara permanen di file `.GOPAY_SESI_JANGAN_DIHAPUS.json`.

---

## 🚀 Panduan Deploy Lengkap ke VPS (Production Setup)

Untuk memastikan gateway berjalan **24/7 non-stop** di VPS dan token auto-refresh bekerja dengan baik, ikuti langkah deploy di bawah ini:

### 📍 Langkah 1: Install Node.js & Git di VPS
Jalankan perintah ini di terminal VPS kamu (contoh untuk Ubuntu/Debian):
```bash
# Update package list & install Git
sudo apt update && sudo apt install -y git curl

# Install Node.js v20 LTS via NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 📍 Langkah 2: Setup Project & Login OTP Pertama Kali
```bash
# Clone repository
git clone https://github.com/ahmadzakiyox/gopay-api-gateaway.git
cd gopay-api-gateaway

# Install dependencies
npm install

# Buat & sesuaikan .env
cp .env.example .env
nano .env   # (isi API_KEY & QRIS_STATIC kamu)

# Jalankan login OTP (masukkan no HP & OTP)
node login.js
```

---

### 📍 Langkah 3: Pilih Metode Deploy Production

Kamu bisa memilih salah satu dari 2 metode deploy production berikut:

#### 🟢 Metode A: Deploy Menggunakan PM2 (Sangat Direkomendasikan)
PM2 adalah Process Manager untuk Node.js agar server otomatis hidup kembali jika terjadi crash atau VPS di-reboot.

1. **Install PM2 secara global:**
   ```bash
   sudo npm install -g pm2
   ```

2. **Jalankan gateway dengan PM2:**
   ```bash
   pm2 start server.js --name "gopay-gateway"
   ```

3. **Simpan agar otomatis jalan saat VPS di-reboot:**
   ```bash
   pm2 save
   pm2 startup
   ```
   *(Jalankan perintah yang dimunculkan oleh `pm2 startup` jika ada).*

4. **Perintah Berguna PM2:**
   - Cek status server: `pm2 status`
   - Cek log real-time: `pm2 logs gopay-gateway`
   - Restart server: `pm2 restart gopay-gateway`

---

#### 🐳 Metode B: Deploy Menggunakan Docker & Docker Compose
Jika VPS kamu sudah terinstall Docker:

1. **Pastikan file `.env` dan `.GOPAY_SESI_JANGAN_DIHAPUS.json` sudah ada.**
2. **Jalankan container di background:**
   ```bash
   docker compose up -d
   ```
3. **Cek status & log container:**
   ```bash
   docker compose logs -f
   ```

---

### 🔒 (Opsional) Langkah 4: Setup Nginx Reverse Proxy & SSL HTTPS

Jika kamu ingin mengakses gateway via domain HTTPS (misal `https://gopay.domainkamu.com`):

```nginx
server {
    server_name gopay.domainkamu.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
Gunakan **Certbot** untuk SSL gratis:
```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d gopay.domainkamu.com
```

## 🌐 Panduan Deploy ke cPanel Hosting (Setup Node.js App)

Bagi kamu yang menggunakan **cPanel Shared Hosting / Web Hosting** (seperti Niagahoster, Hostinger cPanel, DomaiNesia, JagoanHosting, dll), ikuti panduan setup berikut:

> [!IMPORTANT]
> ⚠️ **WAJIB MENGGUNAKAN NODE.JS VERSION 18.x DI CPANEL!**
> Jangan memilih Node.js 20.x di cPanel karena fitur internal WebAssembly (`undici`) di Node 20 akan menyebabkan error `RangeError: WebAssembly.instantiate(): Out of memory` akibat pembatasan Virtual Memory CloudLinux cPanel. **Gunakan versi Node.js 18.x.**

### 📍 Langkah 1: Upload File ke cPanel
1. Masuk ke **cPanel** -> **File Manager**.
2. Buat folder baru (misal `gopay-gateway`) atau upload seluruh source code ke folder yang diinginkan.
3. Pastikan file `.env` sudah ada dan diisi (salin dari `.env.example`).
   - ⚠️ **Perhatian Port:** Jangan menyetel `PORT=443` atau `PORT=80` di `.env`. Biarkan `PORT=3000` atau hapus baris `PORT`. cPanel akan secara otomatis menangani SSL HTTPS domain kamu.

### 📍 Langkah 2: Setup Aplikasi di cPanel
1. Buka menu **Setup Node.js App** di cPanel.
2. Klik **Create Application**.
3. Isi konfigurasi sebagai berikut:
   - **Node.js version:** Pilih **`18.x`** *(Wajib 18.x)*
   - **Application mode:** `Production`
   - **Application root:** Nama folder tempat upload (contoh: `gopay-gateway`)
   - **Application URL:** Domain/subdomain kamu (contoh: `gopay.domainkamu.com`)
   - **Application startup file:** **`server.js`** *(Wajib diubah dari default app.js)*
4. Klik **Create** di pojok kanan atas.

### 📍 Langkah 3: Install Dependencies & Login OTP via Terminal cPanel
1. Masuk ke menu **Terminal** di cPanel (atau SSH ke cPanel).
2. Copy perintah pengaktifan virtualenv dari bagian atas halaman **Setup Node.js App** (contoh: `source /home/user/nodevenv/gopay-gateway/18/bin/activate && cd /home/user/gopay-gateway`).
3. Jalankan script otomatisasi `setup.sh`:
   ```bash
   bash setup.sh
   ```
   *Script ini akan otomatis meng-install dependencies dan memandu login OTP GoPay (`node login.js`).*

4. Kembali ke menu **Setup Node.js App** di cPanel, lalu klik tombol **Restart**.
5. Cek aplikasi di browser: `https://gopay.domainkamu.com/health`.

---

## 🦖 Panduan Deploy ke Pterodactyl Panel (Bot / App Hosting)

Bagi kamu yang menggunakan **Pterodactyl Panel** (panel hosting yang umum digunakan untuk Discord bot / server Node.js), ikuti langkah-langkah berikut:

> [!IMPORTANT]
> 💡 **TIPS LOGIN OTP UNTUK PTERODACTYL:**
> Karena konsol web Pterodactyl terkadang kurang responsif untuk input interaktif terminal (`node login.js`), disarankan untuk **melakukan login OTP 1x di PC lokal / VPS terlebih dahulu**, kemudian mengunggah file `.GOPAY_SESI_JANGAN_DIHAPUS.json` yang dihasilkan ke File Manager Pterodactyl.

### 📍 Langkah 1: Persiapkan Sesi Login (Lokal / VPS)
1. Jalankan `npm install` dan `node login.js` di komputer lokal atau VPS kamu.
2. Masukkan nomor HP GoBiz & kode OTP 4-digit.
3. Setelah berhasil login, file `.GOPAY_SESI_JANGAN_DIHAPUS.json` akan otomatis dibuat.

### 📍 Langkah 2: Upload Files ke Pterodactyl
1. Buka **Pterodactyl Panel** -> Pilih Server kamu -> Masuk ke **File Manager**.
2. Upload seluruh file project (termasuk `server.js`, `sessionManager.js`, `package.json`, dll).
3. Upload juga file `.GOPAY_SESI_JANGAN_DIHAPUS.json` yang sudah dibuat pada Langkah 1.
4. Buat file `.env` di File Manager Pterodactyl:
   ```env
   PORT=3000
   API_KEY=API_KEY_RAHASIA_KAMU
   QRIS_STATIC=00020101021126...
   GOPAY_MERCHANT_ID=MERCHANT_ID_KAMU
   ```
   *(Pterodactyl akan menyesuaikan port secara otomatis sesuai alokasi port server kamu).*

### 📍 Langkah 3: Konfigurasi Startup & Console
1. Masuk ke menu **Startup** di Pterodactyl Panel:
   - Set **Startup Command**: `node server.js` atau `npm start`
   - Set **JS File / Entry File**: `server.js`
2. Masuk ke menu **Console** Pterodactyl.
3. Jalankan `npm install` jika package belum terinstall otomatis.
4. Klik **Start** / **Restart** server.

### 📍 Langkah 4: Cek Status Server
Lihat log pada **Console**. Jika berhasil, akan muncul:
```text
[SERVER] Gateway running on port 3000
[GOPAY-SESSION] Verification successful. Merchant name: TOKO KAMU
```
Kamu bisa mengakses endpoint health melalui URL server Pterodactyl kamu (misal: `http://IP_PANEL:PORT/health`).

---

## 🔄 Alur Sistem (Flowchart)

Diagram di bawah memakai [Mermaid](https://mermaid.js.org/) dan tampil otomatis di GitHub/GitLab.

### 1. Gambaran Besar: Dari Order sampai Resi

```mermaid
sequenceDiagram
    autonumber
    participant Toko as Backend Toko
    participant GW as Gateway (server.js)
    participant Pembeli as Pembeli (Browser)
    participant App as E-Wallet / M-Banking
    participant GoPay as API GoPay Merchant

    Toko->>GW: POST /create-qris {amount} + X-Api-Key
    GW->>GW: Cek nominal unik, buat QRIS dinamis, simpan checkout
    GW-->>Toko: qris_id, trx_id, qris_url, amount (final), base_amount, unique_code
    Toko-->>Pembeli: Kirim / redirect ke qris_url
    Pembeli->>GW: GET /qr/:id lalu GET /api/checkout/:id
    GW-->>Pembeli: Halaman checkout (QR, nominal, timer 5 menit)
    Pembeli->>App: Scan QR & bayar sesuai nominal final
    App->>GoPay: Dana masuk ke merchant (SETTLEMENT)
    Pembeli->>GW: Klik "Cek status pembayaran" → GET /api/qr-status/:id
    GW->>GoPay: Ambil mutasi transaksi (merchant-analytics)
    GoPay-->>GW: Daftar transaksi
    GW->>GW: Cocokkan nominal + waktu + status, klaim transaksi
    GW-->>Pembeli: PAID → tampil resi (URL tetap sama)
    Toko->>GW: (Opsional) GET /api/qr-status/:id untuk update order
```

> Tidak ada polling otomatis: GoPay hanya dipanggil saat tombol cek ditekan (atau saat backend toko memanggil endpoint status), agar sesi merchant tidak terdeteksi sebagai bot.

### 2. Pembuatan QRIS (`/create-qris`) + Nominal Unik Hybrid

```mermaid
flowchart TD
    A([Request /create-qris]) --> B{API Key valid?}
    B -- Tidak --> B1[401 Autentikasi gagal]
    B -- Ya --> C{"amount bilangan bulat > 0?"}
    C -- Tidak --> C1["400 Nominal tidak valid<br/>(tolak 100.5, 1e3, abc, 0, negatif)"]
    C -- Ya --> D{QRIS_STATIC ada di .env?}
    D -- Tidak --> D1[500 QRIS_STATIC belum dikonfigurasi]
    D -- Ya --> E["Kumpulkan nominal terpakai:<br/>checkout status ≠ PAID<br/>dan belum kedaluwarsa"]
    E --> F["slot = 0"]
    F --> G["kandidat = amount + slot × Rp100"]
    G --> H{kandidat terpakai?}
    H -- Tidak --> J["Nominal final = kandidat<br/>unique_code = slot × 100"]
    H -- Ya --> I{"slot < 19?"}
    I -- Ya --> I1[slot + 1] --> G
    I -- Tidak --> I2["409 Terlalu banyak checkout aktif<br/>dengan nominal ini"]
    J --> K["Buat QRIS dinamis:<br/>Tag 01 → 12, Tag 54 = nominal final,<br/>hitung ulang CRC16"]
    K --> L{QR berhasil dibuat?}
    L -- Tidak --> L1[500 Gagal membuat QRIS]
    L -- Ya --> M["Buat qris_id acak 128-bit<br/>& trx_id acak"]
    M --> N["Simpan checkout PENDING<br/>ke memori + .checkout-state.json"]
    N --> O(["200: qris_url, amount, base_amount,<br/>unique_code, expires_at (+5 menit)"])
```

Contoh: checkout aktif Rp10.000 sudah ada → request Rp10.000 berikutnya jadi **Rp10.100**, lalu **Rp10.200**, dst. Setelah checkout lunas atau lewat 5 menit, nominalnya bisa dipakai lagi tanpa tambahan.

### 3. Cek Status (`/api/qr-status/:id`)

```mermaid
flowchart TD
    A([GET /api/qr-status/:id]) --> B{Checkout ditemukan?}
    B -- Tidak --> B1[NOT_FOUND]
    B -- Ya --> C{Status sudah PAID?}
    C -- Ya --> C1["PAID + detail transaksi<br/>(tanpa memanggil GoPay)"]
    C -- Tidak --> D[verifyPayment ke API GoPay]
    D -- Error / gangguan --> D1["success: false<br/>(halaman: Status belum dapat diperiksa)"]
    D -- Cocok --> E["Tandai PAID, simpan transaksi,<br/>tulis .checkout-state.json"] --> E1[PAID]
    D -- Tidak cocok --> F{Sudah lewat batas waktu?}
    F -- Ya --> F1[EXPIRED]
    F -- Tidak --> F2[PENDING]
```

### 4. Pencocokan Pembayaran (`verifyPayment`)

```mermaid
flowchart TD
    A([verifyPayment]) --> B["Ambil 20 mutasi terbaru dari GoPay<br/>rentang: dibuat → min(sekarang, batas waktu)"]
    B --> C{Respons 401?}
    C -- Ya --> C1[Refresh sesi otomatis] --> C2{Berhasil?}
    C2 -- Ya --> B
    C2 -- Tidak --> C3[Lempar error]
    C -- Tidak --> D[Periksa tiap transaksi]
    D --> E{"Ada ID transaksi?<br/>gross_amount = nominal final × 100 (sen)?<br/>waktu di dalam rentang checkout?<br/>status SETTLEMENT / CAPTURE?"}
    E -- Tidak --> N{Masih ada transaksi lain?}
    E -- Ya --> F{Sudah diklaim?}
    F -- Belum --> G[Klaim untuk checkout ini] --> R([Kembalikan transaksi])
    F -- "Diklaim checkout ini" --> R
    F -- "Diklaim checkout lain" --> N
    N -- Ya --> D
    N -- Tidak --> X([null = belum ada pembayaran])
```

> Satu transaksi GoPay hanya bisa melunasi satu checkout. Nominal unik mencegah dua checkout aktif menunggu nominal yang sama, sehingga pembayaran tidak tertukar.

### 5. Tampilan Halaman Checkout (`/qr/:id`)

Satu URL untuk semua status; isi halaman berubah sesuai data dari server.

```mermaid
flowchart TD
    A([Buka /qr/:id]) --> B["GET /api/checkout/:id"]
    B -- PENDING --> C["Checkout<br/>QR + nominal + timer"]
    B -- PAID --> R["Resi<br/>detail transaksi + watermark LUNAS"]
    B -- EXPIRED --> K["Kedaluwarsa<br/>tanpa nominal"]
    B -- 404 --> T[Tidak ditemukan]
    B -- Gangguan --> U[Belum dapat diperiksa]

    C -- Klik Cek status --> S{Hasil cek}
    S -- PAID --> R
    S -- PENDING --> C1[Pesan: pembayaran belum ditemukan] --> C
    S -- EXPIRED --> K
    S -- Gagal / error --> U
    C -- Timer habis --> K

    K -- Klik Saya sudah bayar --> S2{Ada pembayaran<br/>sebelum batas waktu?}
    S2 -- Ya --> R
    S2 -- Tidak --> K

    U -- Klik Periksa kembali --> B
```

| Tampilan | Kapan muncul | Isi utama |
|---|---|---|
| **Checkout** | Belum dibayar & masih dalam 5 menit | QR, nominal final, timer, tombol cek, bagikan/unduh |
| **Resi** | Pembayaran terverifikasi | Nominal, ID transaksi GoPay, order ID, penerbit, waktu, watermark LUNAS, tombol cetak |
| **Kedaluwarsa** | Lewat 5 menit tanpa pembayaran terverifikasi | Tanpa nominal, tombol "Saya sudah bayar, cek status" |
| **Belum dapat diperiksa** | Server/GoPay tidak bisa dihubungi | Bukan berarti gagal; tombol periksa kembali |
| **Tidak ditemukan** | Link salah / checkout tidak ada | Arahan menghubungi merchant |

> Status **gagal/dibatalkan** sudah ada tampilannya, tetapi API GoPay yang dipakai hanya membaca mutasi sukses, sehingga gateway tidak pernah mengirim status tersebut.

---

## 📡 API Reference

Semua endpoint memerlukan autentikasi. Bisa lewat **Header** atau **Query Parameter**:

```text
Header   : X-Api-Key: <API_KEY>
Query    : ?api_key=<API_KEY>
```

---

### `GET /token-status` — Cek Status Sesi Token
Memverifikasi apakah token GoPay Merchant masih aktif dan valid.
```http
GET http://vps-ip:3000/token-status?api_key=RAHASIA
```
**Respon Sukses:**
```json
{
  "success": true,
  "data": {
    "token_status": "valid",
    "message": "Token dan Sesi GoPay Merchant Aktif"
  }
}
```

---

### `GET /create-qris` — Buat QRIS Dinamis
Membuat QRIS nominal custom dari QRIS statis secara *in-memory* (lokal). QR aktif selama **5 menit**.
```http
GET http://vps-ip:3000/create-qris?amount=25000&api_key=RAHASIA
```
| Parameter | Tipe | Keterangan |
|---|---|---|
| `amount` | `number` | Nominal transaksi dalam Rupiah, bilangan bulat positif (wajib) |
| `api_key` | `string` | API Key kamu |

**Respon Sukses:**
```json
{
  "success": true,
  "data": {
    "qris_id": "abc123xyz",
    "trx_id": "TRX-A3F8K2M9",
    "qris_url": "http://vps-ip:3000/qr/abc123xyz",
    "qris_code": "00020101021126...",
    "amount": 25100,
    "base_amount": 25000,
    "unique_code": 100,
    "expires_at": "2026-07-24T00:20:00.000Z",
    "expires_in": "5 menit"
  }
}
```

> [!IMPORTANT]
> **Nominal unik hybrid.** Jika tidak ada checkout aktif (belum lunas & belum kedaluwarsa) dengan nominal yang sama, `amount` = nominal asli dan `unique_code` = 0. Jika sudah ada, nominal dinaikkan kelipatan **Rp100** (25.000 → 25.100 → 25.200, dst.) sampai unik, maksimal 20 slot; slot ke-21 ditolak dengan HTTP `409`. Pembeli membayar `amount`, jadi gunakan `amount` (bukan `base_amount`) untuk tagihan dan untuk `/check-payment`.

> [!TIP]
> Simpan `trx_id` yang dikembalikan. Gunakan nilai ini sebagai parameter `trx_id` saat memanggil `/check-payment` agar dua payment dengan nominal sama tidak saling klaim transaksi satu sama lain.

### `GET /qr/:id` — Halaman Pembayaran QRIS Interaktif (Web UI)
Membuka halaman HTML pembayaran QRIS yang interaktif. Dilengkapi dengan:
- **Tombol Cek Manual ("🔄 Cek Status Pembayaran")** — *(Paling Aman / Anti-Banned)* Pengecekan 1x klik instan setelah pembeli transfer.
- **Hitung Mundur Kedaluwarsa 5 Menit** — Countdown visual batas waktu transaksi.
- **Checkbox Toggle Auto-Polling (Opsional)** — Off secara default untuk proteksi rate-limit. Jika dicentang pembeli, mengecek status setiap 8 detik di background.
- Format gambar mentah bisa diakses dengan query `?format=raw` atau `?raw=1`.

---

### `GET /api/qr-status/:id` — Status Check Public (Tanpa API Key)
Endpoint public yang digunakan oleh halaman HTML `/qr/:id` untuk memeriksa status pembayaran tanpa perlu mengekspos `API_KEY` di browser pembeli.

```http
GET http://vps-ip:3000/api/qr-status/abc123xyz
```

---

### `GET /check-payment` — Cek Pembayaran Masuk (Backend / Server-to-Server)
Mencari transaksi yang cocok berdasarkan nominal dan timestamp. Setiap transaksi hanya bisa diklaim 1x per `trx_id` (anti klaim ganda, termasuk untuk dua payment dengan nominal sama).
```http
GET http://vps-ip:3000/check-payment?amount=25000&trx_id=TRX-A3F8K2M9&api_key=RAHASIA
```
| Parameter | Tipe | Default | Keterangan |
|---|---|---|---|
| `amount` | `number` | — | Nominal transaksi yang dicari (wajib) |
| `trx_id` | `string` | — | TRX-ID dari `/create-qris` — scope klaim agar tidak tabrakan dengan payment nominal sama (sangat direkomendasikan) |
| `startTime` | `string` | 24 jam lalu | Timestamp ISO awal pencarian |
| `api_key` | `string` | — | API Key kamu |

**Respon Sukses (Lunas):**
```json
{
  "success": true,
  "paid": true,
  "transaction": {
    "transaction_id": "gopay-internal-tx-id",
    "order_id": "GOPAY-1234567890",
    "amount": 25000,
    "payer_issuer": "GoPay / BCA",
    "payment_type": "QRIS",
    "transaction_time": "2026-07-24T00:15:12.000Z"
  }
}
```

---

### `GET /transactions` — Riwayat Mutasi Transaksi
```http
GET http://vps-ip:3000/transactions?api_key=RAHASIA
```
| Parameter | Tipe | Default | Keterangan |
|---|---|---|---|
| `startTime` | `unix timestamp` | 3 hari lalu | Waktu awal (dalam detik) |
| `endTime` | `unix timestamp` | Sekarang | Waktu akhir (dalam detik) |
| `pageSize` | `number` | `20` | Jumlah transaksi yang diambil |

---

### `GET /api/logs` — Log Aktivitas Gateway
```http
GET http://vps-ip:3000/api/logs?api_key=RAHASIA
```

---

## 🌐 Cara Request: GET vs POST

Gateway ini sangat fleksibel untuk diintegrasikan ke sistem toko online (PHP, Laravel, Node.js, Python, WordPress, dll):

| Metode | Contoh Pemanggilan |
|---|---|
| **GET (URL Query)** | `http://vps-ip:3000/create-qris?amount=25000&api_key=RAHASIA` |
| **POST (JSON Body)** | `POST /create-qris` dengan Body: `{"amount": 25000}` & Header `X-Api-Key` |

---

## 📁 Struktur Project

```
gopay-gateway/
├── server.js                         # Express API Server & Logika Gateway (QRIS, nominal unik, cek status)
├── checkout.html                     # Halaman pembeli di /qr/:id (1 file untuk semua tampilan, lihat di bawah)
├── login.js                          # CLI Login OTP Interaktif Terminal (Encrypted)
├── sessionManager.js                 # Auto-Refresh Sesi & Token Manager (Encrypted)
├── setup.sh                          # Script Otomatisasi Install & Setup (Linux/cPanel)
├── package.json                      # Daftar dependency & script npm
├── .env                              # File Konfigurasi Rahasia (Local, tidak di-commit)
├── .env.example                      # Template Konfigurasi
├── .GOPAY_SESI_JANGAN_DIHAPUS.json   # File Sesi Aktif (Wajib Ada di VPS/cPanel, tidak di-commit)
├── .checkout-state.json              # Data checkout & status lunas (dibuat otomatis, tidak di-commit)
├── docs/mockups/                     # Gambar mockup tampilan frontend untuk README
├── Dockerfile                        # Konfigurasi Docker
└── docker-compose.yml                # Konfigurasi Docker Compose
```

**Isi `checkout.html`.** Semua tampilan ada di satu file dan memakai URL yang sama (`/qr/<kode>`). Tampilan dipilih otomatis sesuai status dari server:

| Tampilan | Status |
|---|---|
| Checkout QRIS (QR, nominal, timer) | `PENDING` |
| Resi pembayaran berhasil (watermark LUNAS) | `PAID` |
| Waktu pembayaran habis | `EXPIRED` |
| Status belum dapat diperiksa | Gangguan jaringan / server |
| Pembayaran tidak ditemukan | `NOT_FOUND` / 404 |
| Pembayaran gagal / dibatalkan | `FAILED` / `CANCELLED` (tampilan tersedia, belum dikirim oleh gateway) |

> [!NOTE]
> `.checkout-state.json` menyimpan checkout agar link `/qr/<kode>` dan resi tetap bisa dibuka setelah server restart. Jika memakai Docker, tambahkan volume untuk file ini agar tidak hilang saat container dibuat ulang.

---

## 💬 Kontak & Komunitas

Ada pertanyaan, error, atau mau diskusi? Hubungi langsung:

<p align="center">
  <a href="https://t.me/ahmadzakiyo">
    <img src="https://img.shields.io/badge/Telegram-Chat%20Owner-2CA5E0?logo=telegram&logoColor=white&style=for-the-badge" alt="Chat Owner" />
  </a>
  &nbsp;
  <a href="https://t.me/nuxysproject">
    <img src="https://img.shields.io/badge/Telegram-Channel%20Updates-2CA5E0?logo=telegram&logoColor=white&style=for-the-badge" alt="Channel" />
  </a>
</p>

- 👤 **Owner / Developer:** [@ahmadzakiyo](https://t.me/ahmadzakiyo)
- 📢 **Channel (Update & Project):** [@nuxysproject](https://t.me/nuxysproject)

---

## ☕ Dukung Project Ini

Kalau project ini bermanfaat buat kamu, traktir saya kopi ya! ☕

<p align="center">
  <img src="https://raw.githubusercontent.com/ahmadzakiyox/DB/main/6269360055874426106_121.jpg" alt="QRIS Donasi ahmadzakiyo" width="250" />
  <br/>
  <sub>Nominal bebas — terima kasih banyak! 🙏</sub>
</p>
