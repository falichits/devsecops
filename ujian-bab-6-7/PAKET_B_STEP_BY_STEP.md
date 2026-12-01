# PANDUAN STEP-BY-STEP LENGKAP — PAKET B (UJIAN PRAKTIK DEVSECOPS)

**Cakupan Paket B (5 Soal • ±25 Menit):**
* **Bab 6 (Centralized Logging):** Soal **2** (Verifikasi Record & JSONB) & Soal **6** (Monitoring Collector)
* **Bab 7 (Monitoring Resource):** Soal **11** (Arsitektur & Exposure Stack) & Soal **16** (Load Test & Denominator CPU)
* **Studi Kasus Portal PMB:** Soal **22** (Failure Injection Mode `timeout`)

---

## Peta Alur Eksekusi Paket B (Urut dari Awal Sampai Selesai)

```text
[TAHAP 0] Netralkan semua container lama (bab-8 & bab-7 dimatikan agar 0 konflik port)
    │
    ▼
[TAHAP 1] Masuk folder bab-6 ──► docker compose up -d ──► Demo SOAL 2 & SOAL 6
    │
    ▼
[TRANSISI 1] Matikan bab-6 (docker compose down) ──► Masuk folder bab-7 ──► docker compose up -d
    │
    ▼
[TAHAP 2] Di folder bab-7 ──► Demo SOAL 11 & SOAL 16 (Load Test 2 menit)
    │
    ▼
[TRANSISI 2] Matikan bab-7 (docker compose down) ──► Kembali ke bab-6 ──► docker compose up -d
    │
    ▼
[TAHAP 3] Di folder bab-6 ──► Demo SOAL 22 (Portal PMB Mode Timeout & Investigasi Log)
    │
    ▼
[TAHAP 4] Reset mode insiden ke none & cleanup (docker compose down)
```

> **Catatan Terminal:** Semua perintah di bawah dirancang untuk **Command Prompt (CMD)** di Windows dan sudah diverifikasi langsung pada lingkungan lab Anda. Jika memakai **PowerShell**, cukup tambahkan tanda `& ` di depan path `"C:\Program Files\Git\bin\bash.exe"`.

---

# TAHAP 0: Persiapan & Netralisasi Lingkungan (Sebelum Mulai Ujian)

Sebelum demonstrasi dimulai, matikan stack lain yang mungkin masih menyala (terutama `bab-8` yang memakai port `5000` dan `bab-7` yang memakai port `5432`) agar tidak terjadi error `port is already allocated`.

```cmd
:: 1. Matikan Bab 8 (jika sedang menyala, agar port 5000 bebas untuk Bab 7 nanti)
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-8"
docker compose down

:: 2. Matikan Bab 7 (agar bersih sebelum mulai dari Bab 6)
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-7"
docker compose --profile load down

:: 3. Matikan Bab 6 (jika sebelumnya sempat menyala, agar mulai benar-benar bersih)
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-6"
docker compose down

:: 4. Pastikan tidak ada container yang masih berjalan
docker ps
```

---

# TAHAP 1: BAB 6 — CENTRALIZED LOGGING (SOAL 2 & SOAL 6)

### Langkah Awal: Masuk Folder `bab-6` & Nyalakan Stack

```cmd
:: 1. Pindah ke direktori Bab 6
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-6"

:: 2. Nyalakan seluruh service Bab 6 di background
docker compose up -d

:: 3. Tunggu ±10-15 detik, lalu pastikan semua container Up / healthy
docker compose ps
```

**Pastikan 6 container ini tampil aktif:** `pmb-lab-app-db-1 (healthy)`, `pmb-lab-log-db-1 (healthy)`, `pmb-lab-fluent-bit-1`, `pmb-lab-auth-service-1 (healthy)`, `pmb-lab-registration-api-1 (healthy)`, dan `pmb-lab-verification-worker-1`.

---

## SOAL 2: Verifikasi Record dan JSONB

### 💻 Langkah Demonstrasi (Jalankan Berurutan)

