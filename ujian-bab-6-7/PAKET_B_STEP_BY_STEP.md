# PANDUAN STEP-BY-STEP & ANALISIS MENDALAM — PAKET B (UJIAN PRAKTIK DEVSECOPS)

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
[TAHAP 2] Di folder bab-7 ──► Demo SOAL 11 & SOAL 16 (Load Test + Grafana Explore 2 menit)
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

> **Catatan Terminal:** Seluruh perintah di bawah sudah diverifikasi langsung pada **Command Prompt (CMD)** Windows Anda. Jika memakai **PowerShell**, cukup tambahkan `& ` di depan `"C:\Program Files\Git\bin\bash.exe"`.

---

# TAHAP 0: Persiapan & Netralisasi Lingkungan (Sebelum Mulai Ujian)

Sebelum demonstrasi dimulai, matikan stack lain yang mungkin masih menyala—khususnya `bab-8` (yang memakai port `5000` untuk private registry, sehingga bisa membuat `flask-app` di `bab-7` bentrok port `5000`) dan `bab-7` (yang memakai port `5432` PostgreSQL).

```cmd
:: 1. Matikan Bab 8 (agar port 5000 bebas untuk flask-app di Bab 7 nanti)
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-8"
docker compose down

:: 2. Matikan Bab 7 (agar bersih sebelum mulai dari Bab 6)
cd "..\bab-7"
docker compose down

:: 3. Verifikasi tidak ada container yang masih berjalan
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

:: Langkah 2.3 — Tampilkan 1 record JSONB utuh dengan format rapi (pretty-print)
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT id, tag, time, jsonb_pretty(data) FROM logs.fluentbit WHERE tag LIKE 'pmb.%' ORDER BY id DESC LIMIT 1;"
```

### 🔍 Bedah Anatomi Perintah & Skema (Bila Penguji Bertanya Detail)
* **`docker compose exec -T log-db`**: Flag `-T` mematikan alokasi pseudo-TTY agar output tabel `psql` mengalir bersih tanpa error TTY di Windows/script.
* **Struktur tabel `logs.fluentbit`**: Memiliki 4 kolom utama — `id` (`BIGSERIAL PRIMARY KEY`), `tag` (`VARCHAR`), `time` (`TIMESTAMP`), dan `data` (`JSONB`). Plugin `pgsql` Fluent Bit 4.2 secara otomatis menulis 3 nilai utama (`tag`, `time`, `data`) ke tabel pada schema yang ditentukan oleh `search_path` role `fluentbit_writer` (`logs`).
* **Fungsi `pg_typeof(data)`**: Fungsi sistem PostgreSQL untuk menginspeksi tipe data fisik aktual sebuah kolom per baris—membuktikan kolom `data` benar-benar `jsonb`, bukan `text` atau `json` biasa.

### 👁️ Yang Ditunjukkan ke Penguji
1. **Distribusi Tag (`Langkah 2.1`):** Terlihat log masuk dari ketiga service aplikasi (`pmb.pmb-lab-registration-api-1`, `pmb.pmb-lab-auth-service-1`, `pmb.pmb-lab-verification-worker-1`), yang diberi pola tag `pmb.{{.Name}}` di `compose.yaml`.
2. **Tipe Data (`Langkah 2.2`):** Hasil `pg_typeof` adalah **`jsonb`** untuk seluruh baris record.
3. **Posisi Field di Dalam JSONB (`Langkah 2.3`):**
   * **Metadata container (ditambahkan otomatis oleh Docker Engine `fluentd` logging driver)** tersimpan langsung di **root JSONB**:
     * `data->>'container_name'` (nama container dengan awalan `/`, misal `/pmb-lab-registration-api-1`)
     * `data->>'container_id'` (ID hash 64 karakter container)
     * `data->>'source'` (stream asal: `stdout` atau `stderr`)
   * **Isi log aplikasi asli** tersimpan di dalam key **`data->>'log'`** berupa string teks/JSON yang dicetak proses aplikasi (berisi `timestamp`, `service`, `severity`, `event`, `request_id`, dll.).

