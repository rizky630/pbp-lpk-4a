# LKP 4A - RESTful API Sederhana dengan Express.js

Aplikasi REST API sederhana untuk manajemen data item menggunakan Express.js dengan penyimpanan *in-memory* (array).

## Cara Menjalankan Project
1. Masuk ke folder project: `cd lpk-4a`
2. Install dependencies: `npm install`
3. Jalankan server development: `npm run dev`
4. Server berjalan di `http://localhost:3000`

## Dokumentasi Endpoint API

| Method | Endpoint | Deskripsi | Request Body (JSON) | Status Code |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/items` | Mengambil semua data item | - | `200 OK` |
| `GET` | `/api/items/:id` | Mengambil detail 1 item berdasarkan ID | - | `200 OK` / `404 Not Found` |
| `POST` | `/api/items` | Menambahkan item baru | `{"nama": "String", "harga": Number}` | `201 Created` / `400 Bad Request` |
| `PUT` | `/api/items/:id` | Memperbarui data item berdasarkan ID | `{"nama": "String", "harga": Number}` | `200 OK` / `404 Not Found` |
| `DELETE` | `/api/items/:id` | Menghapus item berdasarkan ID | - | `200 OK` / `404 Not Found` |