```cmd
:: Langkah 2.1 — Jalankan query distribusi jumlah log per tag
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT tag, count(*) AS total_event FROM logs.fluentbit GROUP BY tag ORDER BY total_event DESC, tag;"

:: Langkah 2.2 — Buktikan tipe data kolom 'data' adalah JSONB
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT pg_typeof(data), count(*) FROM logs.fluentbit GROUP BY pg_typeof(data);"

:: Langkah 2.3 — Tunjukkan struktur 1 record JSONB secara rapi (letak container_name, source, dan log)
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT tag, time, jsonb_pretty(data) FROM logs.fluentbit WHERE tag LIKE 'pmb.%' ORDER BY time DESC LIMIT 1;"

:: Langkah 2.4 (Bonus — contoh record JSON aplikasi yang memuat severity & request_id)
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT tag, time, jsonb_pretty(data) FROM logs.fluentbit WHERE left(ltrim(data->>'log'), 1) = '{' ORDER BY time DESC LIMIT 1;"

:: Langkah 2.5 (Bonus sesuai bab-06-cs.md — cek view logs.recent_logs)
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT * FROM logs.recent_logs LIMIT 5;"
```

### 👁️ Yang Ditunjukkan ke Penguji
1. Output `Langkah 2.1` menampilkan distribusi log dari ketiga service (`pmb.pmb-lab-registration-api-1`, `pmb.pmb-lab-auth-service-1`, `pmb.pmb-lab-verification-worker-1`).
2. Output `Langkah 2.2` menampilkan **`pg_typeof = jsonb`** dengan jumlah total seluruh baris log.
3. Output `Langkah 2.3` memperlihatkan isi objek JSONB:
   * `container_name` dan `source` (`stdout` / `stderr`) disimpan sebagai **key di root JSONB** (`data->>'container_name'`, `data->>'source'`) yang ditambahkan otomatis oleh Docker fluentd logging driver.
   * **Isi log aplikasi** disimpan di dalam key **`data->>'log'`** (berupa string JSON terstruktur dari aplikasi, seperti `service`, `severity`, `event`, `request_id`).

### 🗣️ Penjelasan Ringkas (Kata-kata Anda)
> "Seluruh record dari Fluent Bit masuk ke tabel `logs.fluentbit` dengan kolom `tag`, `time`, dan `data` bertipe **JSONB** (*Binary JSON*). Metadata runtime Docker seperti `container_name`, `container_id`, dan `source` disimpan langsung pada root JSONB, sedangkan isi pesan yang dicetak aplikasi ke `stdout`/`stderr` tersimpan pada field `log` (`data->>'log'`). Format JSONB dipilih agar skema log tetap fleksibel lintas service namun tetap dapat diindeks cepat menggunakan GIN index."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Bagaimana membuat `severity` bisa di-query sebagai field tersendiri?*
* **Jawaban:** Ada 3 cara (dari tingkat query hingga skema tabel):
  1. **Ekstraksi di Query / View:** Mem-parsing string JSON `log` menjadi JSONB lalu mengekstrak field-nya: `((data->>'log')::jsonb)->>'severity'` (atau bila sudah di-parse Fluent Bit menjadi top-level: `data->>'severity'`).
  2. **Di Pipeline Fluent Bit:** Menambahkan `[PARSER]` berformat `json` dan `[FILTER] parser` dengan `Key_Name log` serta `Reserve_Data On`, sehingga atribut `severity` langsung naik ke level root kolom `data`.
  3. **Generated Column + B-Tree Index di PostgreSQL (Paling Optimal untuk Query Berulang):**
     ```sql
     ALTER TABLE logs.fluentbit
       ADD COLUMN severity TEXT GENERATED ALWAYS AS (
         CASE WHEN left(ltrim(data->>'log'), 1) = '{'
              THEN ((data->>'log')::jsonb)->>'severity'
              ELSE data->>'severity' END
       ) STORED;
     CREATE INDEX idx_fb_severity ON logs.fluentbit(severity);
     ```

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Apa bedanya tipe data `JSON` dan `JSONB` di PostgreSQL?**
   * `JSON` menyimpan teks mentah apa adanya (insert cepat, tapi query lambat karena harus parsing ulang setiap dibaca dan tidak mendukung indeks GIN penuh). `JSONB` mem-parsing ke format biner terstruktur saat insert, mendukung indeks **GIN**, dan query jauh lebih cepat.
2. **Apa perbedaan operator `->` dan `->>` pada PostgreSQL?**
   * `->` mengembalikan nilai bertipe objek/elemen **JSON/JSONB**, sedangkan `->>` langsung mengekstraknya sebagai **TEXT** biasa agar bisa dibandingkan dengan `=`, `IN`, atau `ILIKE`.
