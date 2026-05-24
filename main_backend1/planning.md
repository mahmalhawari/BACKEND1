# Rencana Pengembangan Proyek: CRUD API dengan Autentikasi JWT

Dokumen ini berisi panduan alur kerja (workflow) langkah demi langkah untuk membangun aplikasi backend Node.js menggunakan Express.js, MySQL, dan keamanan berbasis JSON Web Token (JWT).

## Fase 1: Persiapan Lingkungan & Instalasi 🛠️
1. **Inisialisasi Proyek**: 
   - Buka terminal di dalam folder `crud-auth`.
   - Jalankan `npm init -y` untuk membuat file `package.json`.
2. **Instalasi Library (Dependencies)**:
   - Jalankan `npm install express mysql2 dotenv bcryptjs jsonwebtoken`.
   - *(Catatan: `body-parser` dapat diabaikan karena Express versi terbaru sudah memiliki bawaan `express.json()`)*.
3. **Persiapan Variabel Lingkungan**:
   - Buat file `.env` di root folder untuk menyimpan port, kredensial database, dan JWT Secret.

## Fase 2: Konfigurasi Database 🗄️
1. **Buat Database & Tabel**:
   - Buka alat manajemen MySQL (XAMPP/phpMyAdmin/DBeaver/dll).
   - Eksekusi query SQL untuk membuat database `crud_auth`.
   - Eksekusi query SQL untuk membuat tabel `users` (id, name, email, password).
2. **Koneksi Aplikasi ke Database**:
   - Buat folder `config` dan file `db.js`.
   - Tulis kode menggunakan library `mysql2` untuk menyambungkan Node.js ke MySQL.

## Fase 3: Pembuatan Komponen Inti (MVC) 🧠
Langkah ini dilakukan secara berurutan karena saling bergantung:

1. **Pembuatan Model (`models/userModel.js`)**:
   - Buat fungsi-fungsi khusus untuk berinteraksi langsung dengan MySQL:
     - `create`: Menambahkan user baru (Register).
     - `findByEmail`: Mencari user berdasarkan email (Login).
     - `findAll`, `findById`, `update`, `delete`: Operasi CRUD standar.
2. **Pembuatan Middleware Keamanan (`middleware/authMiddleware.js`)**:
   - Buat fungsi pencegat (`protect`).
   - Logika: Ambil token dari header `Authorization` -> Verifikasi dengan `jsonwebtoken` -> Tolak jika tidak valid, izinkan lanjut (panggil `next()`) jika valid.
3. **Pembuatan Controller (`controllers/userController.js`)**:
   - **Logika Register**: Terima request -> Enkripsi (Hash) password menggunakan `bcryptjs` -> Panggil Model `create`.
   - **Logika Login**: Terima request -> Panggil Model `findByEmail` -> Bandingkan password dengan `bcryptjs` -> Jika cocok, terbitkan JWT.
   - **Logika CRUD Lainnya**: Panggil fungsi Model terkait dan kembalikan respons berbentuk JSON.

## Fase 4: Integrasi & Routing 🚦
1. **Pengaturan Rute (`routes/userRoutes.js`)**:
   - Buat instance Express Router.
   - Sambungkan URL endpoint (contoh: `/register`, `/users`) dengan fungsi di `userController`.
   - Terapkan `authMiddleware` HANYA pada endpoint yang butuh login (seperti ambil, edit, hapus data).
2. **Penyatuan di Main App (`app.js`)**:
   - Inisialisasi Express app.
   - Pasang `dotenv` dan `express.json()`.
   - Daftarkan `userRoutes` dengan awalan `/api`.
   - Jalankan server (`app.listen`) pada port yang ditentukan (misal: 3000).

## Fase 5: Pengujian (Testing) dengan Postman 🧪
1. **Jalankan Server**: Ketik `node app.js` di terminal.
2. **Skenario Pengujian**:
   - **Test 1**: Kirim `POST /api/register` dengan Body JSON (name, email, password). Pastikan sukses.
   - **Test 2**: Kirim `POST /api/login` dengan Body JSON (email, password yang sama). Salin token JWT yang didapatkan.
   - **Test 3**: Kirim `GET /api/users`. Taruh token yang di-copy ke tab *Authorization -> Bearer Token*. Pastikan mendapat balasan list user (dan lihat password-nya sudah dalam bentuk *hash*!).
   - **Test 4 & 5**: Uji fungsi `PUT` dan `DELETE` dengan format URL `api/users/:id`.

---
*Dokumen ini dapat digunakan sebagai referensi alur saat melakukan presentasi atau penjelasan tugas perkuliahan.*