### 🗣️ Penjelasan Mendalam (Kata-kata Anda)
> "Pada arsitektur centralized logging ini, Docker Engine membungkus setiap baris `stdout`/`stderr` container menjadi objek JSON bermetadata (`container_name`, `container_id`, `source`, `log`), lalu Fluent Bit menyimpannya ke PostgreSQL pada kolom `data` bertipe **JSONB** (*Binary JSON*). Berbeda dari tipe `JSON` biasa yang menyimpan teks mentah, `JSONB` langsung menguraikan struktur JSON menjadi representasi biner terindeks saat proses `INSERT`. Keuntungannya: kita tetap mendapat fleksibilitas *schema-less* (tiap microservice boleh punya atribut tambahan berbeda seperti `attempt` atau `error_code` tanpa perlu `ALTER TABLE`), namun tetap mampu melakukan pencarian cepat menggunakan **GIN Index** (`USING GIN(data)`)."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Bagaimana membuat `severity` bisa di-query sebagai field tersendiri?*
* **Jawaban Mendalam (3 Lapisan Arsitektur):**
  1. **Lapisan Query / View (Paling Cepat Tanpa Ubah Pipeline):**
     Karena aplikasi menulis JSON di dalam string `data->>'log'`, kita buat `VIEW` atau CTE yang mem-filter baris JSON (`left(ltrim(data->>'log'),1)='{'`) lalu meng-cast `(data->>'log')::jsonb ->> 'severity'`.
  2. **Lapisan Collector Fluent Bit (Rekomendasi Ingestion Pipeline):**
     Menambahkan `[PARSER]` JSON (`Format json`) dan `[FILTER] parser` dengan `Key_Name log`, `Parser json`, dan `Reserve_Data On` di `fluent-bit.conf`. Dengan begitu, sebelum dikirim ke PostgreSQL, field `severity` sudah diangkat menjadi key top-level di dalam kolom `data` sehingga query cukup `data->>'severity'`.
  3. **Lapisan Skema Database — Generated Column + B-Tree Index (Paling Optimal untuk Query Berulang & Dashboard):**
     Menambahkan kolom turunan otomatis (`GENERATED ALWAYS AS ... STORED`) di tabel `logs.fluentbit` dan memasang B-Tree Index pada kolom tersebut:
     ```sql
     ALTER TABLE logs.fluentbit
       ADD COLUMN severity TEXT GENERATED ALWAYS AS (
         CASE WHEN left(ltrim(data->>'log'), 1) = '{'
              THEN ((data->>'log')::jsonb)->>'severity'
              ELSE data->>'severity' END
       ) STORED;
     CREATE INDEX idx_fb_severity ON logs.fluentbit(severity);
     ```
     Dengan B-Tree index pada kolom tersendiri, query `WHERE severity = 'ERROR'` jauh lebih cepat dan hemat CPU dibanding mem-parse teks JSON berulang kali.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Apa perbedaan teknis `JSON` vs `JSONB` di PostgreSQL?**
   * `JSON` menyimpan string mentah persis karakter demi karakter (termasuk spasi dan key duplikat); proses tulis sedikit lebih cepat, tetapi setiap kali di-query PostgreSQL harus mem-parsing ulang teksnya dan tidak mendukung indeks GIN penuh. `JSONB` mengubah ke format biner terstruktur saat tulis, menghapus spasi/key duplikat, mendukung indeks **GIN** (operator `@>`, `?`, `?&`, `?|`), dan jauh lebih cepat untuk analitik.
2. **Apa bedanya operator `->` dan `->>` pada PostgreSQL?**
   * `->` mengambil elemen dan mengembalikannya masih bertipe **`json`/`jsonb`** (masih terbungkus tanda kutip jika string, dipakai untuk menavigasi objek bersarang). `->>` mengekstrak nilainya sebagai tipe **`text`** murni sehingga bisa langsung dipakai di `WHERE = 'ERROR'`, `GROUP BY`, `ILIKE`, atau di-cast ke tipe lain (`::int`, `::jsonb`).
3. **Kenapa perlu `left(ltrim(data->>'log'), 1) = '{'` saat meng-cast `(data->>'log')::jsonb`?**
   * Karena selain structured JSON log dari aplikasi kita, `stdout`/`stderr` container kadang berisi baris teks biasa non-JSON (misal banner startup Gunicorn `[INFO] Listening at: http://0.0.0.0:8080`). Jika langsung di-cast `::jsonb` tanpa penyaring, seluruh query akan gagal dengan error `invalid input syntax for type json`.
4. **Mengapa kita tetap butuh indeks `idx_fb_time` (B-Tree pada `time`) meskipun sudah punya indeks GIN pada `data`?**
   * Indeks GIN hanya mempercepat pencarian isi JSON (`@>`), tidak efektif untuk pengurutan kronologis (`ORDER BY time DESC`) maupun rentang waktu (`WHERE time >= NOW() - INTERVAL '1 hour'`). B-Tree pada `time` wajib ada untuk pencarian berbasis rentang waktu dan kebijakan retensi.

---

## SOAL 6: Monitoring Collector (Fluent Bit)

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-6`)

```cmd
:: Langkah 6.1 — Cek endpoint health HTTP server internal Fluent Bit
curl.exe -fsS http://127.0.0.1:2020/api/v1/health

