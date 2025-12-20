# Praktikum 5 – Web Service Engineering (WSE)

## 📌 Deskripsi Praktikum

Praktikum 5 membahas **pembangunan RESTful CRUD API** menggunakan **Express.js** untuk satu resource, yaitu **products**. Mahasiswa diminta untuk merancang endpoint REST, mengimplementasikan operasi **Create, Read, Update, Delete**, melakukan pengujian menggunakan **Postman**, serta mendokumentasikan hasil pengujian sebagai evidence praktikum.

---

## 🎯 Tujuan Praktikum

1. Memahami konsep dasar RESTful API dan resource
2. Mendesain endpoint CRUD sederhana
3. Mengimplementasikan operasi Create, Read, Update, Delete
4. Menggunakan status code HTTP dengan benar (200, 201, 400, 404, 500)
5. Menguji endpoint menggunakan Postman
6. Mendokumentasikan hasil uji sebagai evidence praktikum

---

## 🧰 Tools & Teknologi

* **Node.js 18+**
* **Express.js**
* **npm**
* **Visual Studio Code**
* **Postman**

---

## 📁 Struktur Folder

```
P5-CRUD-REST-NIM
│
├── server.js
├── package.json
├── package-lock.json
├── node_modules
├── screenshots
│   ├── 01-create-product.png
│   ├── 02-get-products.png
│   ├── 03-get-product-by-id.png
│   ├── 04-update-product.png
│   └── 05-delete-product.png
└── README.md
```

---

## ▶️ Menjalankan Server

1. Install dependency

```bash
npm install
```

2. Jalankan server

```bash
node server.js
```

Jika berhasil, akan muncul pesan:

```
Server berjalan di http://localhost:3000
```

---

## 🔗 Daftar Endpoint (CRUD Products)

| Method | Endpoint      | Keterangan                |
| ------ | ------------- | ------------------------- |
| POST   | /products     | Menambahkan produk baru   |
| GET    | /products     | Menampilkan semua produk  |
| GET    | /products/:id | Menampilkan detail produk |
| PUT    | /products/:id | Memperbarui produk        |
| DELETE | /products/:id | Menghapus produk          |

---

## 🧪 Hasil Pengujian (Postman)

Pengujian dilakukan menggunakan **Postman** sesuai instruksi Modul Praktikum 5.

### 1️⃣ Create Produk (POST)

Endpoint:

```
POST /products
```

Headers:

```
Content-Type: application/json
```

Body:

```json
{
  "name": "Laptop",
  "price": 15000000
}
```

Hasil: **201 Created** – Produk berhasil ditambahkan.

![Create Product](./ss_postman/Create_Products5.png)

---

### 2️⃣ Get Semua Produk (GET)

Endpoint:

```
GET /products
```

Hasil: **200 OK** – Daftar produk berhasil ditampilkan.

![Get Products](./ss_postman/Get_All5.png)

---

### 3️⃣ Get Produk Berdasarkan ID (GET)

Endpoint:

```
GET /products/1
```

Hasil: **200 OK** – Detail produk berhasil ditampilkan.

![Get Product By ID](./ss_postman/Get_byID5.png)

---

### 4️⃣ Update Produk (PUT)

Endpoint:

```
PUT /products/1
```

Headers:

```
Content-Type: application/json
```

Body:

```json
{
  "name": "Laptop Gaming",
  "price": 18000000
}
```

Hasil: **200 OK** – Produk berhasil diperbarui.

![Update Product](./ss_postman/PUT_Update5.png)

---

### 5️⃣ Delete Produk (DELETE)

Endpoint:

```
DELETE /products/1
```

Hasil: **200 OK** – Produk berhasil dihapus.

![Delete Product](./screenshots/05-delete-product.png)

---

## ✅ Checklist Praktikum

* [x] Project bernama `P5-CRUD-REST-NIM`
* [x] Server berjalan tanpa error
* [x] Semua endpoint CRUD berfungsi
* [x] Status code sesuai standar REST
* [x] Pengujian menggunakan Postman
* [x] Screenshot evidence lengkap
* [x] README.md tersedia

---

## 👨‍🎓 Identitas Praktikum

* **Mata Kuliah** : Web Service Engineering
* **Modul** : Praktikum 5 – RESTful CRUD API
* **Dosen Pengampu** : Muhayat, M.IT

---

✍️ *README ini dibuat sebagai dokumentasi resmi Praktikum 5 WSE.*
