# Tugas 11 (Pekan 11) — Implementasi IaaS

**Materi terkait:** Infrastructure as a Service (IaaS).

## Studi Kasus

Sebuah perusahaan butuh **server Linux kustom** untuk menjalankan script otomasi internal (mis. backup rutin, pembersihan log, health check) dengan **biaya minimal**.

## Kenapa Docker, Bukan AWS/Azure Free Tier?

Materi IaaS biasanya diajarkan dengan provisioning VM sungguhan di AWS EC2/Azure Free Tier. Di kelas ini, kita **sengaja mengganti dengan Docker container** sebagai simulasi VM, supaya:
- Tidak ada risiko tidak sengaja kena biaya (VM cloud tetap bisa menagih walau "free tier" jika lupa dimatikan, kena data transfer, dsb).
- Tidak perlu kartu kredit/verifikasi identitas untuk daftar akun cloud.
- Semua bisa dikerjakan offline di laptop, kapan saja, tanpa kuota internet besar.

**Konsekuensi yang harus kalian sadari dan analisis** (bagian penting dari penilaian tugas ini): container Docker **bukan virtualisasi penuh** seperti VM sungguhan — container berbagi kernel dengan host, sedangkan VM (baik on-premise via VirtualBox maupun di cloud) punya kernel sendiri yang terisolasi penuh lewat hypervisor. Ini akan kalian bahas di bagian analisis.

## Tugas Kelompok

1. Buat `Dockerfile` yang mensimulasikan "VM Linux kustom" — mulai dari base image OS penuh (bukan `-slim`/`-alpine`), lalu install tools yang dibutuhkan skrip otomasi kalian (mis. `cron`, `rsync`, `curl`).
2. Tulis `provision.sh` — script Bash otomasi **perusahaan** yang benar-benar berguna, pilih salah satu skenario (atau buat versi kalian sendiri, jelaskan di README):
   - **Backup otomatis**: mem-backup sebuah folder ke folder lain terjadwal (pakai `cron`).
   - **Log rotation & cleanup**: menghapus/mengompres log lebih dari N hari.
   - **Health check**: mengecek periodik apakah sebuah service (mis. port tertentu) masih hidup, dan mencatat ke file log jika mati.
3. `Dockerfile` harus meng-copy `provision.sh` ke dalam image dan menjalankannya sebagai bagian dari startup container (simulasi: begitu "VM" menyala, otomasi langsung aktif — seperti *user data script* di EC2).
4. Buktikan otomasi benar-benar berjalan di dalam container (mis. tunjukkan file backup baru muncul, atau log rotation terjadi, atau health check mendeteksi service mati) — screenshot/log di `bukti/`.

## Cara Menjalankan

```bash
docker build -t foodgo-custom-vm .
docker run --rm -it foodgo-custom-vm
```

## Analisis yang Wajib Ditulis di `README.md`

1. Jelaskan mengapa skenario ini termasuk **IaaS** (bukan PaaS/SaaS) — kaitkan dengan siapa yang bertanggung jawab mengelola apa (OS, runtime, aplikasi) di model IaaS.
2. Jelaskan **perbedaan Docker container vs VM sungguhan** (isolasi kernel, overhead, use case mana yang lebih cocok untuk container vs VM) — dan kapan simulasi Docker ini **tidak cukup** merepresentasikan IaaS asli (mis. jika perusahaan butuh kernel Linux custom atau OS berbeda dari host).
3. Estimasi kasar: jika ini benar-benar di-deploy ke VM cloud (mis. AWS EC2 t2.micro Free Tier), instance seperti apa yang dibutuhkan dan berapa biayanya jika keluar dari batas free tier?

## Analisis Implementasi IaaS

### 1. Mengapa Skenario Ini Termasuk IaaS (Bukan PaaS/SaaS)

Pada kasus FoodGo ini, perusahaan membutuhkan server Linux yang bisa dikustomisasi sendiri untuk menjalankan script backup otomatis (`provision.sh`) memakai `cron` dan `rsync`. Skenario ini masuk ke kategori **Infrastructure as a Service (IaaS)** karena penyedia infrastruktur hanya menyiapkan fondasi komputasi, jaringan, dan penyimpanan dasar, sementara sisanya diatur sendiri oleh tim internal perusahaan

Pembagian tanggung jawab pada model IaaS untuk studi kasus ini:
- **Dikelola penyedia infrastruktur:** Perangkat keras fisik, jaringan dasar, dan lapisan virtualisasi
- **Dikelola perusahaan (tim kita):** Sistem operasi (`Ubuntu 22.04`), instalasi paket pendukung (`cron`, `rsync`), pengaturan direktori data (`/data/foodgo/transaksi` dan `/data/foodgo/backup`), hingga logika script otomasi itu sendiri

Model ini jelas berbeda dengan **PaaS** maupun **SaaS**:
- **Bukan PaaS:** Kalau memakai PaaS, kita tinggal fokus menulis dan mengunggah kode aplikasi tanpa pusing mengurus sistem operasi, konfigurasi service latar belakang seperti `cron`, atau tata letak folder server
- **Bukan SaaS:** Kalau memakai SaaS, kita tinggal memakai aplikasi jadi yang sudah disediakan vendor, sehingga tidak ada ruang untuk merakit server Linux kustom dan menulis script otomasi internal sesuai alur kerja FoodGo

