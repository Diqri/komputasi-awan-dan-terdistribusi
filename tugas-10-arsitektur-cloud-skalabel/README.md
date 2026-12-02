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

Pengujian dilakukan menggunakan `load_test.py` dengan mengirimkan **300 request konkuren** menggunakan 30 worker threads ke Load Balancer Nginx (`http://localhost:8080/`)

Berdasarkan hasil pengujian, Nginx berhasil mendistribusikan request ke seluruh instance backend menggunakan metode *Round Robin*. Hal ini terlihat dari jumlah request yang diterima masing-masing instance dengan pembagian yang merata dan tidak ada request yang gagal

| Skenario Horizontal | Jumlah Instance | Distribusi Request per Instance | Total Waktu Eksekusi | Rata-rata Latensi | Latensi Maksimum |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **Baseline (3 Instance)** | 3 (`app1`–`app3`) | `app1`: 100 (33.3%)<br>`app2`: 100 (33.3%)<br>`app3`: 100 (33.3%) | 6.41 detik | 535.80 ms | 4424.37 ms |
| **Scale-Up (4 Instance)** | 4 (`app1`–`app4`) | `app1`: 75 (25.0%)<br>`app2`: 75 (25.0%)<br>`app3`: 75 (25.0%)<br>`app4`: 75 (25.0%) | 1.82 detik | 149.87 ms | 266.20 ms |

Pada konfigurasi 3 instance, setiap backend menerima 100 request atau sekitar 33.3% dari total request. Setelah ditambahkan satu instance menjadi 4 backend, setiap instance menerima 75 request atau sekitar 25%

Hasil tersebut menunjukkan bahwa penambahan instance membuat beban kerja terbagi lebih merata sehingga tidak hanya bergantung pada tiga backend sebelumnya. Waktu penyelesaian pengujian juga turun dari 6.41 detik menjadi 1.82 detik atau sekitar 71.6%. Rata-rata latensi ikut turun dari 535.80 ms menjadi 149.87 ms

Dengan demikian, penambahan instance memberikan peningkatan performa pada pengujian yang dilakukan, terutama karena request dapat diproses oleh lebih banyak backend secara bersamaan

---

### 2. Perbandingan Horizontal Scaling vs Vertical Scaling

Berikut merupakan perbandingan hasil pengujian antara Horizontal Scaling menggunakan beberapa instance dan Vertical Scaling menggunakan satu instance dengan resource lebih besar

| Metrik Pengujian | Horizontal (3 Instance) | Horizontal (4 Instance) | Vertical (1 Instance Besar: `app-vertical`) |
| :--- | :---: | :---: | :---: |
| **Total Request / Gagal** | 300 / 0 | 300 / 0 | 300 / 0 |
| **Total Waktu** | 6.41 detik | **1.82 detik** | 3.55 detik |
| **Rata-rata Latensi** | 535.80 ms | **149.87 ms** | 298.55 ms |
| **Latensi Maksimum** | 4424.37 ms | **266.20 ms** | 1615.41 ms |
| **Distribusi Trafik** | Merata (33.3% per instance) | Merata (25.0% per instance) | Terpusat 100% pada satu instance |

**Kesimpulan untuk Kasus Thundering Herd (TicketGo)**

Berdasarkan hasil pengujian, Horizontal Scaling dengan 4 instance memberikan performa terbaik dibandingkan konfigurasi lainnya. Hal ini terlihat dari waktu penyelesaian yang lebih singkat serta rata-rata dan latensi maksimum yang lebih rendah

Ada beberapa alasan mengapa Horizontal Scaling lebih sesuai untuk menghadapi lonjakan trafik seperti pada kasus TicketGo

1. **Pembagian Beban dan Performa**

   Pada Vertical Scaling, seluruh 300 request ditangani oleh satu instance aplikasi. Meskipun aplikasi menggunakan `ThreadingHTTPServer` yang memungkinkan beberapa request diproses secara konkuren, seluruh beban tetap bergantung pada resource satu backend

   Hal tersebut terlihat dari waktu penyelesaian 3.55 detik dan rata-rata latensi 298.55 ms. Sementara itu, Horizontal Scaling dengan 4 instance membagi request ke beberapa backend sehingga pemrosesan dapat berlangsung secara paralel. Hasilnya, waktu penyelesaian turun menjadi 1.82 detik dengan rata-rata latensi 149.87 ms