:: Langkah 6.2 — Ambil metrik internal pipeline Fluent Bit (format mentah JSON)
curl.exe -fsS http://127.0.0.1:2020/api/v1/metrics
```

*(Opsional: Tampilkan JSON metrik agar lebih rapi berindentasi di PowerShell):*
```powershell
(Invoke-RestMethod http://127.0.0.1:2020/api/v1/metrics) | ConvertTo-Json -Depth 5
```

### 🔍 Bedah Anatomi Konfigurasi & Metrik Port `2020`
* Di `fluent-bit/fluent-bit.conf`, fitur ini aktif berkat konfigurasi `[SERVICE]`: `HTTP_Server On`, `HTTP_Listen 0.0.0.0`, `HTTP_Port 2020`, serta `Health_Check On`.
* Flag `curl.exe -fsS`: `-f` (*fail silently* — keluar dengan exit code error jika HTTP >= 400), `-s` (*silent* — sembunyikan progress bar), `-S` (*show error* — tetap tampilkan pesan error jika gagal).

### 👁️ Yang Ditunjukkan ke Penguji
1. `/api/v1/health` mengembalikan **`ok`** (HTTP 200 OK).
2. `/api/v1/metrics` menampilkan dua blok utama:
   * **Blok `input` (`forward.0` — gerbang masuk dari Docker logging driver port `24224`):**
     * `records`: Total akumulasi baris log yang berhasil diterima collector sejak startup.
     * `bytes`: Total ukuran byte payload yang diterima.
   * **Blok `output` (`pgsql.0` — gerbang keluar menuju PostgreSQL `log-db:5432`):**
     * `proc_records` & `proc_bytes`: Total baris dan byte log yang **sukses ditulis (committed)** ke PostgreSQL.
     * `errors`: Jumlah kali transaksi output ke PostgreSQL mengalami kegagalan (misal DB down/timeout/SQL error).
     * `retries`: Jumlah penjadwalan pengiriman ulang (*retry cycle*) oleh engine scheduler Fluent Bit.
     * `retried_records`: Jumlah baris log yang sempat gagal lalu dicoba kirim ulang.
     * `retries_failed`: Jumlah chunk yang gagal permanen karena melampaui `Retry_Limit`.
     * `dropped_records`: Jumlah baris log yang **hilang permanen** akibat melampaui `Retry_Limit` atau buffer penuh. Pada pipeline sehat, angkanya **wajib `0`**.

### 🗣️ Penjelasan Mendalam (Kata-kata Anda)
> "Dalam DevSecOps, sistem observability itu sendiri juga harus dimonitor (*monitoring the monitor*). Fluent Bit menyediakan REST API internal di `127.0.0.1:2020`. Dengan membandingkan **`input.forward.0.records`** terhadap **`output.pgsql.0.proc_records`**, kita mengetahui apakah ada antrean (*backlog*) yang tertahan di buffer. Selama `proc_records` mengejar `input.records` dan **`dropped_records = 0`**, artinya seluruh log terkirim utuh. Sebaliknya, kenaikan `retries` dan `errors` memberi sinyal dini gangguan di sisi database sebelum data hilang."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Health OK tetapi tabel tidak bertambah. Metric mana yang Anda lihat pertama kali?*
* **Jawaban Sistematis (Diagnosis Hulu vs Hilir):**
  Saya langsung membandingkan **`input.records`** terhadap **`output.proc_records`**, lalu memeriksa **`output.retries`**, **`output.errors`**, dan **`output.dropped_records`**:
  1. **Skenario A — `input.records` tidak bertambah (diam):** Masalah bukan di PostgreSQL, melainkan di **hulu (sebelum Fluent Bit)**. Periksa apakah container aplikasi masih berjalan/menghasilkan log, apakah Docker `fluentd-address` benar menunjuk `127.0.0.1:24224`, atau apakah rule `Match` pada `[OUTPUT]` tidak cocok dengan tag log.
  2. **Skenario B — `input.records` terus naik, tetapi `output.proc_records` diam sementara `output.retries` & `output.errors` naik:** Fluent Bit sehat menerima data, tetapi **sisi hilir (PostgreSQL) bermasalah**—misal `log-db` mati, password/role salah, izin `INSERT` dicabut, `search_path` bukan `logs`, atau tabel terkunci. Data saat ini masih tertahan di buffer disk `/var/log/flb-storage`.
  3. **Skenario C — `output.dropped_records` & `retries_failed` ikut naik:** Kegagalan output berlangsung melebihi `Retry_Limit` (atau kuota storage buffer penuh) sehingga log mulai dibuang permanen.
  * *Mengapa `/api/v1/health` bisa tetap OK pada awalnya?* Karena `Health_Check` Fluent Bit baru berubah menjadi unhealthy (HTTP 500) bila jumlah error/retry failure melampaui ambang `HC_Errors_Count` / `HC_Retry_Failure_Count` dalam rentang `HC_Period` (atau jika `Health_Check` belum dikonfigurasi ketat).

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Mengapa port `2020` di-bind ke `127.0.0.1:2020:2020`, bukan `0.0.0.0:2020:2020`?**
   * Menerapkan prinsip *Least Exposure*: endpoint monitoring internal tidak memiliki autentikasi bawaan; jika dibuka ke `0.0.0.0`, pihak lain di jaringan LAN bisa memetakan aktivitas trafik dan status kesehatan collector kita.
2. **Apakah metrik Fluent Bit ini bisa diintegrasikan ke Prometheus (Bab 7)?**
   * Ya, Fluent Bit menyediakan endpoint eksposur format Prometheus langsung di `http://fluent-bit:2020/api/v1/metrics/prometheus` (dan `/api/v2/metrics/prometheus` untuk OpenMetrics), sehingga kita bisa memasang alert Prometheus jika `fluentbit_output_dropped_records_total > 0`.
3. **Apa fungsi endpoint `/api/v1/storage` di Fluent Bit?**
   * Untuk melihat metrik penggunaan memori dan filesystem buffer chunk (`/var/log/flb-storage`): berapa banyak chunk yang sedang `up` (di memori), `down` (di disk), dan total byte yang tertahan—sangat penting untuk memantau *backpressure* sebelum menyentuh batas 256 MB.

---

# TRANSISI 1: Matikan Bab 6 ──► Pindah & Nyalakan Bab 7

> ⚠️ **WAJIB DILAKUKAN SEBELUM LANJUT KE BAB 7!** Matikan seluruh container Bab 6 terlebih dahulu agar port dan resource bersih, lalu pindah ke folder `bab-7`.

```cmd
:: 1. Pastikan masih di folder bab-6, lalu matikan stack Bab 6
docker compose down

:: 2. Pindah ke direktori Bab 7
cd "..\bab-7"

:: 3. Nyalakan stack Monitoring Bab 7
docker compose up -d

:: 4. Tunggu ±10 detik, lalu pastikan seluruh 6 container Bab 7 berjalan normal
docker compose ps
```

**Pastikan 6 container ini tampil aktif:** `prometheus`, `grafana`, `node-exporter`, `cadvisor (healthy)`, `postgres-db (healthy)`, dan `flask-app`.

---

# TAHAP 2: BAB 7 — MONITORING RESOURCE (SOAL 11 & SOAL 16)

## SOAL 11: Arsitektur dan Exposure Stack

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-7`)

```cmd
:: Langkah 11.1 — Tampilkan seluruh service monitoring beserta pemetaan port-nya
docker compose ps

:: Langkah 11.2 — Periksa port yang sedang LISTENING di OS Host Windows (padanan ss -lntp di Linux)
netstat -ano | findstr "LISTENING" | findstr "9090 3000 8081 9100 5000 5432"

:: Langkah 11.3 — Tunjukkan konfigurasi scrape target internal Prometheus
type prometheus\prometheus.yml
```

### 🔍 Bedah Anatomi Arsitektur Pull & Jaringan
* **Model Pull (Scrape):** Berbeda dengan sistem *push*, Prometheus-lah yang secara aktif menghubungi endpoint HTTP `/metrics` milik setiap target secara berkala sesuai `scrape_interval: 15s` dengan batas waktu `scrape_timeout` lebih pendek dari interval.
* **Service Discovery via Embedded DNS Docker:** Semua container di `bab-7` tergabung ke bridge network `monitoring-net`. Docker Engine menjalankan DNS server internal (`127.0.0.11`) yang menerjemahkan nama service (`node-exporter`, `cadvisor`, `flask-app`, `postgres-db`) menjadi alamat IP internal container secara dinamis.

### 👁️ Yang Ditunjukkan ke Penguji
1. **Analisis Port Exposure (`Langkah 11.1` & `11.2`):**
   * Port antarmuka operator adalah **Prometheus (`9090`)** dan **Grafana (`3000`)**.
   * **Catatan kritis (poin nilai plus!):** Sampaikan secara sadar bahwa pada `compose.yaml` praktikum lokal ini, port exporter (`9100` node-exporter, `8081` cAdvisor) dan DB (`5432`) masih ter-publish ke host agar mahasiswa mudah mengecek UI cAdvisor di browser. Namun **secara arsitektur aman (sesuai prinsip *Least Exposure* di cheatsheet)**, exporter dan database **tidak boleh dipublikasikan ke host** (cukup `127.0.0.1:9090` dan `127.0.0.1:3000`), karena Prometheus sudah dapat menjangkau semuanya melalui jaringan internal `monitoring-net`.
2. **Bukti Scrape Internal (`Langkah 11.3`):**
   * Di `prometheus\prometheus.yml`, seluruh target memakai hostname internal container: `node-exporter:9100`, `cadvisor:8080` (bukan `8081`!), dan `flask-app:5000`.

### 🗣️ Penjelasan Mendalam (Kata-kata Anda)
> "Pada stack monitoring ini, Prometheus berperan sebagai scraper dan time-series database yang menarik metrik dari `node-exporter:9100` (metrik host), `cadvisor:8080` (metrik container), dan `flask-app:5000` (metrik aplikasi) sepenuhnya melalui jaringan bridge internal `monitoring-net` menggunakan DNS internal Docker. Karena endpoint `/metrics` dapat membocorkan informasi sensitif—seperti versi kernel Linux, daftar filesystem mount, nama container, dan pola beban server—praktik terbaik DevSecOps adalah **tidak memublikasikan port exporter ke host**, dan hanya mengekspos UI Grafana (`127.0.0.1:3000`) serta Prometheus (`127.0.0.1:9090`) secara terbatas di antarmuka loopback."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Mengapa cAdvisor memakai `privileged: true`, dan di mesin seperti apa itu tidak boleh dijalankan?*
* **Jawaban Mendalam:**
  * **Mengapa cAdvisor memakai `privileged: true`:** Container Linux normalnya terisolasi ketat oleh *Linux namespaces*, *cgroups*, *seccomp*, *AppArmor/SELinux*, dan daftar *Linux Capabilities* terbatas. cAdvisor bertugas memantau **seluruh container lain** di host yang sama, sehingga ia membutuhkan akses langsung membaca hierarki cgroups kernel (`/sys/fs/cgroup`), statistik sistem di `/rootfs`, serta berkomunikasi dengan runtime socket (`/var/run/docker.sock`) dan `/var/lib/docker`. Tanpa `privileged: true`, sebagian metrik cgroup/disk I/O/namespace diblokir oleh kernel.
  * **Di mesin seperti apa TIDAK BOLEH dijalankan:**
    1. **Server produksi *multi-tenant*** (satu host dipakai bersama oleh beberapa tim/klien berbeda).
    2. **Node yang menjalankan *untrusted workload*** atau kode dari pihak ketiga.
    3. **Server publik yang terekspos langsung ke internet** tanpa segmentasi ketat.
  * **Risiko Keamanan Utamanya — Container Escape:** Flag `privileged: true` mematikan pembatasan *seccomp* & *AppArmor*, memberikan seluruh *Linux Capabilities* (termasuk `CAP_SYS_ADMIN`), serta memberi akses baca-tulis ke seluruh perangkat di `/dev` milik host. Jika ada celah kerentanan (RCE) pada cAdvisor, penyerang dapat langsung melakukan *mount* partisi disk host (`mount /dev/sda1`) dan mengambil alih **akses `root` penuh atas OS Host**.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Bagaimana alternatif memantau container di produksi tanpa `privileged: true`?**
   * Di Kubernetes, metrik container sudah dikumpulkan langsung oleh `kubelet` (built-in cAdvisor) sehingga tidak perlu men-deploy container cAdvisor privileged terpisah. Pada Docker standalone, dapat dijalankan sebagai daemon sistem host dengan systemd sandboxing, atau menurunkan hak dengan `cap_drop: ALL` + hanya menambahkan kapabilitas minimal yang teruji + volume mount `:ro` ketat.
2. **Apa batas interpretasi Node Exporter & cAdvisor saat dijalankan di Docker Desktop Windows?**
   * Pada Windows (Docker Desktop + WSL 2), Linux kernel yang diamati Node Exporter dan cAdvisor adalah **Linux Utility VM (WSL 2)** tempat Docker Engine berjalan, bukan keseluruhan OS Windows native secara langsung.
3. **Kenapa pada `prometheus.yml` target cAdvisor ditulis `cadvisor:8080`, padahal di browser kita membukanya di `localhost:8081`?**
   * Karena di `compose.yaml` pemetaannya adalah `8081:8080` (`<host_port>:<container_port>`). Browser berada di **host** sehingga memakai port `8081`, sedangkan Prometheus berada di **jaringan internal Docker `monitoring-net`** sehingga menghubungi port asli proses di dalam container cAdvisor yaitu `8080`.

---

## SOAL 16: Load Test dan Denominator CPU

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-7`)

