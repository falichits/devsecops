# CHEATSHEET LENGKAP UJIAN PRAKTIK DEVSECOPS (BAB 6 – 7 & STUDI KASUS PORTAL PMB)

**Mata Kuliah:** Workshop DevOps / DevSecOps — D4 Teknik Informatika PENS 2026  
**Dosen Penguji:** Dr. Ferry Astika Saputra, S.T., M.Sc. (`@Ferry`)  
**Format Ujian:** 1 Paket (5 Soal) • Durasi ±25 Menit • Open Cheatsheet & Dokumentasi Resmi • Live Demo di Lab Sendiri  

---

## Peta Distribusi Paket Soal (Paket A – E)

| Paket | Bab 6 — Centralized Logging | Bab 7 — Monitoring Resource | Studi Kasus — Portal PMB | Tingkat Kemudahan |
| :---: | :---: | :---: | :---: | :--- |
| **Paket A** | **Soal 1**, **Soal 5** | **Soal 13**, **Soal 17** | **Soal 21** | Cepat & Visual (Baseline Normal) |
| **Paket B** | **Soal 2**, **Soal 6** | **Soal 11**, **Soal 16** | **Soal 22** | Menengah (Load Test & Timeout Incident) |
| **Paket C** | **Soal 3**, **Soal 8** | **Soal 14**, **Soal 18** | **Soal 23** | Menengah (Redaction Canary & Recovery) |
| **Paket D** | **Soal 4**, **Soal 9** | **Soal 12**, **Soal 15** | **Soal 24** | Teknis (Promtool Unit Test & DB Down) |
| **Paket E** | **Soal 7**, **Soal 10** | **Soal 19**, **Soal 20** | **Soal 25** | Analitis (SHA256 Evidence, TSDB & Audit) |

---

## Panduan Cepat Kredensial & Transisi Port (Anti-Bentrok)

Agar tidak terjadi error `Bind for ... port is already allocated`, selalu matikan stack bab sebelumnya sebelum menyalakan stack bab lain, atau perhatikan pemetaan nama service berikut:

### 1. Perintah Pindah Stack (Windows CMD / PowerShell)
```powershell
# Menyalakan Bab 6 / Portal PMB (Matikan Bab 7 dulu)
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-7"
docker compose down
cd "..\bab-6"
docker compose up -d

# Menyalakan Bab 7 Monitoring (Matikan Bab 6 dulu)
cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-6"
docker compose down
cd "..\bab-7"
docker compose up -d
```

### 2. Tabel Nama Service & Kredensial Lab Anda

| Lingkungan Lab | Service Database | Nama DB | User Admin | User Aplikasi / Ingest | Port Lokal (Host) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Stack Bab 6 / Portal PMB** (`new\bab-6`) | `log-db` (Log)<br>`app-db` (Transaksi) | `logdb`<br>`pmbdb` | `log_admin`<br>`pmb_admin` | `fluentbit_writer`<br>`pmb_app` | Web PMB: `127.0.0.1:8080`<br>Fluent Bit Forward: `127.0.0.1:24224`<br>Fluent Bit Metrics: `127.0.0.1:2020` |
| **Stack Bab 6 Cheatsheet Murni** *(Jika pakai nama modul)* | `postgres-db` | `labdb` | `labadmin` / `labuser` | `fluentbit_user` | Fluent Bit Forward: `127.0.0.1:24224`<br>Fluent Bit Metrics: `127.0.0.1:2020` |
| **Stack Bab 7 Monitoring** (`new\bab-7`) | `postgres-db` | `labdb` | `labuser` (`labpass123`) | `grafana_reader` | Prometheus: `http://localhost:9090`<br>Grafana: `http://localhost:3000` (`admin` / `admin123`)<br>cAdvisor: `http://localhost:8081`<br>Flask App: `http://localhost:5000` |

> **Catatan Penting:** Pada perintah Bab 6 di bawah, disediakan **Perintah Lab Anda (`log-db` / `log_admin` / `logdb`)** yang langsung jalan di folder `new\bab-6`, serta catatan padanannya jika memakai stack cheatsheet murni (`postgres-db` / `labadmin` / `labdb`).

---

# Bagian 1: Kunci Jawaban & Panduan Demonstrasi Bab 6 (Centralized Logging)

---

## Soal 1: Alur Log End-to-End *(Paket A)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  docker compose ps --all
  docker compose config
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Tunjukkan container penghasil log (`auth-service`, `registration-api`, `verification-worker` atau `generator-*`) berstatus **Up/Exited(0)**.
  * Tunjukkan `fluent-bit` aktif memetakan port `127.0.0.1:24224->24224/tcp` dan `127.0.0.1:2020->2020/tcp`.
  * Tunjukkan database `log-db` (`postgres:16-alpine`) berstatus **Up (healthy)** di jaringan internal `logging-net` **tanpa** mengekspos port `5432` ke host.
* 🗣️ **Penjelasan Alur (Kata-kata Anda):**
  > "Satu baris log dimulai dari aplikasi/generator yang menulis JSON ke `stdout` atau `stderr`. Proses tersebut ditangkap oleh **Docker Engine di host** menggunakan `fluentd logging driver`, lalu dikirim melalui protokol Forward TCP ke `127.0.0.1:24224` milik container Fluent Bit. Di dalam Fluent Bit, event masuk ke blok `[INPUT] forward`, melewati parser/filter dan disimpan sementara di buffer memori/filesystem (`flb-storage`), kemudian plugin `[OUTPUT] pgsql` mengirimkannya lewat jaringan internal `logging-net` menggunakan koneksi TCP ke `log-db:5432` untuk di-INSERT sebagai baris pada tabel `logs.fluentbit`."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Apa yang terjadi jika `fluentd-address` diganti menjadi `fluent-bit:24224`?*
  * **Jawaban:** Container aplikasi akan **gagal start** (jika `fluentd-async: "false"`) atau **gagal mengirim log** dengan error *lookup fluent-bit: no such host*. Penyebabnya adalah `logging driver` dieksekusi oleh **Docker Daemon di OS Host**, bukan dari dalam network namespace container. OS Host tidak mengenali DNS internal Docker Compose (`fluent-bit`), sehingga wajib menggunakan alamat loopback host `127.0.0.1:24224`.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa fungsi opsi `fluentd-async: "true"` pada `compose.yaml`?*
     * **Jawab:** Agar pengiriman log bersifat *non-blocking* di latar belakang. Jika Fluent Bit sedang mati atau belum siap saat aplikasi start, container aplikasi tetap bisa menyala dan tidak ikut hang/crash menunggu collector siap.
  2. **Tanya:** *Mengapa aplikasi container menulis log ke `stdout`, bukan menulis langsung ke file `.log` di dalam container?*
     * **Jawab:** Sesuai prinsip *Twelve-Factor App*, container bersifat *ephemeral* (mudah dihapus dan dibuat ulang). Jika disimpan di filesystem lokal container, log akan hilang saat container dihapus, membebani layer writable container, dan membuat aplikasi terikat (*tightly coupled*) dengan mekanisme rotasi/penyimpanan log.
  3. **Tanya:** *Mengapa port `24224` di-bind ke `127.0.0.1:24224:24224`, bukan `0.0.0.0:24224:24224`?*
     * **Jawab:** Agar port ingestion Fluent Bit hanya menerima log dari Docker Daemon lokal di mesin itu sendiri, sehingga pihak luar di jaringan LAN/Wi-Fi yang sama tidak bisa menyuntikkan log palsu (*log injection/spoofing*) ke collector kita.

---

## Soal 2: Verifikasi Record dan JSONB *(Paket B)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Distribusi jumlah log per tag
  docker compose exec log-db psql -U log_admin -d logdb -c "SELECT tag, COUNT(*) AS total FROM logs.fluentbit GROUP BY tag ORDER BY total DESC;"

  # 2. Verifikasi tipe data kolom 'data'
  docker compose exec log-db psql -U log_admin -d logdb -c "SELECT pg_typeof(data), COUNT(*) FROM logs.fluentbit GROUP BY pg_typeof(data);"

  # 3. Lihat isi mentah 1 record JSONB
  docker compose exec log-db psql -U log_admin -d logdb -c "SELECT id, tag, time, jsonb_pretty(data) FROM logs.fluentbit ORDER BY time DESC LIMIT 1;"
  ```
  *(Catatan: Jika menggunakan stack cheatsheet murni, ganti `log-db -U log_admin -d logdb` menjadi `postgres-db -U labadmin -d labdb`).*
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Hasil `pg_typeof(data)` bernilai **`jsonb`**.
  * Tunjukkan struktur JSON: metadata bawaan Docker (`container_id`, `container_name`, `source`) berada di level root `data`, sedangkan pesan dari aplikasi berada pada key `data->>'log'` (atau field terstruktur seperti `service`, `event`, `level`, `request_id` jika sudah diparse oleh parser JSON Fluent Bit).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Seluruh payload log disimpan ke kolom `data` dengan tipe **JSONB** (*Binary JSON*). Docker fluentd driver membungkus output aplikasi dengan metadata `container_name`, `container_id`, dan `source` (`stdout`/`stderr`). Karena disimpan sebagai JSONB, kita tidak kehilangan fleksibilitas schema ketika tiap service memiliki atribut tambahan yang berbeda, namun tetap bisa diindeks secara cepat menggunakan **GIN Index**."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Bagaimana membuat `severity` bisa di-query sebagai field tersendiri?*
  * **Jawaban:** Ada 3 pendekatan bertingkat:
    1. **Di level Query / View:** Mengekstrak langsung dengan operator teks JSON PostgreSQL `data->>'severity'` (atau `COALESCE(data->>'severity', data->>'level')`).
    2. **Di level Pipeline Fluent Bit:** Menambahkan `[PARSER]` JSON dan `[FILTER] parser` dengan `Key_Name log` dan `Reserve_Data On`, sehingga JSON dari dalam string `log` dipromosikan menjadi key top-level di dalam kolom `data` JSONB.
    3. **Di level Tabel Database (Paling Optimal):** Menambahkan **Generated Column** bertipe `TEXT` dan memasang B-Tree Index:
       ```sql
       ALTER TABLE logs.fluentbit ADD COLUMN severity TEXT GENERATED ALWAYS AS (data->>'severity') STORED;
       CREATE INDEX idx_fluentbit_severity ON logs.fluentbit(severity);
       ```
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa bedanya tipe data `JSON` biasa dengan `JSONB` di PostgreSQL?*
     * **Jawab:** `JSON` menyimpan teks mentah apa adanya (insert sedikit lebih cepat, tapi setiap kali query harus mem-parsing ulang teks dan tidak mendukung GIN index penuh). `JSONB` mendekomposisi JSON ke format biner terstruktur saat insert (sedikit overhead saat tulis, tetapi query jauh lebih cepat, menghapus spasi/key duplikat, dan mendukung indeks **GIN** untuk operator `@>` atau `?`).
  2. **Tanya:** *Apa perbedaan operator `->` dan `->>` pada PostgreSQL?*
     * **Jawab:** Operator `->` mengembalikan nilai yang masih bertipe objek/elemen **JSON/JSONB** (masih ada tanda kutipnya jika string), sedangkan `->>` mengekstrak nilainya langsung menjadi tipe **TEXT** biasa sehingga bisa langsung dibandingkan di klausa `WHERE`, `GROUP BY`, atau di-casting ke integer.
  3. **Tanya:** *Apa guna `CREATE INDEX idx_fb_data ON logs.fluentbit USING GIN(data);`?*
     * **Jawab:** GIN (*Generalized Inverted Index*) mengindeks seluruh pasangan key-value di dalam dokumen JSONB, sehingga pencarian containment seperti `WHERE data @> '{"severity":"ERROR"}'` tidak perlu melakukan *Sequential Scan* ke seluruh baris tabel.

---

## Soal 3: Konfigurasi Output PostgreSQL *(Paket C)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Tampilkan konfigurasi Fluent Bit
  Get-Content fluent-bit\fluent-bit.conf

  # 2. Tampilkan search_path akun ingest Fluent Bit
  docker compose exec log-db psql -U fluentbit_writer -d logdb -c "SHOW search_path;"
  ```
  *(Pada stack cheatsheet murni: user adalah `fluentbit_user` dan db `labdb`).*
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Di `fluent-bit/fluent-bit.conf` bagian `[OUTPUT] Name pgsql`, parameter yang diatur hanya `Table fluentbit` tanpa parameter `Schema`.
  * Hasil `SHOW search_path;` pada akun ingest menampilkan **`logs`** (atau `logs, public`).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Pada Fluent Bit 4.2, plugin output `pgsql` menulis ke nama tabel yang ditentukan pada parameter `Table fluentbit` tanpa menyertakan prefix schema di konfigurasi Fluent Bit. Fluent Bit tahu harus menulis ke schema `logs` karena saat inisialisasi database (`01-init`), role `fluentbit_writer` telah dikonfigurasi menggunakan `ALTER ROLE fluentbit_writer SET search_path = logs;` sehingga setiap koneksi dari user tersebut otomatis mengarah ke schema `logs`."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Muncul galat `relation fluentbit does not exist`. Apa saja yang Anda periksa?*
  * **Jawaban:** Urutan diagnosis sistematis:
    1. **Database tujuan (`Database`):** Pastikan Fluent Bit terkoneksi ke nama DB yang benar (`logdb` / `labdb`), bukan ke DB default `postgres`.
    2. **Keberadaan Tabel & Schema:** Cek dengan akun admin `\dt logs.*` apakah skrip init di `/docker-entrypoint-initdb.d` benar-benar sudah jalan (skrip init hanya jalan saat volume `pg-data` pertama kali dibuat kosong).
    3. **`search_path` Role:** Cek `SHOW search_path;` menggunakan akun ingest Fluent Bit. Jika nilainya masih `"$user", public`, maka PostgreSQL mencari `public.fluentbit` yang memang tidak ada.
    4. **Hak Akses (`Privilege`):** Pastikan akun ingest diberi `GRANT USAGE ON SCHEMA logs` dan `GRANT INSERT ON TABLE logs.fluentbit`. Tanpa `USAGE` pada schema, objek di dalamnya tidak terlihat.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa ketika kita mengubah skrip di folder `init/`, lalu `docker compose restart log-db`, perubahan tabel tidak muncul?*
     * **Jawab:** Image resmi PostgreSQL hanya mengeksekusi skrip di `/docker-entrypoint-initdb.d/` jika direktori data `/var/lib/postgresql/data` masih kosong. Jika volume sudah berisi database lama, skrip init dilewati. Solusinya adalah menjalankan `ALTER/CREATE` manual lewat `psql` atau mereset volume (`docker compose down -v` di lingkungan lab).
  2. **Tanya:** *Mengapa kredensial database di `fluent-bit.conf` ditulis `${FLUENTBIT_DB_PASSWORD}` bukan ditulis teks langsung?*
     * **Jawab:** Agar file konfigurasi dapat disimpan ke Git repository tanpa membocorkan password (*hardcoded secret*), dan nilai secret diinjeksikan saat runtime lewat environment container.