3. **Kenapa perlu indeks GIN pada kolom `data` (`USING GIN(data)`)?**
   * Agar pencarian isi payload JSONB (misal operator containment `@>` atau keberadaan key `?`) tidak melakukan *Sequential Scan* ke seluruh tabel saat jumlah log sudah jutaan baris.

---

## SOAL 6: Monitoring Collector (Fluent Bit)

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-6`)

```cmd
:: Langkah 6.1 — Cek status kesehatan (health) HTTP server internal Fluent Bit
curl.exe -fsS http://127.0.0.1:2020/api/v1/health

:: Langkah 6.2 — Ambil metrik internal pipeline Fluent Bit (input & output)
curl.exe -fsS http://127.0.0.1:2020/api/v1/metrics
```

*(Opsional jika ingin tampilan JSON metrik lebih rapi dibaca di PowerShell):*
```powershell
(Invoke-RestMethod http://127.0.0.1:2020/api/v1/metrics) | ConvertTo-Json -Depth 5
```

### 👁️ Yang Ditunjukkan ke Penguji
1. Endpoint `/api/v1/health` merespons **HTTP `200 OK`** (sesuai kriteria PASS `bab-06-cs.md`: HTTP `2xx`, tanpa error dari `curl -fsS`) berupa JSON metadata versi `{"fluent-bit":{"version":"4.2.8",...}}`. *(Catatan: di `fluent-bit.conf` standar `bab-06-cs.md`, opsi `Health_Check On` tidak diaktifkan sehingga endpoint membalas info versi; jika `Health_Check On` + `HC_Errors_Count` diaktifkan, barulah membalas teks `ok`/`error`).*
2. Endpoint `/api/v1/metrics` mengembalikan objek JSON dengan blok utama:
   * **`input` (`forward.0` & `storage_backlog.1`):**
     * `forward.0.records` & `bytes`: total jumlah baris dan byte log yang berhasil masuk dari Docker logging driver via port `24224`.
     * `storage_backlog.1.records`: jumlah antrean backlog lama dari buffer disk `/var/log/flb-storage` yang sedang dikirim ulang (`0` = bersih).
   * **`output` (`pgsql.0` & `stdout.1`):**
     * `pgsql.0.proc_records` & `proc_bytes`: jumlah baris dan byte yang **sukses dikirim dan ditulis** ke PostgreSQL (`log-db`).
     * `errors`: jumlah kegagalan eksekusi output ke PostgreSQL.
     * `retries`: jumlah kali Fluent Bit menjadwalkan pengiriman ulang chunk.
     * `retried_records`: jumlah baris log yang sempat mengalami pengiriman ulang.
     * `retries_failed`: jumlah chunk yang gagal permanen setelah melampaui batas retry.
     * `dropped_records`: jumlah log yang **hilang/terbuang permanen** (di sistem sehat nilainya harus **`0`**).
     * `stdout.1`: jalur output kedua di `fluent-bit.conf` yang mencetak salinan JSON ke stdout container Fluent Bit untuk observasi praktikum.

### 🗣️ Penjelasan Ringkas (Kata-kata Anda)
> "Fluent Bit menyediakan HTTP monitoring server bawaan pada port `127.0.0.1:2020`. Dengan membandingkan `input.records` terhadap `output.proc_records`, kita bisa memverifikasi kelengkapan pengiriman secara *real-time*. Selama `dropped_records` dan `retries_failed` bernilai `0`, pipeline collector terbukti berjalan tanpa kehilangan data."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Health OK tetapi tabel tidak bertambah. Metric mana yang Anda lihat pertama kali?*
* **Jawaban:** Pertama bandingkan **`input.records`** dengan **`output.proc_records`**, lalu cek **`output.retries`**, **`output.errors`**, dan **`output.dropped_records`**:
  1. Jika **`input.records` tidak bertambah**: masalah ada di **sisi hulu** (container tidak menghasilkan log, Docker driver salah alamat/port `24224`, atau `Match` tidak cocok dengan tag).
  2. Jika **`input.records` bertambah, namun `proc_records` diam sementara `retries` / `errors` terus naik**: Fluent Bit sehat menerima input, tetapi **sisi hilir (PostgreSQL) bermasalah** (DB mati, kredensial/permission salah, tabel tidak ditemukan, atau jaringan `logging-net` terputus) dan log sedang tertahan di buffer.
  3. Jika **`dropped_records` naik**: chunk gagal menembus DB hingga batas `Retry_Limit` terlampaui atau buffer penuh.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Mengapa port `2020` hanya di-bind ke `127.0.0.1:2020:2020`?**
   * Agar endpoint metrik internal collector hanya dapat diakses secara lokal (prinsip *Least Exposure*) dan tidak membocorkan informasi operasional ke jaringan eksternal.
2. **Apakah metrik Fluent Bit ini bisa ditarik oleh Prometheus (Bab 7)?**
   * Bisa, Fluent Bit menyediakan endpoint format Prometheus native di `http://fluent-bit:2020/api/v1/metrics/prometheus`.

---

# TRANSISI 1: Matikan Bab 6 ──► Masuk & Nyalakan Bab 7

> ⚠️ **Setelah Soal 2 & Soal 6 selesai, matikan dulu seluruh container Bab 6**, baru pindah ke folder `bab-7` dan nyalakan stack Monitoring.

```cmd
:: 1. Pastikan sedang berada di folder bab-6, lalu MATIKAN seluruh container Bab 6
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-6"
docker compose down

:: 2. Cek sebentar bahwa container Bab 6 sudah bersih/mati
docker ps

:: 3. Pindah ke direktori Bab 7
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-7"

:: 4. Nyalakan seluruh service Bab 7 di background
docker compose up -d

:: 5. Tunggu ±10-15 detik, lalu pastikan seluruh 6 container Bab 7 berjalan normal
docker compose ps
```

**Pastikan 6 container ini tampil aktif:** `prometheus`, `grafana`, `node-exporter`, `cadvisor (healthy)`, `postgres-db (healthy)`, dan `flask-app`.

---

# TAHAP 2: BAB 7 — MONITORING RESOURCE (SOAL 11 & SOAL 16)

## SOAL 11: Arsitektur dan Exposure Stack

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-7`)

```cmd
:: Langkah 11.1 — Tampilkan seluruh service monitoring & pemetaan port-nya
docker compose ps

:: Langkah 11.2 — Periksa port yang sedang LISTENING di OS Host Windows
netstat -ano | findstr "LISTENING" | findstr "9090 3000 5000 8081 9100 5432"

:: Langkah 11.3 — Tunjukkan konfigurasi scrape target internal Prometheus
type prometheus\prometheus.yml
```
*(Catatan: Jika penguji meminta `ss -lntp`, itu adalah perintah Linux/WSL; pada Windows CMD/PowerShell padanannya adalah `netstat -ano | findstr "LISTENING"`).*

### 👁️ Yang Ditunjukkan ke Penguji
1. Pada `docker compose ps` & `netstat`:
   * **Hanya port antarmuka lokal** yang dipublikasikan ke host dengan binding `127.0.0.1` (**Prometheus `127.0.0.1:9090`**, **Grafana `127.0.0.1:3000`**, dan aplikasi uji **`127.0.0.1:5000`**).
   * **`node-exporter` (`9100`), `cadvisor` (`8080`), dan `postgres-db` (`5432`) TIDAK dipublikasikan ke host** (kolom `PORTS` hanya menampilkan port internal container, tanpa mapping host, dan tidak muncul di `netstat` host) — menerapkan prinsip **Least Exposure** persis sesuai `bab-07-cs.md`.
2. Pada `prometheus\prometheus.yml`:
   * Tunjukkan bahwa Prometheus menjangkau exporter **bukan lewat IP host**, melainkan lewat **Docker internal DNS pada jaringan bridge `monitoring-net`**:
     * `node-exporter:9100`
     * `cadvisor:8080`
     * `flask-app:5000`

### 🗣️ Penjelasan Ringkas (Kata-kata Anda)
> "Prometheus menggunakan model **Pull (scrape)**: secara berkala tiap `15s` ia menarik endpoint `/metrics` dari `node-exporter:9100`, `cadvisor:8080`, dan `flask-app:5000` melalui jaringan internal Docker `monitoring-net`. Karena komunikasi scrape terjadi sepenuhnya di jaringan internal Docker, endpoint exporter sebenarnya tidak perlu dibuka ke jaringan host—cukup UI Prometheus (`127.0.0.1:9090`) dan Grafana (`127.0.0.1:3000`) saja yang dapat diakses operator."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Mengapa cAdvisor memakai `privileged: true`, dan di mesin seperti apa itu tidak boleh dijalankan?*
* **Jawaban:**
  * **Alasan teknis memakai `privileged: true`:** cAdvisor harus membaca statistik kernel cgroups seluruh container secara langsung di `/sys/fs/cgroup`, memeriksa mount root filesystem host (`/rootfs`), serta membaca runtime socket (`/var/run/docker.sock`). Container standar tanpa privilege tinggi diblokir oleh isolasi kernel/AppArmor/seccomp.
  * **Di mesin seperti apa TIDAK BOLEH dijalankan:** Dilarang keras pada **server produksi multi-tenant**, shared cluster yang menjalankan container dari pihak ketiga (*untrusted workload*), atau mesin yang terekspos langsung ke jaringan publik. Mode `privileged: true` memberikan kapabilitas penuh setara **`root` pada host** sehingga bila cAdvisor memiliki celah kerentanan (*RCE*), penyerang dapat langsung melakukan **Container Escape** dan mengambil alih seluruh sistem operasi host.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Apa perbedaan metrik yang dikumpulkan Node Exporter dibanding cAdvisor?**
   * **Node Exporter** mengumpulkan metrik level **Host / OS** (total CPU host, RAM host, disk filesystem, trafik NIC host). **cAdvisor** mengumpulkan metrik level **per-Container** (CPU usage & throttling tiap container, memory working set tiap container, I/O container).
2. **Di Docker Desktop Windows, apakah Node Exporter membaca resource native Windows Anda?**
   * Tidak langsung. Di Docker Desktop Windows/WSL 2, Node Exporter dan cAdvisor membaca resource milik **Linux utility VM (WSL 2)** tempat Docker Engine berjalan, bukan seluruh alokasi native OS Windows.
3. **Jika di produksi tidak boleh `privileged: true`, bagaimana cara memantau container dengan aman?**
   * Memanfaatkan agen host terisolasi atau metrik cAdvisor bawaan `kubelet` (pada Kubernetes), atau menurunkan izin dengan `cap_drop: ALL` dan hanya memberi kapabilitas minimal yang benar-benar diperlukan dengan volume mount *read-only* ketat.

---

## SOAL 16: Load Test dan Denominator CPU

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-7`)