### 2. Perbedaan Docker Container vs VM Sungguhan

Meskipun Docker di tugas ini dipakai untuk meniru pengalaman menyiapkan VM baru (termasuk menjalankan `provision.sh` saat pertama menyala layaknya *user data* di cloud), cara kerja keduanya tetap berbeda:

- **Isolasi Kernel:** Container Docker tidak membawa kernel sendiri, melainkan berbagi kernel dengan sistem operasi host menggunakan fitur *namespaces* dan *cgroups*. Sebaliknya, VM sungguhan punya sistem operasi dan kernel sendiri yang terisolasi penuh lewat hypervisor
- **Overhead dan Kecepatan:** Karena berbagi kernel, container jauh lebih ringan dan bisa menyala hanya dalam hitungan detik. VM punya overhead lebih besar karena harus melakukan proses boot sistem operasi penuh dari awal
- **Kecocokan Penggunaan (*Use Case*):** Container lebih pas dipakai untuk menjalankan aplikasi modern, microservice, CI/CD, atau script otomasi ringan yang butuh portabilitas tinggi. Sementara itu, VM lebih cocok saat butuh isolasi keamanan yang sangat ketat antar-pengguna, sistem operasi yang berbeda dari mesin induk, atau kontrol penuh atas sistem

**Kapan simulasi Docker ini tidak cukup mewakili IaaS asli?**
Simulasi memakai container tidak lagi memadai apabila perusahaan membutuhkan:
1. Modifikasi parameter atau modul kernel Linux tertentu yang tidak diizinkan pada host
2. Sistem operasi tamu yang benar-benar berbeda dari OS mesin induk
3. Simulasi siklus hidup VM secara penuh beserta isolasi tingkat hypervisor, seperti pengaturan firewall tingkat jaringan cloud (VPC/Security Group) atau manajemen volume disk terpisah
4. Pengujian performa I/O disk, batas kredit CPU, dan latensi jaringan yang sama persis dengan kondisi server cloud produksi

### 3. Estimasi Kebutuhan Instance dan Biaya di Cloud (AWS EC2)

Jika script otomasi backup FoodGo ini benar-benar dipindahkan ke layanan cloud seperti AWS EC2, beban kerjanya tergolong ringan karena hanya menjalankan service `cron` dan menyalin file dengan `rsync`. Oleh karena itu, spesifikasi instance kelas pemula sudah sangat mencukupi:

- **Spesifikasi Instance:** Tipe **`t2.micro`** (1 vCPU, 1 GiB RAM) atau generasi penerusnya **`t3.micro`** (2 vCPU, 1 GiB RAM) dengan sistem operasi Ubuntu Server LTS
- **Estimasi Biaya di Luar Free Tier:** Apabila masa Free Tier habis atau akun sudah tidak memiliki kredit gratis, tarif *On-Demand* Linux (mengacu pada region `us-east-1`) berada di kisaran **$0,0116 per jam** untuk `t2.micro` (sekitar **$8,47 per bulan** jika menyala penuh 730 jam) atau **$0,0104 per jam** untuk `t3.micro` (sekitar **$7,59 per bulan** untuk 730 jam)
- **Potensi Biaya Tambahan:** Selain biaya sewa instance per jam, tagihan di dunia nyata juga bisa bertambah dari penggunaan penyimpanan **EBS** untuk menampung folder backup, penggunaan alamat **IPv4 publik**, biaya **transfer data keluar (*data egress*)** jika file backup dikirim keluar cloud, serta biaya tambahan apabila pemakaian CPU melampaui batas kredit dasar

## Struktur Submission

```
tugas-11-implementasi-iaas/
├── README.md      # Analisis IaaS + perbedaan Docker vs VM
├── JURNAL.md
├── Dockerfile
├── provision.sh
└── bukti/          # Bukti otomasi berjalan (log, screenshot)
```

## Rubrik Penilaian (Tugas 11)

| Komponen | Bobot | Kriteria |
|---|---|---|
| `Dockerfile` valid & ter-build | 20% | Image berhasil dibangun dari base OS penuh |
| Script otomasi benar-benar berfungsi | 35% | Bukti nyata (log/screenshot) otomasi berjalan sesuai skenario dipilih |
| Analisis IaaS & keterbatasan simulasi Docker | 30% | Paham perbedaan container vs VM, bukan sekadar definisi |
| Proses & kontribusi kelompok | 15% | `JURNAL.md`, commit history |

## Batasan Penggunaan AI (Level 2)

Kebijakan **Level 2 (AI Assisted Idea Generation & Structuring)** berlaku — lihat [`../RUBRIK-UMUM.md`](../RUBRIK-UMUM.md). Boleh bertanya opsi skenario otomasi apa saja yang umum dipakai; **tidak boleh** meminta AI menuliskan isi `provision.sh` atau `Dockerfile` secara lengkap. Catat pemakaian AI di "Log Penggunaan AI" pada `JURNAL.md`.

- `JURNAL.md` wajib menjelaskan fungsi tiap bagian `provision.sh` yang kalian tulis, termasuk apa yang terjadi jika salah satu baris dihapus (coba sendiri dan catat hasilnya).