---

## Soal 4: Least Privilege Akun Ingest *(Paket D)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Tampilkan hak akses tabel logs.fluentbit dan schema logs
  docker compose exec log-db psql -U log_admin -d logdb -c "\dp logs.fluentbit"
  docker compose exec log-db psql -U log_admin -d logdb -c "\dn+ logs"

  # 2. Uji negatif (opsional tapi sangat meyakinkan penguji): coba SELECT/DELETE pakai akun ingest
  docker compose exec log-db psql -U fluentbit_writer -d logdb -c "DELETE FROM logs.fluentbit;"
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Pada output `\dp logs.fluentbit`, baris `fluentbit_writer=a/log_admin` hanya memiliki huruf **`a` (append / INSERT)** — tidak ada `r` (SELECT), `w` (UPDATE), `d` (DELETE), atau `D` (TRUNCATE).
  * Pada output `\dn+ logs`, `fluentbit_writer=U/log_admin` hanya memiliki huruf **`U` (USAGE)** — tidak ada `C` (CREATE objek baru).
  * Saat diuji `DELETE`, PostgreSQL menolak tegas dengan `ERROR: permission denied for table fluentbit`.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Akun `fluentbit_writer` dirancang dengan prinsip **Least Privilege** (*write-only / append-only*). Tugas collector hanyalah menyetor log baru, sehingga ia hanya diberi izin `CONNECT` ke database, `USAGE` pada schema `logs`, `INSERT` pada tabel `logs.fluentbit`, serta `USAGE, SELECT` pada sequence `id` (jika memakai `BIGSERIAL`) agar auto-increment berjalan. Ia sama sekali tidak bisa membaca, mengubah, atau menghapus log yang sudah masuk."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Apa beda dampaknya bila kredensial `fluentbit_user` bocor dibanding kredensial admin?*
  * **Jawaban:**
    * **Jika `fluentbit_user` bocor:** Ruang gerak penyerang (*blast radius*) sangat sempit. Penyerang **hanya bisa melakukan log flooding / menyuntikkan log palsu** (*integrity noise*), tetapi **TIDAK BISA mencuri/membaca isi log historis** (*confidentiality aman*, karena tanpa `SELECT`) dan **TIDAK BISA menghapus atau memalsukan log lama untuk menghilangkan jejak serangan** (*anti-forensics gagal*, karena tanpa `UPDATE/DELETE/TRUNCATE/DROP`).
    * **Jika kredensial `admin` bocor:** Terjadi **kompromi total (CIA Triad runtuh)**: penyerang bisa membaca seluruh log sensitif, memodifikasi/menghapus barang bukti forensik (*log tampering*), menjatuhkan tabel/schema, hingga membuat role baru atau menguasai seluruh instance database.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa akun ingest juga butuh izin `USAGE, SELECT` pada sequence bila tabel memakai `BIGSERIAL`?*
     * **Jawab:** Karena `BIGSERIAL` memanggil fungsi `nextval('logs.fluentbit_id_seq')` setiap kali `INSERT`. Tanpa izin `USAGE` pada sequence tersebut, perintah `INSERT` akan gagal meskipun izin `INSERT` di tabel sudah diberikan.
  2. **Tanya:** *Bagaimana hak akses yang tepat untuk akun Grafana bila ingin membaca log dari database ini?*
     * **Jawab:** Kebalikannya dari Fluent Bit: dibuatkan akun khusus `grafana_reader` yang hanya diberi `USAGE` pada schema `logs` dan **`SELECT` (read-only)** pada tabel/view log, tanpa izin `INSERT`, `UPDATE`, atau `DELETE`.

---

## Soal 5: Buffering Saat Backend Mati *(Paket A)*

* 💻 **Perintah Demonstrasi:**
  *(Jika di Git Bash / WSL bisa langsung `./scripts/test-buffering.sh`, atau jalankan step-by-step di PowerShell/CMD agar terlihat jelas oleh penguji):*
  ```powershell
  # 1. Matikan sementara database log
  docker compose stop log-db

  # 2. Picu event baru saat DB sedang mati (misal akses halaman login/health atau jalankan generator)
  curl.exe -s http://127.0.0.1:8080/login > $null
  curl.exe -s http://127.0.0.1:8080/healthz

  # 3. Tunjukkan log Fluent Bit (terlihat gagal konek & menjadwalkan retry) dan isi volume buffer disk
  docker compose logs --tail 50 fluent-bit
  docker compose exec fluent-bit ls -la /var/log/flb-storage

  # 4. Nyalakan kembali database log
  docker compose start log-db

  # 5. Tunggu ~10 detik lalu tunjukkan retry sukses & metrik dropped = 0
  curl.exe -fsS http://127.0.0.1:2020/api/v1/metrics
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Saat `log-db` mati, log `fluent-bit` menampilkan error koneksi PostgreSQL diikuti pesan **`retry in ... seconds`** (bukan crash).
  * Direktori `/var/log/flb-storage` menyimpan chunk file `.flb` di disk.
  * Setelah `log-db` dinyalakan lagi, chunk terkirim ke PostgreSQL dan nilai `dropped_records` tetap `0`.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Ketika `log-db` berhenti, pipeline tidak kehilangan log karena terdapat dua lapis buffer, dan yang bekerja menahan antrean utama di sini adalah **Filesystem Buffer Fluent Bit** (`storage.path /var/log/flb-storage` dengan `storage.type filesystem`). Fluent Bit menyimpan chunk log ke volume disk Docker, menjadwalkan *retry* berkala sesuai `Retry_Limit`, lalu segera menguras (*flush*) seluruh backlog ke PostgreSQL begitu `log-db` kembali sehat."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Mengapa kriteria PASS pengujian ini bukan "tidak ada pesan galat"?*
  * **Jawaban:** Karena dalam pengujian ketahanan (*fault-injection / chaos testing*), backend database **memang sengaja dimatikan**, sehingga munculnya log galat koneksi (`connection refused` / `could not connect to server`) justru adalah **indikasi deteksi kegagalan yang jujur dan diharapkan**. Kriteria PASS pada sistem yang *resilient* bukanlah ketiadaan error, melainkan **kemampuan sistem bertahan saat error terjadi dan pulih otomatis (*graceful recovery*) tanpa kehilangan data (`dropped_records = 0`, seluruh event backlog akhirnya tercatat di DB)**.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa bedanya buffer `memory` dengan buffer `filesystem` di Fluent Bit?*
     * **Jawab:** Buffer `memory` sangat cepat tetapi bersifat *volatile*—jika container Fluent Bit ikut restart atau terkena OOM-kill saat DB mati, seluruh antrean log di RAM hilang. Buffer `filesystem` menulis chunk ke volume persistent, sehingga walau Fluent Bit restart, antrean log tetap selamat dan lanjut dikirim saat hidup kembali.
  2. **Tanya:** *Selain buffer di Fluent Bit, apakah ada buffer lain di depannya?*
     * **Jawab:** Ada, yaitu buffer milik **Docker `fluentd` logging driver** di sisi Docker Engine (`fluentd-buffer-limit`), yang berguna bila container Fluent Bit-nya sendiri yang mati sementara.

---

## Soal 6: Monitoring Collector *(Paket B)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Cek endpoint health Fluent Bit
  curl.exe -fsS http://127.0.0.1:2020/api/v1/health

  # 2. Cek metrik internal Fluent Bit
  curl.exe -fsS http://127.0.0.1:2020/api/v1/metrics
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Endpoint `/api/v1/health` mengembalikan `ok` (HTTP 200).
  * Endpoint `/api/v1/metrics` mengembalikan JSON berisi objek `input` (`forward.0`) dan `output` (`pgsql.0`).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Fluent Bit mengekspos HTTP monitoring server internal pada port `2020`. Pada objek JSON metrik:
  > - `input.forward.0.records` & `bytes`: total jumlah baris dan ukuran byte log yang berhasil diterima dari Docker logging driver.
  > - `output.pgsql.0.proc_records` & `proc_bytes`: jumlah baris log yang **berhasil ditulis** ke tabel PostgreSQL.
  > - `output.pgsql.0.errors` & `retries`: berapa kali pengiriman ke PostgreSQL gagal dan dicoba ulang.
  > - `output.pgsql.0.retried_records`: jumlah baris log yang sempat mengalami pengiriman ulang.
  > - `output.pgsql.0.dropped_records`: jumlah baris log yang **terbuang permanen** (misal karena melewati `Retry_Limit` atau buffer penuh). Selama nilainya `0`, tidak ada kehilangan data di collector."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Health OK tetapi tabel tidak bertambah. Metric mana yang Anda lihat pertama kali?*
  * **Jawaban:** Saya membandingkan **`input.records`** terhadap **`output.proc_records`**, lalu melihat **`output.retries`**, **`output.errors`**, dan **`output.dropped_records`**:
    1. Jika **`input.records` tidak bertambah (tetap 0/stagnan)**: masalah ada di **hulu** (container generator tidak menghasilkan log, atau Docker logging driver gagal mengirim ke port `24224`, atau tag tidak cocok dengan `Match`).
    2. Jika **`input.records` naik, tetapi `proc_records` diam sementara `retries` / `errors` naik**: masalah ada di **hilir/output** (koneksi ke PostgreSQL putus, kredensial salah, tabel/permission bermasalah, atau DB terkunci) sementara data masih tertahan di buffer.
    3. Jika **`dropped_records` naik**: pengiriman gagal permanen melampaui `Retry_Limit` atau kuota buffer penuh.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Kapan endpoint `/api/v1/health` berubah menjadi tidak sehat (HTTP 500)?*
     * **Jawab:** Fluent Bit mengaitkan health check dengan ambang error output (`Health_Check On`, `HC_Errors_Count`, `HC_Retry_Failure_Count` dalam `HC_Period`). Jika error/retry failure melampaui batas dalam periode waktu tertentu, `/api/v1/health` akan mengembalikan status unhealthy, bukan sekadar memeriksa proses hidup.
  2. **Tanya:** *Apakah metrik Fluent Bit bisa di-scrape langsung oleh Prometheus?*
     * **Jawab:** Sangat bisa, melalui endpoint `/api/v1/metrics/prometheus` (atau `/api/v2/metrics/prometheus` untuk metrik berbasis OpenMetrics di Fluent Bit modern).

---

## Soal 7: Rekonsiliasi Kelengkapan Event *(Paket E)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Hitung jumlah baris log per tag/service di PostgreSQL
  docker compose exec log-db psql -U log_admin -d logdb -c "SELECT tag, COUNT(*) AS tersimpan_di_db FROM logs.fluentbit GROUP BY tag ORDER BY tag;"

  # 2. Bandingkan dengan total record yang diterima & diproses Fluent Bit
  curl.exe -fsS http://127.0.0.1:2020/api/v1/metrics
  ```
  *(Jika di lab generator 20 baris x 3 container = 60 baris per run, tunjukkan angka per generator = 20 dan total = 60, cocok dengan `input.records` dan `output.proc_records`).*
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Tabel hitungan di PostgreSQL per service/tag dibandingkan berdampingan dengan angka `input.records` dan `output.proc_records` pada Fluent Bit.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Rekonsiliasi membandingkan 3 titik pengukuran: (1) ekspektasi jumlah event yang diproduksi aplikasi/generator, (2) `input.records` yang diterima Fluent Bit, dan (3) `COUNT(*)` yang benar-benar tersimpan di PostgreSQL. Jika ketiganya sama (selisih = 0), pipeline terbukti *complete*. Jika `produced > input.records`, kehilangan terjadi sebelum collector (di Docker driver buffer). Jika `input.records > DB count`, data masih mengantre di buffer Fluent Bit (tunggu `Flush` interval) atau ter-drop di output (`dropped_records > 0`). Jika `DB count > input.records`, berarti terjadi *duplicate delivery* saat retry."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Bagaimana mendeteksi dan mencegah record ganda?*
  * **Jawaban:**
    * **Cara Mendeteksi:** Menyertakan identifier unik per event di sisi aplikasi (misal `event_id` UUID atau kombinasi `(service, request_id, sequence)`), lalu menjalankan query SQL:
      ```sql
      SELECT data->>'service' AS svc, data->>'sequence' AS seq, COUNT(*)
      FROM logs.fluentbit
      GROUP BY 1, 2
      HAVING COUNT(*) > 1;
      ```
    * **Cara Mencegah:** Karena pengiriman log jaringan umumnya bersifat ***at-least-once delivery*** (jika ACK jaringan putus setelah DB commit, Fluent Bit akan mengirim ulang chunk yang sama), pencegahan duplikasi dilakukan secara **idempoten** di konsumen/database: membuat kolom `event_id` dengan `UNIQUE INDEX` dan melakukan penulisan `INSERT ... ON CONFLICT (event_id) DO NOTHING`, atau melakukan deduplikasi saat pembacaan melalui `VIEW` dengan `SELECT DISTINCT ON (event_id)`.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa sesaat setelah generator selesai, jumlah baris di DB kadang masih 52 dari 60, lalu 5 detik kemudian baru pas 60?*
     * **Jawab:** Karena adanya parameter `Flush` (misal `Flush 1` atau `Flush 5` detik) di `[SERVICE]` Fluent Bit. Event terakhir masih berada di buffer memori menunggu siklus flush berikutnya (*eventual consistency* / *ingestion lag*).