```cmd
:: Langkah 16.1 — Nyalakan container load-generator (dibatasi cpus: 0.50 dan mem_limit: 64m)
docker compose --profile load up -d load-generator

:: Langkah 16.2 — Pastikan load-generator berjalan
docker ps --filter "name=load-generator"
```

**Langkah 16.3 — Buka Browser & Amati Selama ±1–2 Menit:**
Buka **[http://127.0.0.1:9090/graph](http://127.0.0.1:9090/graph)** (Prometheus Graph) dan jalankan 3 query perbandingan ini (bisa juga buka Grafana **[http://127.0.0.1:3000](http://127.0.0.1:3000)** login `admin` / `admin123`):

1. **CPU Container `load-generator` (satuan core — recording rule resmi `bab-07-cs.md` & query mentah):**
   ```promql
   container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
   ```
   *(Atau query langsung tanpa recording rule: `sum(rate(container_cpu_usage_seconds_total{name=~".*load-generator.*"}[1m]))`. Kamu juga bisa mengecek alert **`ALERTS{alertname="ContainerHighCPU"}`** setelah 1 menit karena `0.50 > 0.30` core. Jika di Docker Desktop WSL2 label `name` tidak muncul karena cgroup v2, pakai `topk(5, rate(container_cpu_usage_seconds_total{id=~"/docker/.*"}[1m]))` untuk melihat container yang melonjak ke `0.50`).*
2. **CPU Host Keseluruhan (satuan % dari seluruh core):**
   ```promql
   100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
   ```
   *(Atau memakai recording rule: `instance:node_cpu_utilisation:ratio_rate5m * 100` — catatan: jendela 5m naik lebih pelan daripada 1m).*
3. **Cek Jumlah Core Host (Denominator):**
   ```promql
   count(node_cpu_seconds_total{mode="idle"})
   ```

**Langkah 16.4 — Setelah Diamati ±2 Menit, Hentikan & Hapus `load-generator`:**
```cmd
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

### 👁️ Yang Ditunjukkan ke Penguji
1. Grafik **CPU container `load-generator`** melonjak cepat dan mendatar tepat di angka **`~0.50` core** (sesuai limit `cpus: 0.50` di `compose.yaml`).
2. Grafik **CPU host** naik jauh lebih kecil secara persentase—sebesar **$\frac{0.50}{N_{\text{core}}} \times 100\%$** (misal pada VM 8 vCPU naik sekitar **`+6.25%`**, atau pada VM 12 vCPU naik **`+4.17%`**).
3. Begitu perintah `stop` dijalankan, kedua grafik turun kembali ke baseline awal pada waktu yang sama.

### 🗣️ Penjelasan Ringkas (Kata-kata Anda)
> "Angka CPU container dan CPU host berbeda drastis karena perbedaan **denominator (pembagi)**. `load-generator` menjalankan *infinite loop* tetapi dibatasi cgroup `cpus: 0.50`, sehingga cAdvisor mencatatnya mentok di **0.5 core** (artinya 100% dari kuota container itu sendiri, mulai terkena *CPU throttling*). Sebaliknya, metrik CPU host memakai `avg()` atas **seluruh $N$ logical core** yang tersedia di VM host, sehingga tambahan beban 0.5 core hanya menaikkan total CPU host sebesar $\frac{0.5}{N} \times 100\%$. Ini penting dalam operasi: CPU host yang tampak rendah (misal 8%) tidak menjamin container di dalamnya sehat—bisa jadi satu container sudah 100% mentok limit cgroup-nya."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Bagaimana Anda membuktikan kenaikan CPU host berasal dari load generator, bukan proses lain?*
* **Jawaban:** Melalui **3 bukti korelasi terukur**:
  1. **Korelasi Waktu Presisi (*Step Change*):** Waktu mulai kenaikan dan waktu turunnya kurva CPU host di Node Exporter bertepatan persis (detik demi detik) dengan waktu start dan stop container `load-generator`.
  2. **Kesamaan Magnitudo Delta ($\Delta$ Core):** Jika dihitung dalam satuan core absolut `sum(rate(node_cpu_seconds_total{mode!="idle"}[1m]))`, selisih kenaikan total core host adalah **+0.50 core**, persis sama dengan konsumsi `load-generator` di cAdvisor (`~0.50 core`), sementara konsumsi container lain (`prometheus`, `grafana`, `postgres-db`) tetap datar.
  3. **Indikator Throttling cgroup:** Metrik `rate(container_cpu_cfs_throttled_periods_total[1m])` hanya melonjak pada container `load-generator`, membuktikan container itulah yang secara aktif menghabiskan kuota CPU-nya.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Apa arti `cpus: 0.50` pada Docker Compose di tingkat kernel Linux?**
   * Docker menerjemahkannya ke CFS (*Completely Fair Scheduler*) cgroup: dalam periode 100ms (`cpu.cfs_period_us = 100000`), proses dalam container hanya boleh memakai CPU maksimal 50ms (`cpu.cfs_quota_us = 50000`). Jika melebihi, kernel akan menahannya (*CPU throttling*) hingga periode berikutnya.
2. **Kenapa `load-generator` dipasangi `profiles: [load]` di `compose.yaml`?**
   * Agar container pembebanan tidak ikut menyala otomatis saat menjalankan `docker compose up -d` normal, dan hanya aktif secara sadar saat pengujian beban dilakukan.

---

# TRANSISI 2: Matikan Bab 7 ──► Kembali & Nyalakan Bab 6 (Portal PMB)

> ⚠️ **Setelah Soal 11 & Soal 16 selesai, matikan dulu seluruh container Bab 7** (termasuk `load-generator` bila masih tersisa), baru pindah kembali ke folder `bab-6` dan nyalakan stack Portal PMB.

```cmd
:: 1. Pastikan sedang berada di folder bab-7, lalu MATIKAN seluruh container Bab 7
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-7"
docker compose --profile load down

:: 2. Cek sebentar bahwa container Bab 7 sudah bersih/mati
docker ps

:: 3. Pindah kembali ke direktori bab-6 (Stack Portal PMB)
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-6"

:: 4. Nyalakan kembali seluruh service Portal PMB
docker compose up -d

:: 5. Tunggu ±10-15 detik, lalu pastikan seluruh 6 container Up / healthy
docker compose ps
```

---

# TAHAP 3: STUDI KASUS PORTAL PMB (SOAL 22 — FAILURE INJECTION MODE `timeout`)

## SOAL 22: Tahap B — Failure Injection Mode `timeout`

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-6`)

