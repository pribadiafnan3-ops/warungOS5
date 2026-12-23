# WarungOS

**Kelola Stok, Transaksi, dan Keuangan dalam Satu Sistem.**

Aplikasi manajemen warung/minimarket modern untuk UMKM Indonesia.  
Terinspirasi dari sistem operasional Alfamart & Indomaret, dirancang untuk usaha kecil dan menengah.

## Stack

| Layer | Teknologi |
|-------|-----------|
| Frontend | React 19 + TypeScript + Vite |
| Styling | Tailwind CSS v4 |
| Ikon | Lucide React |
| Grafik | Recharts |
| State | Zustand (siap dipakai) |
| Backend | Firebase (Auth + Firestore) |
| Hosting | Firebase Hosting |
| Mata uang | Rupiah (IDR) |
| Bahasa | Bahasa Indonesia |
| Zona waktu | Asia/Jakarta |

## Fitur yang Sudah Berfungsi

### ✅ Fondasi (Tahap 1–2)
- Struktur proyek modular (components, pages, services, types)
- Sidebar navigasi + header responsive
- Routing dengan React Router
- Autentikasi email/password (Firebase Auth)
- Role-based access: Owner / Admin / Kasir
- Firestore Security Rules (least privilege + storeId isolation)
- UI components: Button, Input, Card, Modal, Badge, EmptyState, Loading
- Format Rupiah & tanggal Indonesia

### ✅ Produk (Tahap 3 parsial)
- CRUD produk (create, edit, soft-delete/nonaktif)
- Validasi SKU unik, harga/stok tidak negatif
- Filter & pencarian (nama, SKU, barcode, kategori, status stok)
- Indikator stok habis / menipis / aman
- Estimasi margin per unit

### ✅ Kasir / POS (Tahap 4)
- Cari produk (nama/SKU/barcode)
- Keranjang: tambah, ubah qty, hapus
- Diskon, metode bayar (tunai/transfer/QRIS)
- Hitung kembalian otomatis
- **Transaksi atomic** via Firestore `runTransaction`:
  - Validasi stok
  - Simpan sale
  - Kurangi stok
  - Catat inventory movement
  - Catat cash transaction
- Idempotency key (cegah double submit)
- Pembatalan transaksi + restore stok + koreksi kas

### ✅ Stok & Keuangan (core logic)
- Stok Masuk: `createPurchase` atomic (stok naik, utang supplier, kas hanya jika dibayar)
- Stok Keluar: `createStockOut` atomic (stok turun, movement tercatat)
- Dashboard statistik real dari Firestore
- Grafik penjualan 7 hari

## Struktur Folder

```
warungos/
├── public/
├── src/
│   ├── components/
│   │   ├── layout/       # Sidebar, Header, AppLayout
│   │   ├── ui/           # Button, Input, Card, Modal, Badge, ...
│   │   ├── pos/
│   │   ├── products/
│   │   └── ...
│   ├── contexts/         # AuthContext
│   ├── hooks/
│   ├── lib/              # firebase.ts, utils.ts
│   ├── pages/            # Semua halaman menu
│   ├── services/         # productService, salesService, stockService, dashboardService
│   ├── stores/
│   ├── types/            # TypeScript interfaces
│   ├── utils/
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── firestore.rules
├── firestore.indexes.json
├── firebase.json
├── .env.example
├── package.json
└── README.md
```

## Cara Menjalankan

### 1. Install dependencies

```bash
cd warungos
npm install
```

### 2. Setup Firebase

1. Buat project di [Firebase Console](https://console.firebase.google.com)
2. Aktifkan **Authentication** → Email/Password
3. Buat **Cloud Firestore** (mode production)
4. Daftarkan Web App, salin config
5. Copy `.env.example` → `.env` dan isi:

```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_DEMO_MODE=true
```

### 3. Deploy Security Rules & Indexes

```bash
npm install -g firebase-tools
firebase login
firebase use <project-id>
firebase deploy --only firestore:rules,firestore:indexes
```

### 4. Buat User Pertama (Owner)

Karena tidak ada registrasi publik, buat user via Firebase Console:

1. Authentication → Add user (email + password)
2. Di Firestore, buat dokumen `users/{uid}`:

```json
{
  "uid": "<uid-dari-auth>",
  "email": "owner@warung.com",
  "displayName": "Pemilik Warung",
  "role": "owner",
  "storeId": "store-001",
  "createdAt": "2026-12-23T00:00:00.000Z",
  "updatedAt": "2026-12-23T00:00:00.000Z"
}
```

3. Buat dokumen `stores/store-001`:

```json
{
  "id": "store-001",
  "name": "Warung Sejahtera",
  "address": "Jl. Contoh No. 1",
  "ownerId": "<uid>",
  "createdAt": "2026-12-23T00:00:00.000Z",
  "updatedAt": "2026-12-23T00:00:00.000Z"
}
```

### 5. Jalankan Development Server

```bash
npm run dev
```

Buka http://localhost:5173

## Cara Menguji Transaksi

1. Login sebagai owner
2. **Data Barang** → Tambah beberapa produk (misal: Indomie, Aqua, Beras)
3. Pastikan stok > 0
4. **Kasir / POS** → Cari produk → tambah ke keranjang → bayar
5. Cek:
   - Stok berkurang di Data Barang
   - Transaksi muncul di Riwayat
   - Dashboard omzet bertambah
6. **Riwayat** → Batalkan transaksi → stok kembali

## Metode Harga Modal

Versi awal menggunakan **snapshot harga modal** pada setiap item transaksi penjualan.  
Saat sale dibuat, `costPrice` produk disalin ke `SaleItem`.  
Keuntungan kotor = Σ (sellPrice − costPrice) × qty.

Alternatif ke depan: weighted average cost (WAC) yang dihitung ulang setiap stok masuk.

## Aturan Keuangan Penting

| Skenario | Dampak Kas | Dampak Utang | Dampak Omzet |
|----------|------------|--------------|--------------|
| Penjualan POS | +kas/bank | — | +omzet |
| Pembelian lunas | −kas | — | — |
| Pembelian belum bayar | — | +utang supplier | — |
| Bayar utang supplier | −kas | −utang | — |
| Batalkan penjualan | −kas (koreksi) | — | −omzet (status cancelled) |
| Modal tambahan | +kas | — | — (bukan keuntungan) |

**Sumber kebenaran saldo kas** = agregasi semua dokumen `cashTransactions` (bukan field counter yang di-update dari banyak tempat).

## Deployment ke Firebase Hosting

```bash
npm run build
firebase deploy --only hosting
```

## Tahap Selanjutnya (TODO)

- [ ] Form Stok Masuk multi-item + status pembayaran
- [ ] Form Stok Keluar dengan alasan
- [ ] CRUD Supplier + pembayaran utang
- [ ] Modul Keuangan lengkap (manual entry, filter, grafik)
- [ ] Laporan lengkap + ekspor CSV
- [ ] Tombol "Isi Data Demo" (20 produk warung Indonesia)
- [ ] Cetak struk browser (`window.print`)
- [ ] Cloud Functions untuk operasi super-sensitif (opsional)

## Keamanan

- Security Rules membatasi akses per `storeId` dan `role`
- Tidak ada registrasi publik
- Soft-delete produk (histori terjaga)
- Transaksi atomic mencegah inkonsistensi stok
- Idempotency key mencegah double-charge
- Private key / Admin SDK **tidak pernah** di frontend

---

Dibangun untuk UMKM Indonesia 🇮🇩
