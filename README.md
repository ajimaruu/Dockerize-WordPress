# WordPress Docker Compose (WordPress + MySQL + Redis)

## 📌 Deskripsi

Project ini menjalankan **WordPress CMS menggunakan Docker Compose** dengan tiga container:

* **WordPress** → Web application
* **MySQL** → Database
* **Redis** → Object cache

WordPress dapat diakses melalui browser dan terhubung dengan MySQL serta Redis melalui Docker network.

---

# 📂 Struktur Project

```
.
├── docker-compose.yml
├── README.md
└── screenshots
```

---

# 🚀 Cara Menjalankan

1. Clone repository

```
git clone https://github.com/ajimaruu/Dockerize-WordPress.git 
cd Dockerize-WordPress
```

2. Jalankan Docker Compose

```
docker compose up -d
```

3. Cek container berjalan

```
docker ps
```

Harus muncul 3 container:

```
wordpress
mysql
redis
```

4. Buka WordPress di browser

```
http://localhost:8000
```

Lalu lakukan instalasi WordPress melalui halaman web.

---

# 🧪 Testing

### Test Redis

```
docker exec -it redis redis-cli
PING
```

Output:

```
PONG
```

## 📸 Screenshots

### WordPress Installation
![install](screenshots/install.png)

### WordPress Dashboard
![dashboard](screenshots/dashboard.png)

### Docker Containers
![docker](screenshots/docker-ps.png)

### Redis Test
![redis](screenshots/redis.png)

# ❓ Jawaban Pertanyaan

### 1. Kenapa perlu volume untuk MySQL?

Volume digunakan agar **data database tetap tersimpan walaupun container dihapus atau restart**.

---

### 2. Apa fungsi `depends_on`?

`depends_on` memastikan **WordPress dijalankan setelah container MySQL berjalan**.

---

### 3. Bagaimana WordPress connect ke MySQL?

WordPress terhubung ke MySQL menggunakan **nama service sebagai hostname**:

```
WORDPRESS_DB_HOST=mysql:3306
```

---

### 4. Apa keuntungan Redis untuk WordPress?

Redis digunakan sebagai **object cache** sehingga:

* mempercepat loading website
* mengurangi query database
* meningkatkan performa WordPress

---