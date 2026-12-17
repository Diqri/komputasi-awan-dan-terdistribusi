# Tugas 10 (Pekan 10) — Arsitektur Cloud yang Skalabel

**Materi terkait:** Workload Distribution, Resource Pooling, Dynamic/Horizontal/Vertical Scalability, Load Balancing.

## Studi Kasus

Situs web tiket konser "TicketGo" **mogok total** karena tidak mampu menangani lonjakan **1 juta pengguna dalam 1 menit** saat penjualan tiket dibuka (fenomena *thundering herd*). Server tunggal mereka kehabisan koneksi dan CPU 100% dalam hitungan detik.

## Tugas Kelompok

Simulasikan (di laptop, memakai Docker Compose) sebuah arsitektur dengan **Load Balancer** di depan **beberapa instance aplikasi identik**, lalu buktikan dengan load test sederhana bahwa distribusi beban benar-benar terjadi.

### Yang Sudah Disediakan

- `app/app.py` — skeleton server HTTP super sederhana yang mengembalikan ID instance-nya sendiri (supaya kalian bisa melihat request mana ditangani instance mana).
- `nginx/nginx.conf` — skeleton konfigurasi Nginx sebagai Load Balancer, dengan 3 backend (`app1`, `app2`, `app3`).
- `docker-compose.yml` — skeleton yang menjalankan 3 instance `app` + 1 `nginx` sebagai LB.
- `load_test.py` — skeleton script pengirim request konkuren untuk menguji distribusi beban.

### Langkah Kerja

1. Lengkapi `# TODO` di `app/app.py` (kembalikan `INSTANCE_ID` dari environment variable di response).
2. Lengkapi `# TODO` di `nginx/nginx.conf` (buat `upstream` block berisi 3 backend, gunakan di `proxy_pass`).
3. Jalankan:
   ```bash
   docker compose up --build
   ```
4. Lengkapi `load_test.py` untuk mengirim **N request konkuren** (mis. 300 request, 30 thread) ke `http://localhost:8080/`, lalu hitung berapa kali masing-masing instance (`app1`/`app2`/`app3`) menangani request — buktikan beban **terdistribusi**, bukan selalu ke satu instance saja.
5. **Simulasikan scale-up manual**: tambah 1 instance lagi (`app4`) di `docker-compose.yml` + `nginx.conf`, restart, ulangi load test, bandingkan distribusi beban.
6. **Simulasikan Vertical Scaling** untuk perbandingan: jalankan **1 instance saja** tapi beri batas resource lebih besar (`docker run --cpus=2 --memory=1g ...` atau field `deploy.resources` di compose), lakukan load test yang sama, catat latensi/kegagalan dibanding skenario horizontal 3 instance.

## Analisis yang Wajib Ditulis di `README.md`

1. Bukti distribusi beban (angka request per instance) dari load test horizontal.
2. Perbandingan hasil **Horizontal Scaling (3-4 instance kecil)** vs **Vertical Scaling (1 instance besar)** — mana yang lebih tangguh untuk skenario *thundering herd* seperti TicketGo, dan kenapa.
3. Jelaskan **keterbatasan simulasi ini** dibanding *auto-scaling* cloud sungguhan (mis. AWS Auto Scaling Group): di sini kalian menambah instance **manual**, sedangkan cloud asli menambah/mengurangi instance **otomatis berdasarkan metrik** (CPU, jumlah request) tanpa campur tangan manusia. Jelaskan komponen apa yang dibutuhkan agar proses manual kalian bisa jadi otomatis (mis. metric collector + auto-scaler + health check).

## Analisis Eksperimen

### 1. Bukti Distribusi Beban (Load Test Horizontal)

Pengujian dilakukan menggunakan `load_test.py` dengan 300 request dan 30 worker threads melalui Load Balancer Nginx

| Skenario | Distribusi Request | Total Waktu | Rata-rata Latensi | Latensi Maksimum |
| :--- | :--- | :---: | :---: | :---: |
| **3 Instance** | app1: 100, app2: 100, app3: 100 | 6.41 detik | 535.80 ms | 4424.37 ms |
| **4 Instance** | app1: 75, app2: 75, app3: 75, app4: 75 | 1.82 detik | 149.87 ms | 266.20 ms |

Hasil pengujian menunjukkan bahwa Nginx berhasil membagi request secara merata menggunakan metode *Round Robin*. Setelah ditambahkan menjadi 4 instance, waktu pengujian turun dari 6.41 detik menjadi 1.82 detik atau sekitar 71.6%