```cmd
:: Langkah 22.1 — Aktifkan mode insiden 'timeout' DAN kirim 1 pendaftaran baru otomatis
"C:\Program Files\Git\bin\bash.exe" ./scripts/demo-incident.sh
```
*(Catatan PowerShell: tambahkan `& ` di depan -> `& "C:\Program Files\Git\bin\bash.exe" ./scripts/demo-incident.sh`)*.  
**Catat `Request ID: REQ-xxxxxxxx...` yang tercetak di terminal!**

*(Alternatif bila ingin demonstrasi interaktif via browser: jalankan `"C:\Program Files\Git\bin\bash.exe" ./scripts/set-incident.sh timeout`, lalu buka **[http://127.0.0.1:8080/login](http://127.0.0.1:8080/login)** -> login `student` / `StudentLab!2026` -> kirim form pendaftaran).*

```cmd
:: Langkah 22.2 — TANPA membuka kode aplikasi, temukan service PERTAMA yang menghasilkan WARN atau ERROR di log-db
docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{') SELECT time, ev->>'service' AS service, ev->>'severity' AS severity, ev->>'event' AS event, ev->>'attempt' AS attempt, ev->>'error_code' AS error_code, ev->>'request_id' AS req_id FROM events WHERE ev->>'severity' IN ('WARN','ERROR') ORDER BY time DESC LIMIT 10;"

:: Langkah 22.3 — Rekonstruksi kronologi LENGKAP untuk Request ID insiden TERBARU (otomatis, tidak perlu ganti REQ-XXXX)
docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{'), latest AS (SELECT ev->>'request_id' AS rid FROM events WHERE ev->>'severity'='ERROR' ORDER BY time DESC LIMIT 1) SELECT time, ev->>'service' AS service, ev->>'severity' AS severity, ev->>'event' AS event, ev->>'attempt' AS attempt, ev->>'error_code' AS error_code, ev->>'request_id' AS req_id FROM events, latest WHERE ev->>'request_id' = latest.rid ORDER BY time ASC;"

:: Langkah 22.4 — Buktikan dampaknya pada status transaksi di database operasional (app-db)
docker compose exec -T app-db psql -U pmb_admin -d pmbdb -c "SELECT public_id, status, attempt, failure_code, request_id, updated_at FROM registrations ORDER BY updated_at DESC LIMIT 3;"

:: Langkah 22.5 — Buktikan bahwa seluruh container masih berstatus Up / healthy walau transaksi gagal!
docker compose ps
```

### 👁️ Yang Ditunjukkan ke Penguji
1. Dari `Langkah 22.2`: **Service pertama** yang mencatat `WARN` dan `ERROR` adalah **`verification-worker`** (sementara `registration-api` dan `auth-service` tidak mengeluarkan error).
2. Dari `Langkah 22.3`: Rekonstruksi kronologi untuk satu `request_id` memperlihatkan urutan persis:
   * `registration-api` -> pendaftaran diterima (`INFO`)
   * `verification-worker` -> **`verification_started`** (`INFO`)
   * `verification-worker` -> **`verification_retry`** (`WARN`, `attempt = 1`, `2`, `3`)
   * `verification-worker` -> **`dependency_timeout`** (`ERROR`, `attempt = 3`, `error_code = VERIFY-TIMEOUT`)
3. Dari `Langkah 22.4`: Di database transaksi `app-db` (tabel `registrations`), transaksi berakhir pada status **`FAILED`**, **`attempt = 3`**, dan **`failure_code = VERIFY-TIMEOUT`** (sebelumnya sempat tertahan di `PROCESSING` selama percobaan ulang).
4. Dari `Langkah 22.5`: `docker compose ps` menunjukkan seluruh 6 container tetap **`Up (healthy)`**.

### 🗣️ Penjelasan Ringkas (Kata-kata Anda)
> "Tanpa membuka kode sumber aplikasi, investigasi murni dari centralized logging (`logs.fluentbit`) menunjukkan bahwa jalur depan `registration-api` menerima pendaftaran secara normal dan memasukkannya ke antrean (`PROCESSING`). Anomali pertama muncul di **`verification-worker`**, yang memulai proses (`verification_started`), lalu gagal berulang kali sebanyak 3 kali percobaan (`verification_retry` attempt 1, 2, 3) hingga memicu `dependency_timeout` dengan kode `VERIFY-TIMEOUT`. Dampaknya terkonfirmasi di database transaksi `registrations`: status transaksi berubah menjadi **`FAILED`** meskipun seluruh container terlihat hidup normal."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?*
* **Jawaban:** Karena status `Up` pada Docker hanya menandakan **proses utama OS (PID 1 seperti Gunicorn / `python worker.py`) masih hidup di memori dan belum exit/crash**, dan healthcheck standar (`/healthz`) biasanya hanya mengecek apakah HTTP server merespons `200 OK` secara lokal. Proses yang `Up` tetap bisa gagal total menjalankan fungsi bisnis akibat **timeout dependensi downstream, deadlock worker, kehabisan pool koneksi DB, atau bug logika bisnis**. Oleh karena itu, kesehatan layanan harus dinilai dari **kombinasi ketersediaan (*availability*) + kebenaran hasil transaksi (*business SLI*, error rate di centralized log, dan state database)**.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Kalau mode insiden dikembalikan ke `none` sekarang, apakah transaksi `FAILED` tadi otomatis berubah jadi `VERIFIED`?**
   * **Tidak.** Transaksi baru setelah recovery akan menjadi `VERIFIED`, tetapi transaksi lama tetap berstatus `FAILED` karena sudah mencapai batas maksimum retry (terminal state) agar worker tidak terjebak *infinite loop*. Untuk memulihkannya dibutuhkan mekanisme *Dead-Letter Queue (DLQ)* dan *controlled replay* yang **idempoten**.
2. **Kenapa pada query SQL di `log-db` kita memakai filter `left(ltrim(data->>'log'), 1) = '{'` sebelum melakukan cast `(data->>'log')::jsonb`?**
   * Karena tidak semua baris log yang masuk dari container berbentuk JSON (misalnya log startup/access log teks biasa dari Gunicorn). Jika langsung di-cast `::jsonb` tanpa filter tersebut, PostgreSQL akan melempar error `invalid input syntax for type json`.

---

# TAHAP 4: Penutup & Merapikan Lingkungan (Setelah Selesai Sesi)

Kembalikan mode insiden ke normal (`none`) dan matikan stack bila sesi ujian sudah berakhir:

```cmd
:: 1. Kembalikan mode insiden PMB ke normal ('none')
"C:\Program Files\Git\bin\bash.exe" ./scripts/set-incident.sh none

:: 2. (Opsional jika diminta merapikan lab setelah ujian selesai)
docker compose down
```

---

## Ringkasan Saku 5 Soal Paket B (Cek Kilat Sebelum Jawab)

| No | Bab | Folder | Perintah Inti | Poin Kunci Jawaban Lanjutan |
| :-: | :---: | :---: | :--- | :--- |
| **2** | Bab 6 | `bab-6` | `SELECT pg_typeof(data)...` & `jsonb_pretty(data)` | Tipe `jsonb`; metadata Docker di root, log aplikasi di `data->>'log'`. Jadikan `severity` field sendiri via parser Fluent Bit atau **Generated Column + B-Tree Index**. |
| **6** | Bab 6 | `bab-6` | `curl.exe -fsS http://127.0.0.1:2020/api/v1/health` & `/metrics` | Bandingkan `input.records` vs `output.proc_records`. Jika health OK tapi DB diam -> cek **`output.retries`**, **`errors`**, dan **`dropped_records`**. |
| **11** | Bab 7 | `bab-7` | `docker compose ps`, `netstat -ano`, `type prometheus\prometheus.yml` | Scrape via DNS internal `monitoring-net`. cAdvisor `privileged: true` butuh akses cgroups/socket; **dilarang di multi-tenant** karena risiko **Container Escape**. |
| **16** | Bab 7 | `bab-7` | `docker compose --profile load up -d load-generator` -> amati -> `stop` | Container mentok limit `0.50` core; CPU host naik $\frac{0.5}{N_{\text{core}}}\times 100\%$. Buktikan lewat **korelasi timestamp + delta core + CFS throttling**. |
| **22** | PMB | `bab-6` | `demo-incident.sh` -> query `log-db` -> query `app-db` `registrations` | Error pertama: **`verification-worker`** (`started` -> `retry 1..3` -> `dependency_timeout`). Status DB: **`FAILED` (`VERIFY-TIMEOUT`)**. Container `Up` $\neq$ fungsi bisnis sehat. |