```cmd
:: Langkah 16.1 — Nyalakan container load-generator (dibatasi cpus: 0.50 dan mem_limit: 64m)
docker compose --profile load up -d load-generator

:: Langkah 16.2 — Pastikan load-generator benar-benar aktif berjalan
docker ps --filter "name=load-generator"
```

### 🌐 Langkah 16.3 — Amati Grafik di Grafana Explore (atau Prometheus Graph) Selama ±1–2 Menit
1. Buka **[http://localhost:3000](http://localhost:3000)** (login `admin` / `admin123`), klik menu **`Explore`** di sisi kiri, pastikan datasource **`Prometheus`**.
2. Klik mode **`Code`** pada kanan kotak query, lalu masukkan 2 query berikut:
   * **Query A — CPU Container `load-generator` (satuan: core CPU):**
     ```promql
     sum(rate(container_cpu_usage_seconds_total{name=~".*load-generator.*"}[1m]))
     ```
   * **Query B — CPU Host Keseluruhan (satuan: % dari total semua core host):**
     ```promql
     100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
     ```
   * *(Query C opsional — Membuktikan jumlah core host / denominator):*
     ```promql
     count(node_cpu_seconds_total{mode="idle"})
     ```
3. Klik **ikon jam (`🕒 ⌄`)** di kanan atas -> pilih **`Last 15 minutes`**, lalu klik **tombol biru (`🔄`)** untuk menjalankan query (bisa klik panah kecil di sebelah tombol biru -> pilih **`5s`** untuk auto-refresh).
4. **Tunggu 30–60 detik** sampai minimal 2 sampel scrape terkumpul, lalu amati grafik selama ±2 menit.

```cmd
:: Langkah 16.4 — Setelah diamati ±2 menit, hentikan & hapus load-generator
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

### 🔍 Bedah Anatomi PromQL & Mekanisme Kernel CPU
* **Mengapa `rate(...[1m])`?** `container_cpu_usage_seconds_total` dan `node_cpu_seconds_total` adalah tipe **Counter** (akumulasi detik CPU yang terus bertambah). `rate(...[1m])` menghitung laju pemakaian detik CPU per detik waktu nyata ($\frac{\Delta \text{CPU\_seconds}}{\Delta \text{wall\_seconds}}$) selama 1 menit terakhir (4× `scrape_interval` 15s, sesuai praktik terbaik Prometheus agar selalu punya ≥2 sampel).
* **Mengapa `mode="idle"` dikurang dari `100`?** `node_cpu_seconds_total` memecah waktu CPU ke beberapa mode (`user`, `system`, `iowait`, `irq`, `idle`, dll.). Daripada menjumlahkan seluruh mode sibuk satu per satu, cara paling akurat menghitung total CPU sibuk host adalah `100 - (% waktu idle)`.
* **Mekanisme `cpus: 0.50` di Linux Kernel (CFS Cgroup):** Docker menerjemahkan `cpus: 0.50` ke *Completely Fair Scheduler* (`cpu.cfs_period_us = 100000` / 100ms dan `cpu.cfs_quota_us = 50000` / 50ms). Artinya dalam setiap jendela 100ms, proses `while :; do :; done` di dalam `load-generator` hanya diizinkan memakai CPU maksimal 50ms—sisanya ditahan (*CPU throttled*) oleh kernel!

### 👁️ Yang Ditunjukkan ke Penguji
1. **Garis Query A (CPU Container `load-generator`):** Naik dan mendatar tepat di **`~0.50` core** (100% dari batas limit container itu sendiri).
2. **Garis Query B (CPU Host %):** Sebelumnya datar di baseline (`~1%`), lalu **persis di detik yang sama** naik membentuk bukit sekitar **`+2.5%`** (menjadi `~3.5% – 4.5%`), kemudian langsung turun kembali ke baseline begitu `load-generator` distop.
3. **Angka Denominator (Query C):** Pada laptop Anda, `count(node_cpu_seconds_total{mode="idle"})` bernilai **`20`** (20 logical core). Perhitungan matematisnya persis cocok:
   $$\Delta \text{CPU Host} = \frac{0.50\text{ core}}{20\text{ core}} \times 100\% = \mathbf{+2.5\%}$$

### 🗣️ Penjelasan Mendalam (Kata-kata Anda)
> "Perbedaan angka yang tampak besar antara grafik container (`0.50` core) dan grafik host (`+2.5%`) disebabkan oleh **perbedaan denominator (pembagi)**:
> 1. **Perspektif Container:** `load-generator` dibatasi `cpus: 0.50`. Angka `0.50` core berarti container sedang memakai **50% dari 1 core penuh**, atau **100% dari kuota limit cgroup-nya sendiri** (sudah mengalami saturasi & *CPU throttling*).
> 2. **Perspektif Host:** Query `avg(rate(node_cpu_seconds_total{mode="idle"}[1m]))` merata-ratakan seluruh **20 logical core** pada VM host. Jadi tambahan beban `0.50` core hanya menggeser total utilisasi host sebesar $\frac{0.50}{20} \times 100\% = 2.5\%$.
>
> **Pelajaran operasional penting:** Membaca CPU host yang masih rendah (misal 4%) **tidak boleh** dijadikan patokan bahwa semua aplikasi sehat—bisa jadi satu container penting di dalamnya sudah 100% mentok limit CPU-nya dan melambat parah akibat *throttling*."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Bagaimana Anda membuktikan kenaikan CPU host berasal dari load generator, bukan proses lain?*
* **Jawaban Mendalam (3 Bukti Korelasi Terukur):**
  1. **Korelasi Timestamp Presisi (*Step-Change Correlation*):** Pada grafik Grafana Explore, titik awal naiknya bukit CPU host (garis kuning) berimpit tepat detik demi detik dengan kemunculan kurva `load-generator` (garis hijau), dan titik turunnya kembali ke baseline berimpit persis saat `load-generator` dihentikan.
  2. **Kesamaan Magnitudo Kuantitatif ($\Delta$ Core):** Jika kita memeriksa total pemakaian CPU host dalam satuan **core absolut** (`sum(rate(node_cpu_seconds_total{mode!="idle"}[1m]))`), selisih kenaikannya sebesar **`+0.50` core**, yang identik dengan angka `rate(container_cpu_usage_seconds_total{name="load-generator"}[1m]) ≈ 0.50` sementara seluruh container lain (`prometheus`, `grafana`, `postgres-db`, `flask-app`) tetap datar mendekati nol.
  3. **Bukti Saturasi cgroup (CPU Throttling):** Metrik `rate(container_cpu_cfs_throttled_periods_total{name=~".*load-generator.*"}[1m])` hanya melonjak pada container `load-generator`, membuktikan secara forensik kernel bahwa container inilah yang sedang menekan jatah CPU.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Mengapa `load-generator` diberi `profiles: [load]` di `compose.yaml`?**
   * Agar container pembebanan tidak pernah ikut menyala secara tidak sengaja saat operator menjalankan `docker compose up -d` normal; ia hanya aktif bila dipanggil secara eksplisit dengan `--profile load`.
2. **Mengapa `load-generator` juga dipasang `mem_limit: 64m`, `read_only: true`, dan `no-new-privileges:true`?**
   * Untuk menerapkan *safe load testing / blast-radius containment*: memastikan skrip uji beban tidak bisa menghabiskan RAM host (OOM killer) atau menulis file sampah ke disk.

---

# TRANSISI 2: Matikan Bab 7 ──► Kembali & Nyalakan Bab 6 (Portal PMB)

> ⚠️ **WAJIB DILAKUKAN SEBELUM LANJUT KE STUDI KASUS PORTAL PMB!** Matikan seluruh container Bab 7 terlebih dahulu, lalu kembali ke folder `bab-6`.

```cmd
:: 1. Pastikan masih di folder bab-7, lalu matikan stack Bab 7
docker compose down

:: 2. Pindah kembali ke direktori bab-6 (Stack Portal PMB)
cd "..\bab-6"

:: 3. Nyalakan kembali stack Portal PMB
docker compose up -d

:: 4. Tunggu ±10-15 detik, lalu pastikan seluruh 6 container Up / healthy
docker compose ps
```

---

# TAHAP 3: STUDI KASUS PORTAL PMB (SOAL 22 — FAILURE INJECTION MODE `timeout`)

## SOAL 22: Tahap B — Failure Injection Mode `timeout`

### 💻 Langkah Demonstrasi (Jalankan Berurutan di Folder `bab-6`)

```cmd
:: Langkah 22.1 — Aktifkan mode insiden 'timeout' DAN kirim 1 pendaftaran baru secara otomatis
"C:\Program Files\Git\bin\bash.exe" ./scripts/demo-incident.sh

:: Langkah 22.2 — TANPA membuka kode aplikasi, cari service PERTAMA yang mengeluarkan WARN atau ERROR di log-db
docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{') SELECT time, ev->>'service' AS service, ev->>'severity' AS severity, ev->>'event' AS event, ev->>'attempt' AS attempt, ev->>'error_code' AS error_code, ev->>'request_id' AS req_id FROM events WHERE ev->>'severity' IN ('WARN','ERROR') ORDER BY time DESC LIMIT 10;"

:: Langkah 22.3 — Rekonstruksi kronologi LENGKAP untuk Request ID insiden TERBARU (otomatis, tanpa perlu ganti REQ-XXXX)
docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{'), latest AS (SELECT ev->>'request_id' AS rid FROM events WHERE ev->>'severity'='ERROR' ORDER BY time DESC LIMIT 1) SELECT time, ev->>'service' AS service, ev->>'severity' AS severity, ev->>'event' AS event, ev->>'attempt' AS attempt, ev->>'error_code' AS error_code, ev->>'request_id' AS req_id FROM events, latest WHERE ev->>'request_id' = latest.rid ORDER BY time ASC;"

:: Langkah 22.4 — Buktikan dampaknya pada status transaksi di database operasional (app-db)
docker compose exec -T app-db psql -U pmb_admin -d pmbdb -c "SELECT public_id, status, attempt, failure_code, request_id, updated_at FROM registrations ORDER BY updated_at DESC LIMIT 3;"

:: Langkah 22.5 — Buktikan seluruh container tetap berstatus Up / healthy meski transaksi gagal!
docker compose ps
```

*(Opsional Visual Web: Buka **[http://127.0.0.1:8080/status](http://127.0.0.1:8080/status)** di Chrome untuk memperlihatkan status `FAILED` / `VERIFY-TIMEOUT` dengan `Mode insiden saat ini: timeout` yang cocok 1-ke-1 dengan hasil SQL `app-db` dan `log-db`).*

### 🔍 Bedah Anatomi Arsitektur & Alur Transaksi PMB
* **Pemisahan Database (*Fault Isolation*):** Portal PMB memisahkan `app-db` (`pmbdb` pada `app-net`) untuk data bisnis pendaftar dari `log-db` (`logdb` pada `logging-net`) untuk evidence audit.
* **Pola Asynchronous Worker:** Saat user mengirim formulir pendaftaran ke `registration-api`, API tidak memblokir browser terlalu lama—ia langsung menyimpan baris ke tabel `registrations` dengan status awal `SUBMITTED` dan mengembalikan `X-Request-ID` (*Correlation ID*). Di latar belakang, `verification-worker` mengambil baris tersebut (`PROCESSING`), memverifikasinya, dan memperbarui status akhir menjadi `VERIFIED` atau `FAILED`.
* **Mekanisme Failure Injection (`lab_control`):** Skrip `set-incident.sh timeout` mengubah nilai `incident_mode = 'timeout'` pada tabel `lab_control` di `app-db`, yang menyimulasikan kegagalan timeout dependensi saat `verification-worker` melakukan verifikasi—tanpa mematikan container mana pun.

### 👁️ Yang Ditunjukkan ke Penguji
1. **Identifikasi Service Penyebab Pertama (`Langkah 22.2`):** Tanpa membuka kode aplikasi, query `WHERE severity IN ('WARN', 'ERROR')` langsung menunjuk **`verification-worker`** sebagai service pertama dan satu-satunya yang mencatat anomali.
2. **Rekonstruksi Kronologi Lengkap (`Langkah 22.3`):** Untuk satu `request_id` yang sama, terlihat rantai kausalitas utuh secara kronologis:
   1. `registration-api` (`INFO`) -> transaksi pendaftaran diterima dan dicatat.
   2. `verification-worker` (`INFO`) -> **`verification_started`** (worker mulai memproses pendaftaran).
   3. `verification-worker` (`WARN`) -> **`verification_retry`** sebanyak **3 kali berurutan (`attempt = 1`, `2`, `3`)**.
   4. `verification-worker` (`ERROR`) -> **`dependency_timeout`** pada `attempt = 3` dengan **`error_code = VERIFY-TIMEOUT`**.
3. **Dampak Bisnis di Database Transaksi (`Langkah 22.4`):** Pada tabel `registrations` di `app-db`, baris dengan `request_id` yang sama berakhir di state **`status = FAILED`**, **`attempt = 3`**, dan **`failure_code = VERIFY-TIMEOUT`** (sebelumnya sempat tertahan di `SUBMITTED`/`PROCESSING` selama 3 siklus retry).
4. **Kontras Status Infrastruktur (`Langkah 22.5`):** `docker compose ps` menunjukkan seluruh 6 container tetap **`Up` / `healthy`**.

### 🗣️ Penjelasan Mendalam (Kata-kata Anda)
> "Studi kasus ini membuktikan kekuatan **Correlation ID (`request_id`)** pada centralized logging. Tanpa menyentuh satu baris pun kode sumber aplikasi, saya dapat membuktikan dari `logs.fluentbit` bahwa `registration-api` dan `auth-service` bekerja normal di lapisan depan, sedangkan kegagalan dimulai di **`verification-worker`**: dimulai dari `verification_started`, gagal 3 kali percobaan (`verification_retry` attempt 1, 2, 3), hingga membentur `dependency_timeout` (`VERIFY-TIMEOUT`). Jejak log ini berkorelasi 1-ke-1 dengan database transaksi `registrations` yang mencatat status akhir **`FAILED`**, padahal dari sudut pandang Docker seluruh container terlihat sehat (`Up`)."

### ❓ Pertanyaan Lanjutan (Resmi dari Soal)
* **Tanya:** *Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?*
* **Jawaban Mendalam:**
  1. **Liveness Proses $\neq$ Kebenaran Logika Bisnis:** Status `Up` pada Docker hanya mengonfirmasi bahwa **PID 1 di dalam container** (misal Gunicorn atau `python worker.py`) masih hidup di tabel proses OS dan belum keluar dengan exit code non-zero.
  2. **Keterbatasan Healthcheck Dangkal:** Healthcheck standar seperti `GET /healthz` biasanya hanya memastikan HTTP server masih mau membalas `200 OK` secara lokal, tanpa menguji apakah worker mampu menyelesaikan transaksi end-to-end ke dependensi downstream.
  3. **Contoh Kegagalan Tersembunyi Saat Container `Up`:** *Dependency timeout* (seperti insiden ini), *thread/worker deadlock*, kehabisan *database connection pool*, antrean pesan menumpuk (*queue lag*), sertifikat TLS kedaluwarsa, atau bug logika yang melempar HTTP 500.
  4. **Cara Mengukur Kesehatan Bisnis yang Benar:** Memadukan **Business SLI** (rasio transaksi `VERIFIED` vs `FAILED`, durasi pemrosesan *end-to-end*, panjang antrean `PROCESSING`) dari centralized logging dan metrics, bukan mengandalkan `docker ps` semata.

### 🎯 Kemungkinan Pertanyaan Tambahan Penguji
1. **Jika mode insiden dikembalikan ke `none` sekarang, apakah transaksi `FAILED` tadi otomatis berubah jadi `VERIFIED`?**
   * **Tidak.** Transaksi baru setelah recovery akan sukses `VERIFIED`, sedangkan transaksi lama saat insiden tetap `FAILED` karena sudah mencapai terminal state (kuota 3 retry habis). Tujuannya agar worker tidak terjebak *infinite retry loop* pada satu data rusak. Untuk memulihkan transaksi lama, diperlukan pola **Dead-Letter Queue (DLQ)** + mekanisme *controlled replay* yang **idempoten** agar tidak menimbulkan pendaftaran ganda.
2. **Apa risiko kalau retry dilakukan terlalu agresif tanpa *exponential backoff* dan *jitter*?**
   * Akan memicu ***Retry Storm / Thundering Herd***: ketika dependensi downstream sedang melambat, ratusan worker yang serentak me-retry setiap 1 detik justru akan semakin membebani dan melumpuhkan dependensi tersebut hingga benar-benar jatuh.
3. **Kenapa pada query `log-db` kita mengurutkan kronologi pakai `ORDER BY time ASC`, dan apa bedanya `time` dengan `ev->>'timestamp'`?**
   * `ev->>'timestamp'` adalah **Event Time** (waktu persis aplikasi mencatat kejadian), sedangkan kolom `time` adalah **Collector Time** (waktu Fluent Bit menerima log). Pada kondisi normal keduanya hampir sama, tetapi saat terjadi antrean buffer (*ingestion lag*), **Event Time aplikasi** lebih akurat mencerminkan urutan kausalitas kejadian bisnis.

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

| No | Bab | Folder | Perintah Inti | Poin Kunci Jawaban Mendalam |
| :-: | :---: | :---: | :--- | :--- |
| **2** | Bab 6 | `bab-6` | `SELECT pg_typeof(data)...` & `jsonb_pretty(data)` | Kolom `data` bertipe **`jsonb`** (biner, mendukung GIN index). Metadata Docker (`container_name`, `source`) di root; log aplikasi di `data->>'log'`. Jadikan `severity` field sendiri via **Filter Parser Fluent Bit** atau **Generated Column + B-Tree Index**. |
| **6** | Bab 6 | `bab-6` | `curl.exe -fsS http://127.0.0.1:2020/api/v1/health` & `/metrics` | Bandingkan **`input.records`** vs **`output.proc_records`**. Jika health OK tapi DB diam: cek `input.records` (hulu) vs **`output.retries` / `errors` / `dropped_records`** (hilir DB macet). |
| **11** | Bab 7 | `bab-7` | `docker compose ps`, `netstat -ano`, `type prometheus\prometheus.yml` | Model Pull via DNS internal `monitoring-net`. Prinsip *Least Exposure*: hanya `127.0.0.1:9090` & `3000` di host. cAdvisor `privileged: true` butuh akses cgroups/socket; **dilarang di multi-tenant/publik** karena risiko **Container Escape**. |
| **16** | Bab 7 | `bab-7` | `docker compose --profile load up -d load-generator` -> Grafana Explore -> `stop` | Limit `cpus: 0.50` (CFS quota 50ms/100ms) -> container mentok `0.50` core; CPU host naik $\frac{0.50}{20} \times 100\% = +2.5\%$. Buktikan lewat **korelasi timestamp + delta core absolut + CFS throttling**. |
| **22** | PMB | `bab-6` | `demo-incident.sh` -> query `log-db` (otomatis) -> query `app-db` `registrations` | Error pertama: **`verification-worker`** (`started` -> `retry 1..3` -> `dependency_timeout`). Status DB: **`FAILED` (`VERIFY-TIMEOUT`)**. Container `Up` hanya cek PID 1 (*liveness*), **tidak menjamin fungsi bisnis sehat**. |