---

## Soal 8: Redaction dengan Nilai Canary *(Paket C)*

* 💻 **Perintah Demonstrasi:**
  1. Tambahkan filter redaction di `fluent-bit/fluent-bit.conf` (sebelum `[OUTPUT]`):
     ```ini
     [FILTER]
         Name    modify
         Match   *
         Remove  secret_token
         Remove  password
     ```
     *(Atau gunakan Lua / `nest` / regex parser/rewrite untuk mengganti pola `CANARY-[A-Za-z0-9-]+` menjadi `[REDACTED]`, seperti yang sudah diterapkan di kode/pipeline PMB).*
  2. Kirim event yang memuat string sintetis canary (misal `CANARY-SECRET-999`), lalu jalankan query pencarian di PostgreSQL:
     ```powershell
     docker compose exec log-db psql -U log_admin -d logdb -c "SELECT COUNT(*) AS kebocoran_canary FROM logs.fluentbit WHERE data::text ILIKE '%CANARY-SECRET%';"
     ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Hasil query `ILIKE '%CANARY-SECRET%'` di PostgreSQL menghasilkan **`0`**, sedangkan event transaksinya sendiri tetap tercatat dengan nilai telah disensor (`[REDACTED]` atau field dihapus).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Pengujian *Canary Token* memakai nilai rahasia sintetis yang mudah dikenali—bukan password asli—untuk menguji apakah kontrol redaction bekerja efektif. Hasil query `ILIKE` bernilai `0` membuktikan token sintetis berhasil disaring sebelum mencapai tabel PostgreSQL."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Selain PostgreSQL, ke mana lagi canary itu bisa bocor?*
  * **Jawaban:** Setidaknya ada **5 titik kebocoran lain** di sepanjang jalur hidup log:
    1. **Output `stdout` Fluent Bit sendiri:** Jika `fluent-bit.conf` masih mengaktifkan `[OUTPUT] Name stdout` untuk debugging atau log level `debug`.
    2. **Filesystem Buffer Fluent Bit (`/var/log/flb-storage`):** Chunk buffer ditulis ke disk **pada tahap input sebelum beberapa tahap output**, atau sebelum difilter jika arsitektur filternya salah tempat.
    3. **Host Docker Daemon / Container Runtime Logs:** Jika ada kontainer yang memakai `json-file` driver default (`/var/lib/docker/containers/*/*-json.log`) atau argumen command line terlihat lewat `ps aux` / `docker inspect`.
    4. **Jaringan (In-Transit):** Antara aplikasi -> Fluent Bit atau Fluent Bit -> PostgreSQL jika belum memakai enkripsi **TLS** (bisa disadap lewat packet capture `tcpdump`).
    5. **Error / Dead-Letter Log & Crash Dump:** Pesan exception aplikasi atau log kegagalan parser ketika format JSON rusak sehingga gagal melewati filter berbasis key JSON.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Di mana tempat terbaik melakukan redaction: di aplikasi (producer) atau di Fluent Bit (collector)?*
     * **Jawab:** Terbaik adalah **Defense in Depth (keduanya)**: redaction primer **wajib sedekat mungkin dengan sumbernya (di aplikasi)** agar secret tidak pernah keluar ke `stdout`, buffer disk, maupun jaringan; sedangkan redaction di **Fluent Bit** berfungsi sebagai jaring pengaman (*safety net*) apabila ada developer yang tidak sengaja mencetak data sensitif.

---

## Soal 9: Kebijakan Retensi *(Paket D)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Tampilkan isi file query analisis / retensi (jika ada di queries/analysis.sql) atau struktur tabel
  docker compose exec log-db psql -U log_admin -d logdb -c "\d logs.fluentbit"

  # 2. Simulasi cek berapa baris yang berusia lebih dari 7 hari (tanpa menghapus data aktif)
  docker compose exec log-db psql -U log_admin -d logdb -c "SELECT COUNT(*) AS kandidat_hapus_7_hari, MIN(time) AS log_tertua, MAX(time) AS log_terbaru FROM logs.fluentbit WHERE time < NOW() - INTERVAL '7 days';"
  ```
  Query retensi standar:
  ```sql
  DELETE FROM logs.fluentbit WHERE time < NOW() - INTERVAL '7 days';
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Tunjukkan tipe kolom `time` pada `\d logs.fluentbit` dan indeks pada kolom `time` (`idx_fb_time`), serta jelaskan rancangan kebijakan retensi 7 hari.
* 🗣️ **Penjelasan Rancangan Retensi 7 Hari (Kata-kata Anda):**
  > "Untuk kebijakan retensi 7 hari:
  > 1. **Skala kecil/lab:** Menjalankan job terjadwal harian (`pg_cron` atau cron job terautentikasi dengan akun maintenance khusus) yang mengeksekusi `DELETE FROM logs.fluentbit WHERE time < (NOW() AT TIME ZONE 'UTC') - INTERVAL '7 days';` dalam batch kecil agar tidak mengunci tabel lama, diikuti `VACUUM`.
  > 2. **Skala produksi (Best Practice):** Menggunakan **Declarative Table Partitioning** PostgreSQL (`PARTITION BY RANGE (time)`) per hari. Untuk menghapus log yang lewat 7 hari cukup `DROP TABLE logs.fluentbit_y2026m11d20;` (atau diarsipkan dulu ke object storage S3/MinIO ber-checksum) — prosesnya instan tanpa menghasilkan *dead tuples* dan tidak membebani I/O `VACUUM`."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Kolom `time` bertipe `TIMESTAMP WITHOUT TIME ZONE`. Apa risikonya untuk retensi dan korelasi waktu?*
  * **Jawaban:**
    1. **Risiko pada Retensi (Salah Hapus Terlalu Cepat / Terlambat):** Fungsi `NOW()` mengembalikan `TIMESTAMPTZ` sesuai zona waktu sesi database (misal `Asia/Jakarta` UTC+7), sedangkan Fluent Bit menulis `time` dalam **UTC** tanpa info zona waktu. Akibatnya perbandingan `time < NOW() - INTERVAL '7 days'` meleset **7 jam**—log bisa terhapus 7 jam lebih cepat atau tertahan lebih lama, apalagi jika terjadi perubahan zona waktu sesi client atau *Daylight Saving Time (DST)*.
    2. **Risiko pada Korelasi Waktu Forensik:** Saat menggabungkan log container (UTC), log host Windows/Linux lokal (WIB/UTC+7), dan metrik Grafana, kejadian yang terjadi bersamaan terlihat terpaut 7 jam sehingga urutan sebab-akibat (*timeline incident reconstruction*) menjadi salah tafsir. Solusinya: standarkan seluruh sistem ke **UTC** dan gunakan tipe **`TIMESTAMPTZ` (`TIMESTAMP WITH TIME ZONE`)**.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa di PostgreSQL perintah `DELETE` jutaan baris tidak langsung mengecilkan ukuran pemakaian disk OS?*
     * **Jawab:** Karena arsitektur **MVCC** PostgreSQL hanya menandai baris yang dihapus sebagai *dead tuples*. Ruang tersebut hanya bisa dipakai ulang oleh PostgreSQL setelah proses `VACUUM`, dan baru dikembalikan ke OS bila dilakukan `VACUUM FULL` (yang mengunci tabel) — itulah alasan utama partisi tabel (`DROP PARTITION`) jauh lebih unggul untuk tabel log.

---

## Soal 10: Ekspor Log sebagai Evidence *(Paket E)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Buat folder reports jika belum ada
  New-Item -ItemType Directory -Force -Path reports | Out-Null

  # 2. Ekspor log rentang waktu tertentu ke CSV menggunakan \copy client-side
  docker compose exec -T log-db psql -U log_admin -d logdb -c "\copy (SELECT id, tag, time, data FROM logs.fluentbit WHERE time >= NOW() - INTERVAL '2 hours' ORDER BY time ASC) TO STDOUT WITH CSV HEADER" > reports/evidence-log.csv

  # 3. Buat nilai hash SHA-256 untuk integritas evidence
  certutil -hashfile reports\evidence-log.csv SHA256
  # (Atau di PowerShell):
  Get-FileHash reports\evidence-log.csv -Algorithm SHA256 | Format-List
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * File `reports/evidence-log.csv` berisi baris log terurut rapi dan output hash **SHA-256** 64 karakter heksadesimal.
* 🗣️ **Penjelasan Informasi Pendamping Evidence (Kata-kata Anda):**
  > "Agar ekspor log sah dan dapat direproduksi sebagai *digital evidence* (*chain of custody*), file CSV tersebut wajib disertai **Manifest Evidence** yang memuat:
  > 1. **Rentang waktu observasi (`start_time` & `end_time`) beserta Zona Waktu eksplisit (misal UTC).**
  > 2. **Query SQL persis** yang dieksekusi untuk mengekstrak data.
  > 3. **Sumber sistem/lingkungan** (nama host, nama database, versi schema/commit konfigurasi).
  > 4. **Identitas pengekspor & waktu ekspor dilakukan** (*who & when collected*).
  > 5. **Jumlah baris (`row count`) dan nilai Checksum SHA-256** agar pihak auditor dapat memverifikasi bahwa tidak ada satu karakter pun yang diubah setelah ekspor."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Kapan PostgreSQL tidak lagi cocok sebagai backend log utama?*
  * **Jawaban:** Ketika sistem memasuki skala **high-ingest & long-retention**, yaitu:
    1. **Throughput tulis sangat tinggi** (ribuan hingga puluhan ribu log/detik secara kontinu) sehingga menimbulkan overhead *Write-Ahead Log (WAL)*, lock contention, dan I/O jenuh.
    2. **Pembengkakan indeks & beban pemeliharaan:** Indeks GIN pada kolom `JSONB` membesar drastis dan proses `autovacuum` kewalahan membersihkan *dead tuples* dari rotasi retensi.
    3. **Kebutuhan *Full-Text Search* & kompresi kolumnar skala Terabyte:** PostgreSQL kurang hemat storage dibanding engine khusus log/observability seperti **Grafana Loki** (hanya mengindeks label + object storage murah), **ClickHouse** (kolumnar kompresi tinggi & analitik cepat), atau **OpenSearch / Elasticsearch** (inverted index pencarian teks penuh).
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa perbedaan perintah SQL `COPY` dengan meta-command `\copy` di `psql`?*
     * **Jawab:** `COPY ... TO '/path'` dieksekusi oleh **server PostgreSQL** (butuh hak `SUPERUSER` dan menulis ke filesystem di dalam container DB), sedangkan `\copy` dieksekusi oleh **client `psql`** yang mengalirkan data lewat koneksi standar sehingga tidak butuh hak superuser dan hasilnya bisa langsung diarahkan ke host.

---

# Bagian 2: Kunci Jawaban & Panduan Demonstrasi Bab 7 (Monitoring Resource)

---

## Soal 11: Arsitektur dan Exposure Stack *(Paket B)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-7"
  docker compose ps
  netstat -ano | findstr "LISTENING" | findstr "9090 3000 8081 9100 5000 5432"
  ```
  *(Jika dijalankan di dalam Linux / WSL 2 gunakan `ss -lntp`).*
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Di cheatsheet standar Bab 7, hanya port antarmuka pengguna **`127.0.0.1:9090` (Prometheus)** dan **`127.0.0.1:3000` (Grafana)** yang perlu diekspos ke host (dan jika di `compose.yaml` lokal Anda ada port `8081`/`9100` yang terbuka ke `0.0.0.0`, jelaskan dengan kritis bahwa praktik terbaik sesuai modul adalah menutup port exporter ke host atau membatasinya ke `127.0.0.1`).
  * Tunjukkan di `prometheus/prometheus.yml` bahwa Prometheus melakukan *scrape* ke `node-exporter:9100` dan `cadvisor:8080` menggunakan **nama service DNS internal Docker Compose** pada jaringan bridge `monitoring-net`, bukan lewat IP publik host.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Arsitektur ini menerapkan model **Pull** dan prinsip **Least Exposure**. Pengguna hanya mengakses Grafana (`:3000`) dan UI Prometheus (`:9090`). Exporter seperti `node-exporter` dan `cadvisor` tidak perlu dipublikasikan keluar host karena Prometheus berada satu jaringan internal (`monitoring-net`) dan menjangkau endpoint `/metrics` mereka secara langsung lewat internal DNS Docker (`http://node-exporter:9100/metrics` dan `http://cadvisor:8080/metrics`). Hal ini mencegah kebocoran informasi versi kernel, daftar proses, dan topologi container ke jaringan luar."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Mengapa cAdvisor memakai `privileged: true`, dan di mesin seperti apa itu tidak boleh dijalankan?*
  * **Jawaban:**
    * **Mengapa memakai `privileged: true`:** Karena cAdvisor perlu membaca metrik level rendah milik semua container langsung dari hierarki kernel cgroups (`/sys/fs/cgroup`), filesystem root (`/rootfs`), serta berkomunikasi dengan runtime socket (`/var/run/docker.sock`), yang diblokir pada container standar tanpa kapabilitas tinggi.
    * **Di mana TIDAK BOLEH dijalankan:** Dilarang keras pada **server produksi multi-tenant**, cluster bersama yang menjalankan *untrusted workload* / kode pihak ketiga, atau node yang terekspos langsung ke internet. Container dengan `privileged: true` memiliki kapabilitas penuh setara `root` di OS Host (AppArmor/seccomp nonaktif dan akses device host terbuka), sehingga bila proses cAdvisor berhasil dieksploitasi, penyerang langsung mendapatkan **Container Escape / pengambilalihan penuh atas Host**.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Jika di produksi tidak boleh `privileged: true`, apa alternatif yang lebih aman?*
     * **Jawab:** Menjalankan agen di level host secara terkontrol dengan systemd sandboxing, menggunakan metrik bawaan runtime/orchestrator (seperti `kubelet` built-in cAdvisor di Kubernetes), atau membatasi hanya kapabilitas spesifik (`cap_drop: ALL` + `cap_add: [SYS_PTRACE, DAC_READ_SEARCH]`) dengan mount *read-only* ketat tanpa `privileged: true`.
  2. **Tanya:** *Pada Docker Desktop Windows, sebenarnya metrik "host" apa yang dibaca oleh Node Exporter?*
     * **Jawab:** Yang dibaca adalah resource **Linux VM (WSL 2 utility VM)** tempat Docker Engine berjalan, bukan keseluruhan resource native OS Windows secara langsung. Batas interpretasi ini penting dicatat saat menganalisis jumlah core dan RAM.

---

## Soal 12: Validasi Rule Sebelum Dijalankan *(Paket D)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Validasi konfigurasi utama & sintaksis rule files
  docker compose run --rm --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml

  # 2. Jalankan unit test logika alert rules (jika file rules.test.yml tersedia)
  docker compose run --rm --entrypoint /bin/promtool prometheus test rules /etc/prometheus/tests/rules.test.yml
  ```
  *(Catatan: Jika folder `prometheus/tests/rules.test.yml` belum ada di `new\bab-7`, bisa juga jalankan `check rules /etc/prometheus/rules/alert_rules.yml`).*
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Output `SUCCESS: ... rule files found` pada `check config` dan `SUCCESS` pada `test rules`.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "- **`promtool check config` / `check rules`:** Membuktikan secara statis bahwa format YAML valid, referensi path file rule ada, dan sintaksis ekspresi PromQL tidak salah ketik. Namun perintah ini **TIDAK membuktikan** bahwa nama metriknya benar-benar ada di exporter, tidak membuktikan threshold-nya masuk akal, dan tidak membuktikan alert benar-benar menyala sesuai durasi `for`.
  > - **`promtool test rules`:** Melakukan *unit testing* menggunakan deret data sintetis (*mock time-series*) untuk membuktikan bahwa logika matematika PromQL, label, anotasi, dan waktu tunda `for` menghasilkan alert yang tepat pada menit evaluasi tertentu. Namun ini pun **TIDAK membuktikan** konektivitas jaringan nyata ke exporter maupun pengiriman notifikasi keluar lewat Alertmanager."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Ubah `eval_time` pada `rules.test.yml` menjadi `1m`. Apakah test masih lulus, dan mengapa?*
  * **Jawaban:** **Test akan GAGAL (`FAILED`)** jika test case mengharapkan alert `TargetDown` sudah muncul di `exp_alerts` pada menit ke-1, sementara di `input_series` target baru berubah menjadi `0` setelah scrape awal (misal `values: '1 0 0 0 0 0'` dengan `interval: 1m`) dan rule memiliki `for: 1m`.
    * *Penjelasan presisinya:* Pada `t=0m` nilai `up=1`. Pada `t=1m` nilai pertama kali terbaca `up=0` -> saat itu status alert baru masuk tahap **`Pending`** (timer `for: 1m` baru mulai dihitung pada `t=1m`). Alert baru bertransisi menjadi **`Firing`** pada `t=2m` setelah kondisi `up == 0` bertahan penuh selama 1 menit. (Sebaliknya, jika sejak `t=0m` nilainya sudah `0` terus hingga `t=1m`, barulah di `1m` durasi `for: 1m` terpenuhi). Intinya: `promtool test rules` hanya menganggap lulus pada `exp_alerts` untuk alert yang sudah **Firing**, bukan yang masih **Pending**.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa di pipeline CI/CD DevSecOps `promtool` harus dijalankan sebelum deploy ke server?*
     * **Jawab:** Karena satu kesalahan sintaksis di `prometheus.yml` atau `alert-rules.yml` akan membuat service Prometheus menolak reload atau gagal start (*bootloop* seperti yang terjadi saat quote YAML salah), yang berakibat *blind spot* total pada seluruh monitoring selama insiden.

---

## Soal 13: Status Target dan Makna `up` *(Paket A)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Query API targets Prometheus
  curl.exe -fsS http://127.0.0.1:9090/api/v1/targets

  # 2. Ringkasan rapi di PowerShell
  (Invoke-RestMethod http://127.0.0.1:9090/api/v1/targets).data.activeTargets | Select-Object scrapePool, health, lastScrape, lastError | Format-Table -AutoSize
  ```
  Dan buka browser di **[http://localhost:9090/targets](http://localhost:9090/targets)**.
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Seluruh target (`prometheus`, `node-exporter`, `cadvisor`, `flask-app`) berstatus **`up` (`health: "up"`)** dan `lastError` kosong.
* 🗣️ **Penjelasan Makna `up = 1` (Kata-kata Anda):**
  > "Metrik sintetis `up` dibuat otomatis oleh Prometheus setiap selesai melakukan *scrape*. Nilai **`up = 1`** hanya berarti satu hal spesifik: pada siklus scrape terakhir, Prometheus berhasil melakukan koneksi HTTP GET ke endpoint `/metrics` milik target sebelum batas `scrape_timeout`, menerima respons HTTP 200 OK, dan payload teks metriknya berhasil di-parse. Sebaliknya jika timeout, connection refused, atau gagal parse, Prometheus menulis `up = 0`."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Sebutkan satu kondisi ketika semua target UP tetapi pengguna terdampak, dan metric apa yang akan menunjukkannya?*
  * **Jawaban:**
    * **Contoh Kondisi:** Aplikasi web (`flask-app`) hidup normal sehingga endpoint `/metrics`-nya lancar mengembalikan HTTP 200 (`up = 1`), **tetapi koneksi dari aplikasi ke database backend putus / kredensial DB expired / query deadlock**, sehingga setiap kali pengguna mengakses fitur login atau pendaftaran, aplikasi mengembalikan **HTTP 500 Internal Server Error** atau sangat lambat (latency > 5 detik).
    * **Metric yang Menunjukkannya (Golden Signals):**
      1. **Errors:** `sum(rate(flask_http_requests_total{status=~"5.."}[5m])) / sum(rate(flask_http_requests_total[5m]))` (rasio error HTTP 5xx melonjak).
      2. **Latency:** `histogram_quantile(0.95, sum(rate(flask_http_request_duration_seconds_bucket[5m])) by (le))` (persentil p95 latency menembus SLO).
      3. **Synthetic / Blackbox Probe:** `probe_success == 0` dari Blackbox Exporter yang menguji endpoint bisnis nyata.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa `scrape_timeout` harus selalu lebih kecil daripada `scrape_interval`?*
     * **Jawab:** Agar satu siklus scrape yang macet/lambat sudah diputus sebelum jadwal scrape berikutnya dimulai, sehingga tidak terjadi penumpukan koneksi scrape paralel yang menguras goroutine/memori Prometheus maupun target.

---

## Soal 14: Counter dan `rate()` *(Paket C)*

* 💻 **Perintah Demonstrasi:**
  Buka **Prometheus UI Graph** di **[http://localhost:9090/graph](http://localhost:9090/graph)**, lalu jalankan dua tab query:
  1. Query Counter Mentah:
     ```promql
     node_cpu_seconds_total{mode="user"}
     ```
  2. Query dengan `rate()`:
     ```promql
     rate(node_cpu_seconds_total{mode="user"}[5m])
     ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Grafik `node_cpu_seconds_total` mentah selalu **naik terus secara monoton** (seperti odometer kilometer mobil, bernilai ribuan/puluhan ribu detik sejak mesin menyala).
  * Grafik `rate(...[5m])` naik-turun mengikuti beban CPU saat ini (bernilai pecahan detik CPU per detik waktu nyata, antara `0` sampai `1` per core).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "`node_cpu_seconds_total` bertipe **Counter**—nilainya hanya terus bertambah mengakumulasi total detik CPU sejak boot, dan hanya kembali ke nol bila proses/mesin restart. Membaca angka mentahnya tidak memberi tahu kita apakah **detik ini** CPU sedang sibuk atau santai. Fungsi `rate(...[5m])` menghitung rata-rata laju kenaikan *per detik* dalam jendela 5 menit terakhir ($\Delta \text{nilai} / \Delta \text{waktu}$) sekaligus **otomatis menangani *counter reset*** bila exporter sempat restart."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Sesaat setelah stack dinyalakan, query `rate(...[5m])` kosong. Mengapa?*
  * **Jawaban:** Karena `rate()` menghitung kemiringan/gradien perubahan antar titik waktu, sehingga membutuhkan **minimal 2 sampel data point** di dalam jendela waktu `[5m]` untuk series yang sama. Dengan `scrape_interval: 15s`, pada detik ke-0 hingga ke-14 baru ada 1 sampel (atau 0 sampel), sehingga selisih $\Delta v / \Delta t$ secara matematis belum bisa dihitung dan menghasilkan vektor kosong sampai scrape kedua berhasil diambil.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa bedanya `rate()` dengan `irate()` di PromQL?*
     * **Jawab:** `rate([5m])` menggunakan **seluruh sampel** pertama dan terakhir dalam jendela 5 menit sehingga menghasilkan garis tren rata-rata yang halus (*cocok untuk alerting dan grafik jangka panjang*). Sedangkan `irate([5m])` (*instant rate*) hanya menghitung dari **2 sampel paling terakhir** di ujung jendela, sehingga sangat sensitif menangkap lonjakan sesaat (*spike*), tetapi terlalu berisik (*noisy*) jika dipakai untuk alert.
  2. **Tanya:** *Kenapa pada `scrape_interval: 15s` kita disarankan memakai minimal `rate(...[1m])` (4x scrape interval), bukan `rate(...[15s])`?*
     * **Jawab:** Karena dalam jendela `15s` kemungkinan besar hanya tertangkap 1 sampel akibat sedikit jitter waktu scrape, yang membuat grafik putus-putus/kosong. Praktik terbaik Prometheus menetapkan range vector minimal **4× `scrape_interval`** (4 × 15s = `1m`) agar tetap punya ≥2 sampel walau 1 scrape sempat gagal.

---

## Soal 15: Recording Rule CPU Host *(Paket D)*

* 💻 **Perintah Demonstrasi:**
  1. Tunjukkan definisi rule (di `prometheus/rules/recording-rules.yml` atau `alert_rules.yml`):
     ```yaml
     - record: instance:node_cpu_utilisation:ratio_rate5m
       expr: 1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))
     ```
  2. Jalankan perbandingan di Prometheus UI (`http://localhost:9090/graph`) atau via API:
     * Query 1 (Recording rule dikali 100 agar persen):
       ```promql
       instance:node_cpu_utilisation:ratio_rate5m * 100
       ```
     * Query 2 (Hitung manual langsung):
       ```promql
       100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
       ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Kedua query menghasilkan angka persentase pemakaian CPU yang sama/sangat berdekatan (misal `4.82%` vs `4.85%`).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Recording rule mengevaluasi ekspresi PromQL secara periodik di latar belakang setiap `evaluation_interval` (15 detik) dan menyimpan hasilnya sebagai time-series baru bernama `instance:node_cpu_utilisation:ratio_rate5m`. Tujuannya agar ketika puluhan panel Grafana dibuka bersamaan atau dalam rentang waktu panjang (misal 7 hari), Prometheus tidak perlu menghitung ulang `rate()` atas puluhan core CPU berulang kali, melainkan langsung membaca series hasil pra-komputasi."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Jika hasil manual dan rule berbeda sedikit, apa saja penyebab yang mungkin?*
  * **Jawaban:**
    1. **Selisih Waktu Evaluasi (*Evaluation Timestamp Skew*):** Recording rule dihitung hanya setiap kelipatan `evaluation_interval: 15s` (misal pada detik `:00`, `:15`, `:30`), sehingga saat kita klik Execute pada detik `:23`, recording rule menampilkan nilai hasil hitungan detik `:15` terakhir, sedangkan query manual menghitung tepat pada detik `:23` yang mungkin sudah kemasukan sampel scrape baru.
    2. **Perbedaan Klausa Pengelompokan (`by (instance)` vs global `avg`):** Jika query manual menulis `100 - avg(rate(...)) * 100` tanpa `by (instance)` dan suatu saat terdapat lebih dari satu node, agregasinya menjadi rata-rata lintas seluruh mesin.
    3. **Presisi Floating-Point & Ekstrapolasi Batas Jendela `[5m]`:** Pergeseran batas jendela evaluasi beberapa detik mengubah sedikit faktor ekstrapolasi `rate()` di tepi sampel awal dan akhir.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa penamaan recording rule memakai format titik dua `level:metric:operations` seperti `instance:node_cpu_utilisation:ratio_rate5m`?*
     * **Jawab:** Itu konvensi resmi Prometheus: bagian 1 (`instance`) menyatakan level label agregasi yang tersisa, bagian 2 (`node_cpu_utilisation`) menyatakan metrik apa yang diukur, dan bagian 3 (`ratio_rate5m`) menyatakan satuan dan operasi fungsi yang telah diterapkan, agar orang tidak salah menerapkan `rate()` dua kali pada metrik yang sudah berupa rate.

---

## Soal 16: Load Test dan Denominator CPU *(Paket B)*

* 💻 **Perintah Demonstrasi:**
  *(Pastikan di `compose.yaml` ada service `load-generator` dengan `cpus: 0.50`, atau jalankan container beban terbatas 0.5 core di jaringan monitoring):*
  ```powershell
  # 1. Jalankan generator beban dengan batas 0.50 core CPU
  docker run -d --rm --name load-generator --cpus="0.50" --memory="64m" --read-only alpine:3.20 /bin/sh -c "while :; do :; done"
  # (Atau jika sudah ada di compose.yaml): docker compose --profile load up -d load-generator

  # 2. Amati 1-2 menit di Prometheus / Grafana, lalu jalankan query perbandingan:
  # - CPU Container (core): sum(rate(container_cpu_usage_seconds_total{name=~".*load-generator.*"}[1m]))
  # - CPU Host (%): 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
  # - Jumlah Core Host: count(node_cpu_seconds_total{mode="idle"})

  # 3. Hentikan generator setelah selesai diamati
  docker stop load-generator
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Metrik CPU container `load-generator` di cAdvisor naik dan tertahan (*throttled*) tepat di sekitar **`0.50` core** (atau `50%` dari 1 core).
  * Sementara itu, metrik CPU Host secara keseluruhan hanya naik sebesar **$\frac{0.50}{N_{\text{core}}} \times 100\%$** (misal jika VM memiliki 8 vCPU, CPU host hanya naik sekitar **`6.25%`**, atau jika 4 vCPU naik **`12.5%`**).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Perbedaan angka ini disebabkan oleh perbedaan **denominator (pembagi)**:
  > - Pada `rate(container_cpu_usage_seconds_total[1m])` tanpa pembagi, satuannya adalah **core CPU yang terpakai** (`0.50` core = `50%` dari 1 core penuh, atau `100%` dari kuota limit container itu sendiri yang memang dijatah `0.50` core).
  > - Pada CPU Host (`node_cpu_seconds_total`), `avg()` merata-ratakan seluruh logical core yang dimiliki mesin ($N$ core). Jadi beban `0.50` core dibagi dengan $N$ core host menghasilkan $\frac{0.50}{N} \times 100\%$. Memahami denominator mencegah salah baca dashboard, misalnya mengira container aman karena CPU host baru 6%, padahal container tersebut sudah 100% mentok mengalami *CPU throttling* pada limit `0.5` core-nya."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Bagaimana Anda membuktikan kenaikan CPU host berasal dari load generator, bukan proses lain?*
  * **Jawaban:** Dengan 3 bukti terukur sekaligus:
    1. **Korelasi Waktu Presisi (*Start & Stop Step Change*):** Kenaikan CPU host terjadi tepat saat `load-generator` dinyalakan (`t_start`) dan turun kembali ke baseline tepat saat `load-generator` dimatikan (`t_stop`).
    2. **Kesamaan Magnitudo Delta ($\Delta$):** Jika kita menghitung `sum(rate(node_cpu_seconds_total{mode!="idle"}[1m]))` (dalam satuan core, bukan persen), selisih kenaikannya sebesar **+0.50 core/detik**, cocok secara kuantitatif dengan `rate(container_cpu_usage_seconds_total{name=~".*load-generator.*"}[1m]) ≈ 0.50` sementara container lain tetap datar.
    3. **Bukti CPU Throttling cgroup:** Metrik `rate(container_cpu_cfs_throttled_periods_total{name=~".*load-generator.*"}[1m])` ikut naik hanya pada container `load-generator`, membuktikan dialah yang menekan jatah CPU kernel.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa di Docker Desktop Windows, cAdvisor kadang tidak menampilkan label `name="load-generator"` melainkan `id="/docker/<container_id>"`?*
     * **Jawab:** Karena pada beberapa versi Docker Desktop / cgroup v2 di WSL2, metadata nama container tidak selalu terekspos pada path cgroup standar cAdvisor. Kita dapat mencocokkannya dengan awalan Container ID dari `docker ps --no-trunc`.

---

## Soal 17: Negative Test `TargetDown` *(Paket A)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Cek kondisi awal alert (kosong / tidak ada TargetDown)
  curl.exe -fsS "http://127.0.0.1:9090/api/v1/query?query=ALERTS{alertname=%22TargetDown%22}"

  # 2. Matikan node-exporter untuk memicu kegagalan scrape
  docker compose stop node-exporter

  # 3. Cek setelah ~20 detik (terlihat alertstate="pending")
  Start-Sleep -Seconds 20
  curl.exe -fsS "http://127.0.0.1:9090/api/v1/query?query=ALERTS{alertname=%22TargetDown%22}"

  # 4. Cek setelah total >75 detik (terlihat alertstate="firing")
  Start-Sleep -Seconds 60
  curl.exe -fsS "http://127.0.0.1:9090/api/v1/query?query=ALERTS{alertname=%22TargetDown%22}"

  # 5. Pulihkan kembali node-exporter
  docker compose start node-exporter
  ```
  *(Tunjukkan juga secara visual di browser **[http://localhost:9090/alerts](http://localhost:9090/alerts)**: Hijau `Inactive` -> Kuning `Pending` -> Merah `Firing` -> kembali Hijau `Inactive`).*
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Perubahan label `alertstate` dari tidak ada (`Inactive`), menjadi **`"pending"`** sebelum 1 menit, lalu berubah menjadi **`"firing"`** setelah melewati 75 detik (`15s` deteksi scrape gagal + `60s` klausa `for: 1m`), dan hilang kembali setelah `node-exporter` dinyalakan.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Pengujian negatif (*negative testing*) membuktikan kontrol detektif kita benar-benar bereaksi saat komponen mati, bukan hanya berasumsi rule bekerja. Saat `node-exporter` dihentikan, scrape berikutnya mencatat `up{job='node-exporter'} == 0`. Alert tidak langsung *firing* melainkan masuk fase **Pending** karena ada penahan `for: 1m` untuk meredam gangguan sesaat (*flapping*). Setelah kondisi `up == 0` bertahan penuh melampaui 1 menit (total ~75 detik), state berubah menjadi **Firing**, dan otomatis *resolved* ketika target kembali `up == 1`."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Bagian mana dari alerting yang belum terbukti oleh pengujian ini?*
  * **Jawaban:** Seluruh **jalur pengiriman notifikasi hilir (*Notification Delivery Pipeline*)**, meliputi:
    1. Integrasi Prometheus ke **Alertmanager** (apakah Alertmanager hidup dan menerima payload alert).
    2. Konfigurasi **Routing, Grouping, Inhibition, Deduplication, dan Silencing** di Alertmanager.
    3. Koneksi keluar ke kanal penerima nyata (**Email SMTP, Slack, Telegram, PagerDuty, Webhook**) beserta kredensial API/token-nya.
    4. **Respon manusia & kualitas Runbook:** apakah *on-call engineer* benar-benar menerima pesan tepat waktu dan informasi di anotasi alert cukup jelas untuk menindaklanjuti insiden.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa bahayanya jika klausa `for:` dihapus (atau diset `0s`) pada semua alert?*
     * **Jawab:** Terjadi **Alert Fatigue** (kelelahan operator akibat banjir notifikasi palsu). Satu paket jaringan yang drop sesaat atau container yang sedang rolling-restart 5 detik akan langsung membangunkan tim on-call, sehingga lama-kelamaan alert diabaikan bahkan saat terjadi insiden sungguhan.

---

## Soal 18: Provisioning dan Akses Grafana *(Paket C)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Tampilkan file konfigurasi provisioning datasource & dashboard
  Get-Content grafana\provisioning\datasources\datasources.yml
  Get-Content grafana\provisioning\dashboards\dashboards.yml
  Get-Content compose.yaml | Select-String -Pattern "GF_" -Context 0,1
  ```
  Lalu buka **[http://localhost:3000](http://localhost:3000)** (login `admin` / `admin123`), buka dashboard **Workshop DevOps - Bab 6 & 7 Unified Observability**, klik **Edit** pada salah satu panel, ubah judulnya, lalu klik **Save dashboard**.
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Datasource `Prometheus` (`uid: prometheus-ds`) dan `PostgreSQL-Logs` (`uid: postgres-logs-ds`) serta dashboard langsung tersedia otomatis sejak container dibuat tanpa klik manual (*Configuration-as-Code*).
  * Saat mencoba **Save** perubahan dari UI:
    * Jika `allowUiUpdates: false` (standar ketat produksi/cheatsheet): Grafana menampilkan peringatan **"Cannot save provisioned dashboard"** (hanya mengizinkan copy JSON untuk disimpan balik ke Git).
    * Jika `allowUiUpdates: true` namun volume mount `/var/lib/grafana/dashboards:ro` (*read-only*): perubahan tidak dapat menimpa file sumber yang di-mount `:ro`, menjaga sumber kebenaran tetap pada file kode di repository.
  * Tunjukkan juga di `compose.yaml` kontrol keamanan akses: `GF_USERS_ALLOW_SIGN_UP: "false"` (dan praktik terbaik `GF_AUTH_ANONYMOUS_ENABLED: "false"`).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Provisioning memastikan datasource dan dashboard bersifat *reproducible* dan *version-controlled*. Walaupun container Grafana dihapus volumenya dan dibangun ulang di server baru, dashboard muncul identik karena definisinya dibaca dari file YAML & JSON yang di-mount *read-only* (`:ro`). Akses diamankan dengan mematikan registrasi mandiri (`GF_USERS_ALLOW_SIGN_UP=false`) dan mewajibkan login terautentikasi."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Panel menampilkan `No data` padahal query yang sama jalan di Prometheus. Apa urutan diagnosis Anda?*
  * **Jawaban:** Urutan diagnosis 6 langkah dari yang paling sering terjadi:
    1. **Rentang Waktu & Jam Browser (*Time Range & Clock Skew*):** Cek pojok kanan atas Grafana—apakah sedang memilih tanggal masa lalu/salah jam, atau jam laptop selisih jauh dengan jam container/UTC server.
    2. **Datasource Panel & UID:** Cek apakah panel menunjuk ke `uid` datasource yang benar (`prometheus-ds`), bukan ke datasource default yang berbeda.
    3. **Variabel Template Dashboard (`$instance`, `$job`, `$interval`):** Di Prometheus kita menulis label eksplisit, sedangkan di panel Grafana sering ada variabel `$instance` yang kosong atau nilainya tidak cocok.
    4. **Konektivitas Grafana -> Prometheus (`Save & Test`):** Masuk ke *Connections -> Data sources -> Prometheus -> Test* untuk memastikan `http://prometheus:9090` dengan mode `access: proxy` (server) terjangkau dari dalam container Grafana, bukan tertulis `http://localhost:9090` (yang artinya container Grafana menembak dirinya sendiri!).
    5. **`min step` / `$__rate_interval` terlalu kecil:** Jika panel memakai `rate(metric[15s])` sementara `scrape_interval` adalah `15s`, Grafana menghasilkan vektor kosong.
    6. **Inspect -> Query / Network di Grafana:** Buka *Panel -> Inspect -> Query* untuk melihat request URL mentah dan respons JSON asli yang dikembalikan Prometheus.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa bedanya `access: proxy` (Server) dengan `access: direct` (Browser) pada `datasources.yml`?*
     * **Jawab:** Pada `access: proxy`, **backend container Grafana** yang mengambil data ke `http://prometheus:9090` lewat jaringan internal Docker lalu meneruskannya ke browser kita—sehingga Prometheus tidak perlu dibuka ke publik dan kredensial datasource tidak terekspos ke browser user. Pada `access: direct`, browser user yang menembak langsung URL Prometheus.

---

## Soal 19: Cardinality dan Storage TSDB *(Paket E)*

* 💻 **Perintah Demonstrasi:**
  ```powershell
  # 1. Ambil statistik TSDB Prometheus via API
  curl.exe -fsS http://127.0.0.1:9090/api/v1/status/tsdb

  # 2. Tampilkan 10 metrik dengan jumlah time-series terbanyak secara rapi di PowerShell
  (Invoke-RestMethod http://127.0.0.1:9090/api/v1/status/tsdb).data.seriesCountByMetricName | Select-Object -First 10 | Format-Table -AutoSize
  ```
  Atau buka di browser: **[http://localhost:9090/tsdb-status](http://localhost:9090/tsdb-status)** (*Status -> TSDB Status*).
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * `headStats.numSeries` (total series aktif di memori RAM) dan tabel **`seriesCountByMetricName`** yang menunjukkan metrik dari cAdvisor/histogram (seperti `container_tasks_state`, `container_memory_failures_total`, atau bucket histogram `prometheus_http_request_duration_seconds_bucket`) mendominasi jumlah series terbanyak.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Di Prometheus, **1 kombinasi unik nama metrik + pasangan key-value label = 1 time-series tersendiri** di memori indeks *Head Block* TSDB. Perkalian silang antar label disebut **Cardinality**. Dari TSDB Status terlihat bahwa satu nama metrik saja bisa melahirkan ratusan series karena dikalikan jumlah container × core CPU × interface/mount × bucket."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Label cAdvisor mana yang layak dipertahankan, dan mana yang sebaiknya dibuang?*
  * **Jawaban:**
    * **Layak Dipertahankan (Cardinality Terukur & Berguna untuk Operasi):**
      * `name` / nama service Compose, `image` (tanpa tag sementara acak bila perlu), `instance`, `job`, serta `cpu` atau `interface` seperlunya untuk troubleshooting resource.
    * **Sebaiknya Dibuang dengan `metric_relabel_configs` (`action: labeldrop` / `drop`):**
      * Label ber-cardinality tinggi atau *ephemeral* yang berubah setiap kali container dibuat ulang dan jarang dipakai query: path `id` cgroup panjang untuk slice sistem non-container, hash container penuh yang terus berganti setiap CI job sekali jalan, label build/commit metadata sementara (`container_label_*` yang berisi timestamp/UUID), interface virtual sementara (`veth*`), atau metrik per-cgroup kosong (`name=""` untuk sub-slice systemd yang tidak relevan).
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Mengapa kita DILARANG menaruh `request_id`, `user_id`, `email`, atau `ip_address` client sebagai label Prometheus?*
     * **Jawab:** Akan memicu **Cardinality Explosion**! Jika ada 1 juta request dengan `request_id` unik, Prometheus akan membuat 1 juta time-series terpisah di RAM *Head TSDB*, yang membuat konsumsi RAM Prometheus membengkak hingga mengalami **OOM Crash**. Data berdimensi tinggi seperti `request_id` tempatnya adalah di **Log (Bab 6)** atau **Trace**, bukan di label Metric.

---

## Soal 20: Integrasi Log Bab 6 ke Grafana *(Paket E)*

* 💻 **Perintah Demonstrasi:**
  1. Jika menggunakan stack terpadu di `bab-7` (di mana `PostgreSQL-Logs` sudah terhubung) atau setelah menjalankan `./scripts/connect-bab6.sh`:
     Buka **Grafana -> Explore** (`http://localhost:3000/explore`), pilih datasource **`PostgreSQL-Logs`**, ubah mode ke **Code**, lalu jalankan SQL dengan makro waktu Grafana:
     ```sql
     SELECT
       time AS "time",
       tag,
       COALESCE(data->>'severity', data->>'level', 'INFO') AS severity,
       COALESCE(data->>'message', LEFT(data->>'log', 160)) AS message
     FROM logs.fluentbit
     WHERE $__timeFilter(time)
     ORDER BY time DESC
     LIMIT 50;
     ```
  2. Tunjukkan juga di dashboard **Unified Observability** panel CPU/Memory berdampingan dengan panel **Centralized Application Logs Stream**.
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Saat rentang waktu (*time picker*) di Grafana di-zoom pada menit terjadinya lonjakan CPU atau error, makro `$__timeFilter(time)` otomatis memfilter query SQL `WHERE time BETWEEN ... AND ...` pada jam yang persis sama.
* 🗣️ **Penjelasan Apa yang Dilakukan `connect-bab6.sh` & Kesimpulan (Kata-kata Anda):**
  > "Skrip `connect-bab6.sh` melakukan tiga hal dengan aman: (1) membuat role PostgreSQL khusus **read-only** bernama `grafana_reader` yang hanya punya hak `USAGE` di schema `logs` dan `SELECT` di tabel/view log Bab 6, (2) menyambungkan container database log Bab 6 ke network `bab7-monitoring-net` dengan alias DNS internal agar terjangkau oleh container Grafana tanpa membuka port `5432` ke host, dan (3) memverifikasi datasource PostgreSQL di Grafana. Kesimpulannya: **Metrics memberi tahu KAPAN & APA gejala yang terjadi (misal CPU/error naik pukul 11:05), sedangkan Logs memberi tahu MENGAPA hal itu terjadi pada menit yang sama**."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Script gagal dengan pesan `"Network Bab 7 belum tersedia"`. Apa artinya, dan bagaimana memperbaikinya?*
  * **Jawaban:**
    * **Artinya:** Docker network milik stack Bab 7 (misal `bab7-monitoring-net` / `bab-7_monitoring-net`) **belum dibuat di Docker Engine**, yang terjadi karena stack Bab 7 belum dinyalakan (`docker compose up -d` di folder `bab-7` belum dijalankan), atau baru saja dimatikan dengan `docker compose down` (yang ikut menghapus network Compose), atau nama project/network di `compose.yaml` berbeda dari yang dicari skrip.
    * **Cara Memperbaikinya:** Masuk ke direktori `bab-7`, jalankan `docker compose up -d`, verifikasi network sudah muncul menggunakan `docker network ls`, lalu jalankan kembali `./scripts/connect-bab6.sh`.
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa bahayanya jika di query Grafana Explore kita tidak memasang `WHERE $__timeFilter(time)` dan `LIMIT`?*
     * **Jawab:** Setiap kali dashboard auto-refresh, Grafana akan melakukan *Full Table Scan* atas seluruh riwayat log di PostgreSQL tanpa batas waktu dan menarik jutaan baris ke memori Grafana/browser sehingga membuat DB dan Grafana hang.

---

# Bagian 3: Kunci Jawaban & Panduan Studi Kasus Portal PMB (Insiden & Forensik)

> **Persiapan Stack Portal PMB:** Pastikan Anda berada di folder `new\bab-6` dan stack PMB sedang aktif (`docker compose up -d`). Semua skrip dapat dijalankan lewat **Git Bash** (`bash ./scripts/...`) atau lewat `run-lab.ps1` / perintah `curl` + `psql` di bawah ini.

---

## Soal 21: Tahap A — Baseline Transaksi Normal *(Paket A)*

* 💻 **Perintah Demonstrasi:**
  ```cmd
  cd "C:\Users\Lenovo\Downloads\kuliah pens\FILE TUGAS\Rincian Tugas\SEMESTER 5\Workshop DevOps\new\bab-6"

  :: 1. Pastikan mode insiden normal ('none') dan jalankan transaksi normal
  "C:\Program Files\Git\bin\bash.exe" ./scripts/set-incident.sh none
  "C:\Program Files\Git\bin\bash.exe" ./scripts/demo-normal.sh

  :: 2. Cek transaksi terbaru di app-db (status = VERIFIED)
  docker compose exec -T app-db psql -U pmb_admin -d pmbdb -c "SELECT public_id, status, attempt, failure_code, request_id, updated_at FROM registrations ORDER BY updated_at DESC LIMIT 3;"

  :: 3. Tampilkan kronologi log lengkap di log-db untuk transaksi normal terbaru (otomatis)
  docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{'), latest AS (SELECT ev->>'request_id' AS rid FROM events WHERE ev->>'event'='verification_completed' ORDER BY time DESC LIMIT 1) SELECT time AS collector_time, ev->>'timestamp' AS event_time, ev->>'service' AS service, ev->>'event' AS event, ev->>'severity' AS severity, ev->>'request_id' AS req_id FROM events, latest WHERE ev->>'request_id' = latest.rid ORDER BY time ASC;"
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Di `app-db` (`app.registrations`), baris transaksi baru berstatus **`VERIFIED`** dengan `error_code` kosong (`NULL`).
  * Di `log-db` (`logs.fluentbit`), terlihat jejak *end-to-end* dengan `request_id` yang sama melintasi 3 service secara berurutan:
    1. `auth-service` / `registration-api`: login & token valid -> **`registration_created`** (`PROCESSING`).
    2. `verification-worker`: mengambil antrean -> **`verification_started`** -> validasi ke `auth-service` sukses -> **`verification_completed`**.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Tahap baseline membuktikan jalur normal sebelum terjadi insiden. Satu nilai `request_id` (`Correlation ID`) menghubungkan event di `registration-api`, `auth-service`, dan proses asinkron di `verification-worker`, serta berkorelasi tepat 1-ke-1 dengan kolom `status = VERIFIED` pada database transaksi `app.registrations`."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Apa beda event time, waktu penerimaan collector, dan waktu penyimpanan database? Mana yang Anda pakai untuk kronologi?*
  * **Jawaban:**
    1. **Event Time (`data->>'timestamp'`):** Timestamp saat peristiwa benar-benar terjadi dan dicatat oleh kode aplikasi (producer).
    2. **Collector Time (`time` dari Fluent Bit):** Timestamp saat baris log diterima/diparse oleh agen Fluent Bit dari Docker logging driver (bisa terlambat beberapa milidetik/detik jika antrean driver sibuk).
    3. **Database Ingestion/Storage Time (`ingested_at` / `DEFAULT NOW()` di DB):** Timestamp saat baris benar-benar di-commit ke tabel PostgreSQL (bisa terlambat menit/jam apabila `log-db` sempat down dan log ditahan di buffer disk Fluent Bit!).
    * **Mana yang dipakai untuk kronologi:** Utama adalah **Event Time** (dengan catatan jam antar container sinkron via NTP Host dalam format UTC), dibantu nomor urut/id sebagai *tie-breaker*, dan **divalidasi silang dengan Collector/DB Time** untuk mendeteksi anomali keterlambatan pengiriman (*ingestion lag*) atau upaya pemalsuan timestamp aplikasi.

---

## Soal 22: Tahap B — Failure Injection Mode `timeout` *(Paket B)*

* 💻 **Perintah Demonstrasi:**
  ```cmd
  :: 1. Aktifkan failure injection mode 'timeout' dan kirim pendaftaran baru
  "C:\Program Files\Git\bin\bash.exe" ./scripts/demo-incident.sh

  :: 2. TANPA membuka kode aplikasi, cari service pertama yang menghasilkan WARN atau ERROR di log-db
  docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{') SELECT time, ev->>'service' AS service, ev->>'severity' AS severity, ev->>'event' AS event, ev->>'attempt' AS attempt, ev->>'error_code' AS error_code, ev->>'request_id' AS req_id FROM events WHERE ev->>'severity' IN ('WARN','ERROR') ORDER BY time DESC LIMIT 10;"

  :: 3. Rekonstruksi urutan lengkap untuk Request ID insiden TERBARU (otomatis)
  docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{'), latest AS (SELECT ev->>'request_id' AS rid FROM events WHERE ev->>'severity'='ERROR' ORDER BY time DESC LIMIT 1) SELECT time, ev->>'service' AS service, ev->>'severity' AS severity, ev->>'event' AS event, ev->>'attempt' AS attempt, ev->>'error_code' AS error_code, ev->>'request_id' AS req_id FROM events, latest WHERE ev->>'request_id' = latest.rid ORDER BY time ASC;"

  :: 4. Buktikan dampak akhirnya di database transaksi (app-db) + cek container tetap Up
  docker compose exec -T app-db psql -U pmb_admin -d pmbdb -c "SELECT public_id, status, attempt, failure_code, request_id, updated_at FROM registrations ORDER BY updated_at DESC LIMIT 3;"
  docker compose ps
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Semua container di `docker compose ps` tetap berstatus **`Up` / `healthy`**.
  * Dari query log, pendaftaran sukses diterima oleh `registration-api` (`registration_created`), namun **service pertama yang memunculkan `WARN` dan `ERROR` adalah `verification-worker`** (akibat dependensi `auth-service` mengalami perlambatan/timeout saat dipanggil worker).
  * Urutan kronologi di log sangat jelas:
    1. `verification_started` (`INFO`)
    2. `verification_retry` (`WARN`, attempt 1, 2, 3) & `dependency_timeout` (`WARN`/`ERROR`)
    3. Kegagalan akhir verifikasi (`ERROR`)
  * Dampak di tabel `app.registrations`: status transaksi berakhir pada **`FAILED`** dengan kode alasan **`VERIFY-TIMEOUT`** (atau sempat tertahan di `PROCESSING` selama proses retry berlangsung).
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Tanpa menyentuh source code, centralized log langsung mengungkap akar masalah: endpoint depan `registration-api` tampak baik-baik saja karena hanya menyimpan status awal `PROCESSING`. Kegagalan sesungguhnya terjadi di belakang layar saat `verification-worker` memvalidasi data ke dependensi internal dan membentur batas timeout berulang kali (`verification_retry` -> `dependency_timeout`), sehingga setelah batas percobaan habis, transaksi ditandai `FAILED` (`VERIFY-TIMEOUT`)."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?*
  * **Jawaban:** Karena `docker compose ps` (`Up`) hanya memeriksa **liveness proses OS** (PID 1 seperti Gunicorn atau `python worker.py` belum keluar dengan exit code), dan healthcheck dangkal (`/healthz`) sering hanya mengembalikan `"ok"` statis tanpa menguji alur ketergantungan antar-service. Proses yang masih `Up` tetap bisa gagal menjalankan fungsi bisnis akibat **timeout dependensi downstream, deadlock antrean, pool koneksi DB habis, sertifikat TLS expired, atau disk penuh**. Kesehatan bisnis harus diukur lewat **SLI berbasis hasil transaksi nyata** (rasio `VERIFIED` vs `FAILED`, *queue lag*, dan latensi *end-to-end*).
* 🎯 **Kemungkinan Pertanyaan Tambahan Penguji:**
  1. **Tanya:** *Apa bedanya Liveness Probe dengan Readiness Probe?*
     * **Jawab:** *Liveness* mengecek apakah proses macet total sehingga container perlu di-restart. *Readiness* mengecek apakah service beserta dependensinya siap melayani trafik—jika dependensi sedang bermasalah, trafik dihentikan sementara tanpa membunuh container secara membabi buta.

---

## Soal 23: Tahap C — Recovery dan Transaksi yang Gagal *(Paket C)*

* 💻 **Perintah Demonstrasi:**
  ```cmd
  :: 1. Kembalikan mode insiden ke normal ('none') dan kirim pendaftaran baru
  "C:\Program Files\Git\bin\bash.exe" ./scripts/set-incident.sh none
  "C:\Program Files\Git\bin\bash.exe" ./scripts/demo-normal.sh

  :: 2. Bandingkan transaksi baru vs transaksi saat insiden di database transaksi (app-db)
  docker compose exec -T app-db psql -U pmb_admin -d pmbdb -c "SELECT public_id, status, attempt, failure_code, request_id, updated_at FROM registrations ORDER BY updated_at DESC LIMIT 5;"
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Transaksi terbaru setelah recovery sukses menjadi **`VERIFIED`**.
  * Namun transaksi lama yang terjadi saat mode `timeout` (Tahap B) **tetap berstatus `FAILED` (`VERIFY-TIMEOUT`)** dan tidak berubah menjadi `VERIFIED` dengan sendirinya.
* 🗣️ **Penjelasan Mengapa & Usulan Strategi Retry / DLQ (Kata-kata Anda):**
  > "**Mengapa transaksi lama tetap `FAILED`:** Karena `verification-worker` hanya mengambil tugas yang berstatus antrean aktif (`PENDING`/`PROCESSING` dengan jumlah retry di bawah maksimum). Ketika pada Tahap B batas retry habis, worker mengubah state transaksi ke terminal error state (`FAILED`) agar worker tidak terjebak *infinite loop* memproses satu data rusak terus-menerus dan memblokir pendaftar lain.
  >
  > **Usulan Strategi Produksi (Controlled Retry + Dead-Letter Queue):**
  > 1. **Exponential Backoff + Jitter** untuk kegagalan transien (misal tunggu 2s, 4s, 8s + random jitter agar tidak memicu *thundering herd* ke auth-service).
  > 2. Jika melebihi `max_attempts`, pindahkan pesan ke **Dead-Letter Queue (DLQ)** / status `DEAD_LETTER` beserta alasan kegagalan dan timestamp terakhir.
  > 3. Sediakan mekanisme **Controlled Replay / Requeue** berotorisasi admin (setelah insiden terkonfirmasi pulih) yang me-reset kuota percobaan secara terbatas dan diaudit di log."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Apa risikonya jika transaksi `FAILED` diproses ulang otomatis tanpa idempotensi?*
  * **Jawaban:**
    1. **Efek Samping Ganda (*Duplicate Side-Effects*):** Pendaftar bisa dibuatkan **dua Nomor Induk / akun ganda**, kuota kursi program studi terpotong dua kali, tagihan UKT/pembayaran terdebet ganda, atau email kelulusan terkirim berkali-kali (*terutama bila pada percobaan sebelumnya sebenarnya proses di sisi downstream sempat berhasil tepat sebelum koneksi timeout putus!*).
    2. **Race Condition & Inkonsistensi State:** Dua worker bisa memproses ulang record yang sama secara bersamaan dan saling menimpa status.
    3. **Retry Storm:** Jika penyebab gagalnya adalah bug permanen (*poison pill message*), pemrosesan ulang otomatis tanpa batas akan menghabiskan CPU dan kuota koneksi database lagi.
    * *Solusi:* Wajib menerapkan **Idempotency Key** (`UNIQUE (idempotency_key)` / `request_id`) dan pengecekan *compare-and-swap* (`UPDATE ... WHERE status = 'FAILED'`).

---

## Soal 24: Tahap D — Resilience Logging Saat `log-db` Mati *(Paket D)*

* 💻 **Perintah Demonstrasi:**
  ```cmd
  :: 1. Hentikan database log (app-db tetap hidup!)
  docker compose stop log-db

  :: 2. Kirim transaksi pendaftaran baru saat log-db mati
  "C:\Program Files\Git\bin\bash.exe" ./scripts/demo-normal.sh

  :: 3. Amati retry dan penggunaan filesystem buffer di Fluent Bit
  docker compose logs --tail 30 fluent-bit
  curl.exe -fsS http://127.0.0.1:2020/api/v1/metrics
  docker compose exec fluent-bit ls -lh /var/log/flb-storage

  :: 4. Nyalakan kembali log-db dan tunggu ~10 detik agar backlog terkuras
  docker compose start log-db
  timeout /t 10 /nobreak

  :: 5. Buktikan transaksi yang dibuat saat log-db mati tadi KINI MUNCUL di log-db!
  docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT id, time, (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{') SELECT time, ev->>'request_id' AS req_id, ev->>'service' AS service, ev->>'event' AS event FROM events ORDER BY id DESC LIMIT 10;"

  :: 6. Query deteksi record ganda (duplikasi event pada request_id + service + event + attempt)
  docker compose exec -T log-db psql -U log_admin -d logdb -c "WITH events AS (SELECT (data->>'log')::jsonb AS ev FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{') SELECT ev->>'request_id' AS req_id, ev->>'service' AS svc, ev->>'event' AS evt, COALESCE(ev->>'attempt','0') AS att, COUNT(*) FROM events WHERE ev ? 'request_id' GROUP BY 1,2,3,4 HAVING COUNT(*) > 1;"
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Saat `log-db` mati, pendaftaran mahasiswa tetap **berhasil `VERIFIED`** (karena `app-db` terpisah dari `log-db` dan logging bersifat asynchronous—kegagalan sistem log tidak menjatuhkan layanan utama!).
  * Selama `log-db` mati, metrik `retries` naik dan chunk tertahan di `/var/log/flb-storage`.
  * Begitu `log-db` hidup lagi, event transaksi tersebut masuk lengkap ke `logs.fluentbit` dengan `dropped_records = 0`, dan query `HAVING COUNT(*) > 1` menunjukkan ada/tidaknya record ganda akibat retry.
* 🗣️ **Penjelasan Hasil (Kata-kata Anda):**
  > "Pemisahan `app-db` dan `log-db` ditambah `fluentd-async: true` serta filesystem buffer Fluent Bit menghasilkan *fault isolation*: matinya database log tidak menghentikan layanan pendaftaran PMB, dan evidence audit selama masa pemadaman tetap terselamatkan di disk collector lalu dikirim utuh setelah `log-db` pulih."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Apa yang terjadi bila buffer Fluent Bit mencapai batas 256 MB (`storage.total_limit_size 256M`)?*
  * **Jawaban:** Ketika total chunk di `/var/log/flb-storage` mencapai batas kuota `256 MB`, Fluent Bit mengaktifkan mekanisme **Backpressure & Pembatasan Kuota Disk** agar disk host tidak penuh (yang bisa menjatuhkan seluruh node):
    1. Fluent Bit berhenti menerima/menulis chunk baru ke storage filesystem untuk input terkait (menolak/menahan koneksi forward dari Docker logging driver).
    2. Di sisi hulu, buffer kecil milik Docker `fluentd-async` (`fluentd-buffer-limit`) akan cepat penuh; setelah penuh, **log baru akan mulai di-drop / hilang** demi menjaga aplikasi utama tidak ikut membeku (*freeze*).
    3. Chunk yang melampaui `Retry_Limit` juga akan dibuang dan tercatat menaikkan metrik **`dropped_records`**—itulah sebabnya kita wajib memasang **alert pada penggunaan kapasitas buffer & `retries`** jauh sebelum menyentuh angka 256 MB!

---

## Soal 25: Privasi, Kepercayaan, dan Kesiapan Produksi *(Paket E)*

* 💻 **Perintah Demonstrasi:**
  ```cmd
  :: 1. Periksa tidak adanya secret, password, token, atau PII (email/nama/NIK) di seluruh tabel log
  docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT COUNT(*) AS temuan_sensitif FROM logs.fluentbit WHERE data->>'log' ~* '(password|passwd|authorization|bearer|cookie|session[_-]?secret|api[_-]?key|@gmail\.com|@pens\.ac\.id|nik|ktp)';"

  :: 2. Tampilkan contoh struktur field sebuah event aplikasi (hanya memakai user_ref pseudonim, bukan nama/email)
  docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT jsonb_pretty((data->>'log')::jsonb) FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{' ORDER BY id DESC LIMIT 1;"

  :: 3. Buat / tampilkan checksum SHA-256 atas file konfigurasi aktif yang dipakai saat pengujian
  certutil -hashfile compose.yaml SHA256
  certutil -hashfile fluent-bit\fluent-bit.conf SHA256
  ```
* 👁️ **Yang Ditunjukkan ke Penguji:**
  * Hasil pencarian regex sensitif di `logs.fluentbit` adalah **`0`**.
  * Isi JSON log hanya mencatat identifier pseudonim seperti `user_ref: "USR-LAB-001"`, `program_code`, `request_id`, `status_code`, dan `duration_ms`—tanpa nama lengkap, email, maupun password/session token.
  * Hash SHA-256 dari `compose.yaml` dan `fluent-bit.conf` tercetak sebagai bukti integritas konfigurasi saat pengujian.
* 🗣️ **Penjelasan Privasi & Trust Boundary `request_id` (Kata-kata Anda):**
  > "1. **Mengapa nama dan email tidak dimasukkan ke structured log:** Sesuai prinsip **Data Minimization** dan kepatuhan pelindungan data pribadi (UU PDP / GDPR), sistem log diakses oleh banyak engineer operasi dan disimpan dalam retensi panjang di luar kontrol akses ketat database utama. Jika nama/email/password masuk ke log, database log berubah menjadi target kebocoran data pribadi (*PII breach*). Untuk investigasi, cukup mencatat **pseudonymous identifier** (`user_ref` atau `registration_id`) yang hanya bisa dipetakan ke identitas asli di `app-db` oleh pihak berwenang.
  > 2. **Cara memperlakukan `request_id` (`X-Request-ID`) dari client:** Header dari luar melintasi **untrusted boundary**, sehingga **TIDAK BOLEH langsung dipercaya mentah-mentah**. Jika dipakai tanpa validasi, penyerang bisa melakukan **Log Injection / Forgery** (menyisipkan karakter newline/JSON palsu), menabrakkan `request_id` milik orang lain untuk mengacaukan jejak audit forensik, atau mengirim string raksasa. Praktik amannya: **Edge/API Gateway membuat `request_id` internal sendiri yang tepercaya (UUID/CSPRNG)**; jika tetap ingin menerima `X-Client-Request-ID` dari luar, validasi ketat dengan regex panjang & karakter aman (`^[A-Za-z0-9_-]{8,64}$`) dan simpan di field terpisah `client_request_id`, bukan menggantikan `request_id` audit server."
* ❓ **Pertanyaan Lanjutan (Resmi dari Soal):**
  * **Tanya:** *Kontrol apa yang harus ditambahkan sebelum arsitektur serupa dipakai di produksi?*
  * **Jawaban:** Minimal **6 kontrol keamanan & operasional kritis**:
    1. **Enkripsi In-Transit & At-Rest:** Mengaktifkan **TLS / mTLS** antara Fluent Bit <-> Log Backend dan Aplikasi <-> Database, serta enkripsi disk volume.
    2. **Secret Management Sejati:** Mengganti file `.env` plaintext dengan Vault / Cloud Secret Manager / Docker/K8s Encrypted Secrets dengan rotasi kredensial berkala.
    3. **Supply Chain & Runtime Hardening:** Mem-pin image dengan **immutable `@sha256` digest**, menjalankan seluruh service sebagai **non-root**, `read_only: true` rootfs, `cap_drop: ALL`, serta pemindaian CVE/SBOM di CI gate (seperti Bab 8).
    4. **Scalable & Tamper-Evident Log Storage:** Mengganti single-instance PostgreSQL untuk volume besar dengan backend terdistribusi (Loki/OpenSearch/ClickHouse), partisi retensi otomatis, backup teruji, dan ekspor arsip audit ke **WORM / Object Lock immutable storage** agar log forensik tidak bisa dihapus bahkan oleh admin yang terkompromi.
    5. **Observability atas Pipeline Observability + Alertmanager:** Mengaktifkan pengiriman alert nyata (Alertmanager -> On-call) untuk metrik `TargetDown`, `dropped_records > 0`, buffer mendekati penuh, dan SLO error rate bisnis.
    6. **Kontrol Akses & Audit Admin (RBAC + SSO):** Menghapus akun shared `admin`, mewajibkan SSO/MFA di Grafana, serta mengaktifkan `pgaudit` untuk mencatat siapa saja yang mengakses data log produksi.

---

## Checklist Persiapan 5 Menit Sebelum Dipanggil Penguji

1. Buka **2 tab PowerShell / Git Bash**:
   * **Tab 1** berada di `...\Workshop DevOps\new\bab-6`
   * **Tab 2** berada di `...\Workshop DevOps\new\bab-7`
2. Buka **Cheatsheet ini** di browser berdampingan dengan tab dokumentasi resmi.
3. Begitu penguji menyebutkan **Paket Anda (A / B / C / D / E)**:
   * Lihat **Tabel Peta Distribusi Paket Soal** di bagian paling atas halaman ini.
   * Tekan **`Ctrl + F`** lalu ketik misal `Soal 2:` -> jalankan perintahnya -> tunjukkan hasilnya -> sampaikan penjelasan dengan kalimat santai Anda sendiri!
