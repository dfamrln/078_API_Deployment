# 078_API_Deployment

**Praktikum 10 – Pengembangan Web Service**

REST API Komik dengan autentikasi JWT (Express + Sequelize + PostgreSQL) yang di-deploy ke **Vercel** dengan database **Supabase**.

- **NIM:** 078
- **Base URL:** https://078apideployment.vercel.app

---

## Teknologi

- Node.js + Express
- Sequelize ORM + PostgreSQL (`pg`, `pg-hstore`)
- JSON Web Token (`jsonwebtoken`) dan `bcrypt`
- Vercel (hosting) + Supabase (database)

## Struktur Folder

```
├── config/
│   ├── config.js        # konfigurasi development & production (POSTGRES_URL + SSL)
│   └── db.js            # koneksi & sinkronisasi database
├── controller/
│   ├── komikController.js
│   └── userController.js
├── middleware/
│   └── authMiddleware.js
├── models/
│   ├── index.js
│   ├── komik.js
│   └── user.js
├── routes/
│   └── api.js
├── screenshots/         # hasil pengujian Postman
├── index.js
└── package.json
```

## Menjalankan Secara Lokal

```bash
npm install
cp .env.example .env    # isi data database & JWT
npm run dev
```

Server berjalan di `http://localhost:3000`.

## Environment Variables (Vercel)

| Key | Keterangan |
|---|---|
| `POSTGRES_URL` | Connection string dari Supabase |
| `JWT_SECRET` | Secret untuk menandatangani token |
| `JWT_EXPIRES` | Masa berlaku token, contoh `1d` |

---

## Dokumentasi & Pengujian Endpoint (Postman)

| No | Method | Endpoint | Token |
|---|---|---|---|
| 1 | POST | `/api/register` | – |
| 2 | POST | `/api/login` | – |
| 3 | POST | `/api/komik` | Bearer |
| 4 | GET | `/api/komik` | – |
| 5 | PUT | `/api/komik/:id` | Bearer |
| 6 | DELETE | `/api/komik/:id` | Bearer |

### 1. Register User
Mendaftarkan akun baru.

- **Endpoint:** `POST https://078apideployment.vercel.app/api/register`
- **Request Body (`application/json`):**

```json
{
  "email": "078@gmail.com",
  "password": "123456"
}
```

- **Response:** `201 Created`

![Register](screenshots/register.png)

---

### 2. Login User
Autentikasi akun untuk mendapatkan token JWT.

- **Endpoint:** `POST https://078apideployment.vercel.app/api/login`
- **Request Body (`application/json`):**

```json
{
  "email": "078@gmail.com",
  "password": "123456"
}
```

- **Response:** `200 OK` (berisi `token`)

![Login](screenshots/login.png)

---

### 3. Tambah Data Komik (Create)
Menambahkan data komik baru (memerlukan Bearer Token).

- **Endpoint:** `POST https://078apideployment.vercel.app/api/komik`
- **Headers:** `Authorization: Bearer <token>`
- **Request Body (`application/json`):**

```json
{
  "title": "One Piece",
  "description": "Petualangan Luffy mencari harta karun One Piece",
  "author": "Eiichiro Oda"
}
```

- **Response:** `201 Created`

![Tambah Komik](screenshots/post-komik.png)

---

### 4. Lihat Semua Komik (Read)
Menampilkan seluruh data komik (publik, tanpa token).

- **Endpoint:** `GET https://078apideployment.vercel.app/api/komik`
- **Response:** `200 OK`

![Lihat Komik](screenshots/get-komik.png)

---

### 5. Ubah Data Komik (Update)
Memperbarui data komik berdasarkan ID (memerlukan Bearer Token).

- **Endpoint:** `PUT https://078apideployment.vercel.app/api/komik/1`
- **Headers:** `Authorization: Bearer <token>`
- **Request Body (`application/json`):**

```json
{
  "title": "One Piece (Updated)",
  "description": "Petualangan Luffy dan kru Topi Jerami",
  "author": "Eiichiro Oda"
}
```

- **Response:** `200 OK`

![Ubah Komik](screenshots/put-komik.png)

---

### 6. Hapus Data Komik (Delete)
Menghapus data komik berdasarkan ID (memerlukan Bearer Token).

- **Endpoint:** `DELETE https://078apideployment.vercel.app/api/komik/1`
- **Headers:** `Authorization: Bearer <token>`
- **Response:** `200 OK`

```json
{
  "message": "Komik deleted succesfully"
}
```

![Hapus Komik](screenshots/delete-komik.png)