2. **Mengurangi Risiko Single Point of Failure**

   Pada Vertical Scaling, seluruh layanan bergantung pada satu instance aplikasi. Jika instance tersebut mengalami gangguan atau berhenti, layanan tidak memiliki backend lain untuk menangani request

   Sementara itu, pada Horizontal Scaling, masih terdapat instance lain yang dapat menangani request ketika salah satu backend mengalami gangguan, selama Load Balancer dikonfigurasi untuk menangani kegagalan backend dengan benar

3. **Kemudahan Pengembangan Kapasitas**

   Vertical Scaling memiliki keterbatasan karena peningkatan kapasitas bergantung pada kemampuan resource satu mesin, seperti CPU dan RAM. Jika kebutuhan meningkat, spesifikasi mesin harus ditingkatkan lagi

   Berbeda dengan Horizontal Scaling yang memungkinkan penambahan instance sesuai kebutuhan. Dengan begitu, beban dapat dibagi ke lebih banyak backend ketika jumlah pengguna meningkat

Berdasarkan hasil tersebut, Horizontal Scaling dengan 4 instance menjadi pilihan yang lebih baik pada simulasi ini karena mampu membagi beban secara merata dan menghasilkan waktu respons yang lebih rendah dibandingkan Vertical Scaling

---

### 3. Keterbatasan Simulasi vs Auto-Scaling Cloud Nyata

Simulasi menggunakan Docker Compose ini masih memiliki beberapa keterbatasan jika dibandingkan dengan layanan *auto-scaling* pada cloud sungguhan seperti AWS Auto Scaling Group atau Kubernetes HPA

- **Penambahan Instance Secara Manual**

  Dalam simulasi ini, penambahan kapasitas dari 3 menjadi 4 instance dilakukan secara manual dengan mengubah file `docker-compose.yml` dan `nginx.conf`, kemudian menjalankan ulang layanan

  Pada layanan cloud sebenarnya, proses penambahan kapasitas atau *scale-out* dan pengurangan kapasitas atau *scale-in* dapat dilakukan secara otomatis berdasarkan kondisi beban sistem tanpa perlu campur tangan manusia

- **Service Discovery Masih Statis**

  Konfigurasi `upstream` pada Nginx masih ditulis secara langsung atau *hardcoded*. Artinya, ketika ada instance baru yang ditambahkan atau instance lama yang mati, konfigurasi Load Balancer perlu diperbarui agar dapat mengenali perubahan tersebut

- **Skala Pengujian Masih Terbatas**

  Pengujian hanya menggunakan 300 request dengan 30 worker threads pada lingkungan lokal menggunakan Docker Compose. Oleh karena itu, hasil eksperimen belum dapat menggambarkan kemampuan sistem dalam menangani 1 juta pengguna dalam 1 menit seperti skenario TicketGo

  Pengujian ini lebih berfokus untuk membuktikan distribusi beban dan membandingkan performa antararsitektur dalam lingkungan simulasi

**Komponen yang Dibutuhkan untuk Otomatisasi**

Agar proses penambahan dan pengurangan instance dapat berjalan otomatis seperti pada layanan cloud, dibutuhkan beberapa komponen berikut

1. **Metric Collector & Monitoring (Prometheus / AWS CloudWatch)**

   Komponen ini bertugas mengumpulkan informasi kondisi sistem secara berkala, seperti penggunaan CPU, RAM, jumlah koneksi aktif, dan jumlah request per second (RPS). Data tersebut digunakan sebagai dasar untuk menentukan apakah kapasitas aplikasi perlu ditambah atau dikurangi

2. **Auto-Scaler / Orchestrator (Kubernetes HPA / AWS Auto Scaling Group)**

   Komponen ini bertugas mengambil keputusan berdasarkan metrik yang dikumpulkan. Sebagai contoh, ketika penggunaan CPU rata-rata melebihi 70% selama periode tertentu, sistem dapat secara otomatis menambahkan instance baru untuk membantu menangani beban

3. **Health Check & Dynamic Service Discovery**

   Komponen ini bertugas memeriksa kondisi setiap instance secara berkala melalui endpoint kesehatan seperti `/health`. Jika terdapat instance yang mengalami gangguan, Load Balancer dapat mengeluarkannya dari daftar backend aktif. Instance baru yang sudah siap juga perlu didaftarkan secara otomatis agar dapat menerima request

Dengan adanya komponen tersebut, proses yang sebelumnya dilakukan secara manual dapat dikembangkan menjadi sistem otomatis yang mampu menyesuaikan kapasitas berdasarkan kebutuhan trafik. Hal ini penting untuk menghadapi lonjakan pengguna seperti yang terjadi pada TicketGo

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
