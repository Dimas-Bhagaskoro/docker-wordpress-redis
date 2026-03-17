# Dockerized WordPress dengan MySQL dan Redis

## Deskripsi

Project ini bertujuan untuk menjalankan WordPress menggunakan Docker Compose dengan MySQL sebagai database dan Redis sebagai object cache.

## Services

Terdapat 3 container utama:

1. WordPress
2. MySQL
3. Redis

## Cara Menjalankan

1. Clone repository

```
git clone <URL_REPOSITORY>
```

2. Masuk ke folder project

```
cd docker-wordpress
```

3. Jalankan container

```
docker compose up -d
```

4. Akses WordPress di browser

```
http://localhost:8000
```

---

## Verifikasi

### Cek container

```
docker ps
```

Pastikan muncul:

* docker-wordpress-1
* docker-mysql-1
* docker-redis-1

### Test Redis

```
docker exec -it docker-redis-1 redis-cli ping
```

Output:

```
PONG
```

---

## Screenshot

### WordPress Installation

![install](screenshots/wordpress-install.jpeg)

### WordPress Dashboard

![dashboard](screenshots/wordpress-dashboard.jpeg)

### Docker Containers

![dockerps](screenshots/docker-ps.jpeg)

### Redis Ping

![redis](screenshots/redis-ping.jpeg)

---

## Jawaban Pertanyaan

### Kenapa perlu volume untuk MySQL?

Volume digunakan agar data database tetap tersimpan walaupun container dihentikan atau dihapus.

### Apa fungsi depends_on?

Untuk mengatur urutan startup container agar service yang dibutuhkan dijalankan lebih dulu.

### Bagaimana cara WordPress connect ke MySQL?

WordPress menggunakan `WORDPRESS_DB_HOST` dengan nilai `mysql:3306` untuk terhubung ke database.

### Apa keuntungan Redis untuk WordPress?

Redis berfungsi sebagai cache sehingga mempercepat akses data dan mengurangi beban database.

---
