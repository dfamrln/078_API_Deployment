## Dokumentasi & Pengujian Endpoint (Postman)

### 1. Register User
Mendaftarkan akun baru ke dalam sistem.

- **Endpoint:** `POST https://078-api-deployment.vercel.app/api/register`
- **Request Body (`application/json`):**


- **Screenshot Pengujian:**

<!-- TODO: ganti dengan screenshot Postman milikmu -->

---

### 2. Login User
Autentikasi akun untuk mendapatkan token akses JWT.

- **Endpoint:** `POST https://078-api-deployment.vercel.app/api/login`
- **Request Body (`application/json`):**

- **Screenshot Pengujian:**

<!-- TODO: ganti dengan screenshot Postman milikmu -->

---

### 3. Tambah Data Komik (Create)
Menambahkan data komik baru (memerlukan Bearer Token).

- **Endpoint:** `POST https://078-api-deployment.vercel.app/api/komik`
- **Headers:** `Authorization: Bearer <token>`
- **Request Body (`application/json`):**

- **Screenshot Pengujian:**

<!-- TODO: ganti dengan screenshot Postman milikmu -->

---

### 4. Ubah Data Komik (Update)
Memperbarui data komik berdasarkan ID (memerlukan Bearer Token).

- **Endpoint:** `PUT https://078-api-deployment.vercel.app/api/komik/1`
- **Headers:** `Authorization: Bearer <token>`
- **Request Body (`application/json`):**

- **Screenshot Pengujian:**

<!-- TODO: ganti dengan screenshot Postman milikmu -->

---

### 5. Hapus Data Komik (Delete)
Menghapus data komik berdasarkan ID (memerlukan Bearer Token).

- **Endpoint:** `DELETE https://078-api-deployment.vercel.app/api/komik/1`
- **Headers:** `Authorization: Bearer <token>`
- **Response (`200 OK`):**


- **Screenshot Pengujian:**

<!-- TODO: ganti dengan screenshot Postman milikmu -->

---