### 2. Perbandingan Horizontal Scaling dan Vertical Scaling

| Metrik | Horizontal 3 | Horizontal 4 | Vertical 1 |
| :--- | :---: | :---: | :---: |
| Request Berhasil/Gagal | 300/0 | 300/0 | 300/0 |
| Total Waktu | 6.41 detik | **1.82 detik** | 3.55 detik |
| Rata-rata Latensi | 535.80 ms | **149.87 ms** | 298.55 ms |
| Latensi Maksimum | 4424.37 ms | **266.20 ms** | 1615.41 ms |

Berdasarkan hasil pengujian, Horizontal Scaling dengan 4 instance memiliki performa terbaik. Request dibagi ke beberapa backend sehingga dapat diproses secara paralel

Pada Vertical Scaling, seluruh request bergantung pada satu instance meskipun resource CPU dan RAM lebih besar. Jika instance tersebut mengalami gangguan, layanan juga berisiko berhenti. Sementara itu, Horizontal Scaling memiliki beberapa backend sehingga risiko kegagalan satu instance dapat dikurangi

Dengan demikian, Horizontal Scaling lebih sesuai untuk menghadapi lonjakan trafik seperti kasus TicketGo berdasarkan hasil simulasi ini

### 3. Keterbatasan Simulasi dan Auto-Scaling Cloud

Simulasi Docker Compose masih memiliki beberapa keterbatasan, yaitu

- Penambahan instance masih dilakukan secara manual dengan mengubah `docker-compose.yml` dan `nginx.conf`
- Konfigurasi Nginx masih statis sehingga perubahan jumlah instance perlu diperbarui secara manual
- Pengujian hanya menggunakan 300 request di lingkungan lokal, sehingga belum menggambarkan kondisi 1 juta pengguna dalam 1 menit

Agar proses tersebut berjalan otomatis seperti layanan cloud, dibutuhkan beberapa komponen

1. **Metric Collector:** Mengumpulkan metrik seperti penggunaan CPU, RAM, dan jumlah request menggunakan Prometheus atau AWS CloudWatch
2. **Auto-Scaler:** Menambah atau mengurangi instance secara otomatis berdasarkan metrik yang telah ditentukan, misalnya menggunakan AWS Auto Scaling Group atau Kubernetes HPA
3. **Health Check dan Service Discovery:** Memeriksa kondisi instance serta mendaftarkan atau mengeluarkan backend dari Load Balancer sesuai kondisinya

Dengan komponen tersebut, kapasitas aplikasi dapat menyesuaikan kebutuhan trafik secara otomatis tanpa harus menambah instance secara manual

## Struktur Submission

```
tugas-10-arsitektur-cloud-skalabel/
├── README.md
├── JURNAL.md
├── docker-compose.yml
├── app/
│   └── app.py
├── nginx/
│   └── nginx.conf
├── load_test.py
└── bukti/          # Output load test (horizontal vs vertical), screenshot docker compose ps
```

## Rubrik Penilaian (Tugas 10)

| Komponen | Bobot | Kriteria |
|---|---|---|
| LB & multi-instance berjalan | 30% | Nginx berhasil mendistribusikan request ke ≥3 instance berbeda |
| Load test & bukti distribusi | 25% | Angka konkret request per instance, bukan klaim tanpa data |
| Analisis Horizontal vs Vertical | 25% | Perbandingan berbasis hasil eksperimen sendiri, bukan teori generik |
| Analisis keterbatasan vs auto-scaling nyata | 10% | Paham perbedaan simulasi manual vs mekanisme otomatis di cloud asli |
| Proses & kontribusi kelompok | 10% | `JURNAL.md`, commit history |

## Batasan Penggunaan AI (Level 2)

Kebijakan **Level 2 (AI Assisted Idea Generation & Structuring)** berlaku — lihat [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Boleh bertanya konsep umum load balancing ke AI; **tidak boleh** meminta AI menuliskan isi `# TODO` di `app/app.py`, `nginx/nginx.conf`, atau `load_test.py`. Catat pemakaian AI di "Log Penggunaan AI" pada `JURNAL.md`.

- `JURNAL.md` wajib mencatat apa yang terjadi jika satu instance `app` dimatikan saat load test berjalan (jalankan skenario ini dan catat hasilnya, jangan cuma diklaim tanpa data).
