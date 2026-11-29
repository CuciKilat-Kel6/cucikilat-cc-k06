# Test Plan CuciKilat (K06)

## 1. Identitas dokumen

| Item | Keterangan |
| --- | --- |
| Proyek | CuciKilat — layanan laundry kiloan dan satuan |
| Studi kasus | K06, Tugas Besar 1 DevOps CI/CD Pipeline Jenkins |
| Peran pemilik dokumen | QA Engineer & Tech Writer |
| Branch penyusunan | `qa/test-plan` |
| Versi dokumen | 1.1 |
| Tanggal baseline | 21 November 2026 |
| Tanggal verifikasi ulang | 29 November 2026 |
| Status | 42 automated test dan lint lulus pada verifikasi ulang. Smoke test Docker lokal lulus. Stage View Jenkins menunjukkan pipeline utama hijau hingga Smoke Test dan dua skenario QA gagal–pulih. |

## 2. Tujuan pengujian

Test plan ini digunakan untuk:

1. Memastikan fitur wajib CuciKilat bekerja sesuai kebutuhan studi kasus K06.
2. Membuktikan aturan bisnis dihitung dan divalidasi di server, bukan dipercayakan kepada input browser.
3. Memetakan kebutuhan bisnis ke automated test yang dapat dijalankan ulang.
4. Menjadi acuan quality gate pada stage **Lint** dan **Test** di Jenkins.
5. Menyiapkan bukti pengujian untuk laporan dan demo kelompok.

## 3. Ruang lingkup

### 3.1 Termasuk dalam pengujian

- CRUD layanan reguler, express, dan satuan.
- Pembuatan serta perubahan order laundry.
- Perhitungan berat tagihan dan harga di server.
- Estimasi selesai layanan reguler dan express.
- Urutan status dan penguncian order yang sudah diambil.
- Pembayaran dan laporan pendapatan harian.
- Pelacakan order menggunakan kode order.
- Struk, QR pelacakan, dan perlindungan data pelanggan.
- Login petugas dan pembatasan halaman privat.
- Endpoint `GET /health` dan status koneksi database.
- Seeder, arsip layanan, dan pencegahan order ganda.
- Pemeriksaan gaya kode menggunakan Laravel Pint.
- Smoke test Docker Compose lokal untuk memeriksa kesehatan container dan koneksi aplikasi ke database.

### 3.2 Pengujian melalui Jenkins

- Build image dari `dockerfile` serta eksekusi lint dan automated test di dalam container Docker.
- Stage Jenkins `Lint` dan `Test`.
- Uji gagal–pulih pada pipeline Jenkins.
- Smoke test terhadap aplikasi hasil deploy.
- Pengujian webhook GitHub, Docker Hub, dan deployment.

Hasil smoke test Docker Compose lokal tercatat di bagian 10.3. Hasil Stage View pipeline utama dan job demo QA tercatat di bagian 10.4.

### 3.3 Alur pipeline dan arsitektur container

Job utama memproses perubahan dari `main`. Jika `Lint` atau `Test` gagal, stage berikutnya tidak dijalankan. Build yang lolos dipublikasikan ke Docker Hub dengan tag nomor build dan `latest`. Docker Compose menarik image untuk deploy sebelum Jenkins memeriksa `/health`.

```mermaid
flowchart TD
    GH["GitHub · main"] -->|Webhook push via Ngrok| C["Jenkins · Checkout"]
    C --> L["Lint · Laravel Pint"]
    L -->|Lulus| T["Test · PHPUnit dan MySQL sementara"]
    T -->|Lulus| B["Build Image"]
    B --> P["Push Docker Hub"]
    P --> H["Docker Hub · tag build dan latest"]
    H -->|Pull image| D["Deploy · Docker Compose"]
    D --> S["Smoke Test · GET /health"]
    L -->|Gagal| X["Build berhenti"]
    T -->|Gagal| X
```

Di host deploy, Docker Compose menunggu healthcheck `db` lulus sebelum memulai `app`. Aplikasi terhubung ke network `frontend` dan `backend`. MySQL hanya terhubung ke `backend` internal dan menyimpan data pada volume `db_data`.

```mermaid
flowchart LR
    U["Browser pengguna"] -->|Port host 8081 ke 80| A
    subgraph DC["Docker Compose di host deploy"]
        F["Network frontend"] --- A
        subgraph BE["Network backend internal"]
            A["app · Laravel dan Apache"] -->|db:3306| DB[("db · MySQL 8.0")]
        end
        DB ---|/var/lib/mysql| V[("Volume db_data")]
    end
```

Acuan konfigurasi: [Jenkinsfile](../Jenkinsfile), [Compose](../compose.yml), [Dockerfile](../dockerfile), dan [entrypoint](../docker/entrypoint.sh).

## 4. Aturan bisnis wajib K06

| ID | Aturan bisnis | Kriteria penerimaan | Kasus pengujian |
| --- | --- | --- | --- |
| BR-01 | Berat dibulatkan ke atas setiap 0,5 kg | 2,001 kg menjadi 2,5 kg dan 2,501 kg menjadi 3 kg | QA-LDY-003–005 |
| BR-02 | Berat minimum tagihan adalah 2 kg | Berat 0,2 kg dan berat tepat 2 kg sama-sama ditagih 2 kg | QA-LDY-001–002 |
| BR-03 | Express dikenai tambahan 50% | Total express = biaya dasar × 1,5 | QA-LDY-006 |
| BR-04 | Estimasi express satu hari | `due_at` adalah satu hari dari waktu order dibuat | QA-LDY-006 |
| BR-05 | Estimasi reguler tiga hari | `due_at` adalah tiga hari dari waktu order dibuat | QA-LDY-007 |
| BR-06 | Order berstatus `DIAMBIL` terkunci | Server menolak perubahan detail, status, dan pembayaran dengan HTTP 409 | QA-LDY-010 |
| BR-07 | Harga dihitung oleh server | Test mengirim `total = 1` dan memeriksa bahwa harga yang tersimpan sesuai berat dan tarif | QA-LDY-001–005 |

## 5. Lingkungan pengujian lokal

| Komponen | Nilai baseline |
| --- | --- |
| Sistem operasi | Windows, PowerShell |
| PHP | 8.4.14 |
| Laravel | 13.42.0 |
| Database | MariaDB/XAMPP 10.4.32 |
| Database khusus test | `cucikilat_test` |
| Test runner | PHPUnit melalui `composer test` atau `php vendor/bin/phpunit` |
| Linter | Laravel Pint melalui `composer lint` |
| Environment | `APP_ENV=testing` |

Kredensial lokal disimpan di `.env.testing`. File tersebut tidak boleh di-commit. Database testing harus berbeda dari database aplikasi karena test menggunakan `RefreshDatabase` dan dapat membuat ulang tabel.

## 6. Persiapan dan perintah pengujian

Dari root repository, pasang dependensi dan buat `.env.testing` jika belum tersedia.

```powershell
composer install
if (-not (Test-Path -LiteralPath .env.testing)) {
    Copy-Item .env.testing.example .env.testing
}
```

Nyalakan MySQL di XAMPP. Pastikan database `cucikilat_test` tersedia dan akun lokal pada `.env.testing` memiliki akses. Jika `APP_KEY` testing masih kosong, jalankan `php artisan key:generate --env=testing --no-interaction`.

```powershell
php artisan config:clear --env=testing --no-interaction
composer lint
composer test
```

Untuk melihat nama dan hasil kasus per kelompok, jalankan `--testdox`.

```powershell
php vendor/bin/phpunit --testdox tests/Feature/LaundryTest.php
php vendor/bin/phpunit --testdox tests/Feature/ReceiptTest.php
php vendor/bin/phpunit --testdox tests/Feature/LocalLoginTest.php tests/Feature/ExampleTest.php tests/Unit/ExampleTest.php
```

Untuk mengekspor laporan JUnit lokal, gunakan perintah berikut.

```powershell
php vendor/bin/phpunit --log-junit storage/logs/junit.xml
```

## 7. Matriks automated test

### 7.1 Fitur dan aturan bisnis laundry

Sumber: [LaundryTest.php](../tests/Feature/LaundryTest.php).

| ID | Skenario | Test otomatis | Hasil yang diharapkan |
| --- | --- | --- | --- |
| QA-LDY-001 | Berat 0,2 kg | `test_prices_kilograms_with_minimum_and_upward_rounding` — dataset `minimum` | Berat tagihan 2.000 gram dan total Rp14.000 |
| QA-LDY-002 | Berat tepat 2 kg | Test yang sama — dataset `exact minimum` | Berat tagihan 2.000 gram dan total Rp14.000 |
| QA-LDY-003 | Berat 2,001 kg | Test yang sama — dataset `above minimum` | Dibulatkan menjadi 2.500 gram dan total Rp17.500 |
| QA-LDY-004 | Berat tepat 2,5 kg | Test yang sama — dataset `half kilogram` | Tetap 2.500 gram dan total Rp17.500 |
| QA-LDY-005 | Berat 2,501 kg | Test yang sama — dataset `above half` | Dibulatkan menjadi 3.000 gram dan total Rp21.000 |
| QA-LDY-006 | Harga dan estimasi express | `test_express_adds_fifty_percent_and_one_day_estimate` | Total ditambah 50% dan estimasi satu hari |
| QA-LDY-007 | Estimasi reguler | `test_regular_estimate_is_three_days` | Estimasi tiga hari |
| QA-LDY-008 | Layanan satuan | `test_satuan_charges_per_item_without_kilogram_minimum` | Harga berdasarkan jumlah item tanpa minimum kiloan |
| QA-LDY-009 | Berat nol | `test_zero_weight_is_rejected_without_creating_order` | Validasi gagal dan order tidak dibuat |
| QA-LDY-010 | Ubah order yang sudah diambil | `test_picked_up_order_rejects_edits_status_and_payment_with_409` | Semua mutasi ditolak dengan HTTP 409 |
| QA-LDY-011 | Perubahan status satu langkah | `test_status_advances_one_step_and_rejects_jumps` | Status berurutan diterima, lompatan ditolak |
| QA-LDY-012 | Pengambilan sebelum pembayaran | `test_pickup_requires_payment` | Perubahan ke `DIAMBIL` ditolak |
| QA-LDY-013 | Pembayaran berulang dan laporan | `test_payment_is_idempotent_and_report_uses_payment_day` | Pembayaran tidak tercatat ganda dan laporan memakai tanggal pembayaran |
| QA-LDY-014 | CRUD dan arsip layanan | `test_service_crud_and_archiving_preserve_order_price` | Tarif order lama tidak berubah dan order tetap tersedia |
| QA-LDY-015 | Edit order dan estimasi | `test_edit_recalculates_order_from_original_received_date` | Harga dihitung ulang, estimasi tetap dari tanggal diterima |
| QA-LDY-016 | Pelacakan publik | `test_tracking_displays_progress_without_customer_phone_or_name` | Status tampil tanpa nama dan telepon pelanggan |
| QA-LDY-017 | Catatan pelanggan berisi HTML | `test_customer_notes_are_escaped_in_admin_page` | HTML di-escape dan script tidak dieksekusi |
| QA-LDY-018 | Akses halaman privat dan login | `test_private_pages_redirect_guests_and_login_works` | Tamu diarahkan ke login dan kredensial valid diterima |
| QA-LDY-019 | Password salah | `test_wrong_password_does_not_authenticate` | Login ditolak |
| QA-LDY-020 | Halaman petugas dan pencarian | `test_staff_pages_render_and_search_filters_orders` | Halaman tampil dan filter menghasilkan order yang sesuai |
| QA-LDY-021 | Health check saat DB terhubung | `test_health_reports_database_connected` | HTTP 200 dan database `connected` |
| QA-LDY-022 | Health check saat DB gagal | `test_health_returns_503_when_database_is_unavailable` | HTTP 503 dan database `disconnected` |
| QA-LDY-023 | Edit order yang sudah dibayar | `test_paid_order_detail_is_locked_with_409` | Perubahan detail ditolak dengan HTTP 409 |
| QA-LDY-024 | Input berat pada layanan satuan | `test_unused_weight_input_does_not_break_satuan_order` | Berat yang tidak digunakan tidak merusak order satuan |
| QA-LDY-025 | Seeder dijalankan ulang | `test_seeding_again_preserves_edited_prices_and_archived_services` | Harga edit dan layanan terarsip tidak ditimpa |

### 7.2 Struk, keamanan, dan pencegahan duplikasi

Sumber: [ReceiptTest.php](../tests/Feature/ReceiptTest.php).

| ID | Skenario | Test otomatis | Hasil yang diharapkan |
| --- | --- | --- | --- |
| QA-RCP-001 | Tamu membuka struk | `test_receipt_requires_staff_login` | Diarahkan ke halaman login |
| QA-RCP-002 | Struk express | `test_express_receipt_contains_itemized_amounts_and_qr_link` | Rincian harga, berat, status bayar, dan QR tampil |
| QA-RCP-003 | Struk satuan | `test_satuan_receipt_has_item_count_and_no_kilogram_charge` | Jumlah item tampil tanpa biaya kilogram |
| QA-RCP-004 | Pembulatan pecahan rupiah | `test_receipt_shows_rupiah_rounding_without_hiding_fractional_charge` | Subtotal, express, dan pembulatan dapat diaudit |
| QA-RCP-005 | Tarif layanan berubah | `test_receipt_uses_saved_order_price_even_after_service_price_changes` | Struk memakai snapshot tarif order |
| QA-RCP-006 | Cetak ulang order selesai | `test_paid_and_picked_up_order_can_still_print_receipt` | Struk tetap dapat dicetak dan status lunas tampil |
| QA-RCP-007 | Host header tidak tepercaya | `test_tracking_link_uses_configured_url_not_untrusted_host_header` | URL QR berasal dari `APP_URL` |
| QA-RCP-008 | Teks pelanggan berisi HTML | `test_customer_text_is_escaped_on_receipt` | HTML di-escape |
| QA-RCP-009 | Instruksi teknis pada struk | `test_receipt_keeps_technical_instructions_out_of_customer_view` | Instruksi internal tidak tampil ke pelanggan |
| QA-RCP-010 | Form dikirim ulang | `test_same_submission_key_returns_same_order_without_duplicate_charge` | Tidak terjadi order dan tagihan ganda |
| QA-RCP-011 | Submission key kosong | `test_missing_submission_key_does_not_create_an_order` | Validasi gagal dan order tidak dibuat |
| QA-RCP-012 | Layanan yang diarsipkan | `test_archived_service_cannot_be_used_for_new_order` | Layanan ditolak untuk order baru |

### 7.3 Login demo lokal dan pemeriksaan dasar

Sumber: [LocalLoginTest.php](../tests/Feature/LocalLoginTest.php), [Feature ExampleTest.php](../tests/Feature/ExampleTest.php), dan [Unit ExampleTest.php](../tests/Unit/ExampleTest.php).

| ID | Skenario | Test otomatis | Hasil yang diharapkan |
| --- | --- | --- | --- |
| QA-AUX-001 | Login demo dari loopback lokal | `test_local_login_is_prefilled_for_loopback_visitors` | Form lokal terisi sesuai konfigurasi |
| QA-AUX-002 | Login demo di production | `test_production_login_never_exposes_demo_credentials` | Kredensial demo tidak ditampilkan |
| QA-AUX-003 | Login demo dari alamat remote | `test_remote_visitors_do_not_receive_demo_credentials` | Kredensial demo tidak ditampilkan |
| QA-AUX-004 | Halaman utama | `test_the_application_returns_a_successful_response` | HTTP 200 |
| QA-AUX-005 | Sanity check PHPUnit | `test_that_true_is_true` | Test runner berfungsi |

Totalnya **42 kasus test**, terdiri dari 25 kasus `QA-LDY`, 12 kasus `QA-RCP`, dan 5 kasus `QA-AUX`. Method pricing pada `LaundryTest` memakai lima dataset sehingga dihitung sebagai lima kasus oleh PHPUnit.

## 8. Skenario quality gate dan pipeline

Job `Tubes1-CuciKilat/cucikilat-qa-demo` mengambil kode dari `main` dan menjalankan `Checkout`, `Lint`, serta `Test`. Parameter `DEMO` mengubah `app/Services/OrderPricing.php` sementara di workspace Jenkins. Mode `NORMAL` mengembalikan file ke versi `main` sebelum lint dan test dijalankan kembali.

| ID | Skenario | Langkah ringkas | Hasil yang diharapkan | Bukti |
| --- | --- | --- | --- | --- |
| QA-PIPE-001 | Test aturan bisnis gagal | Pilih `TEST_GAGAL` untuk mengubah sementara rumus harga express. Assertion yang sudah ada tetap memakai harga yang benar. | `Lint` hijau dan `Test` merah karena hasil harga berbeda dari ekspektasi. | Stage View dan Console Output PHPUnit |
| QA-PIPE-002 | Test kembali pulih | Jalankan ulang job demo dengan `NORMAL`. | `Lint` dan `Test` kembali hijau. | Stage View hijau dan Console Output |
| QA-PIPE-003 | Lint gagal | Pilih `LINT_GAGAL` untuk menghapus spasi sebelum `=` pada baris `$grams`. | Pint menolak format, `Lint` merah, dan eksekusi PHPUnit dilewati. | Stage View dan Console Output Pint |
| QA-PIPE-004 | Lint kembali pulih | Jalankan ulang job demo dengan `NORMAL`. | `Lint` kembali hijau dan `Test` berjalan. | Stage View hijau |
| QA-PIPE-005 | Smoke test berhasil | Pipeline memanggil `GET /health` setelah deploy | HTTP 200 dan pipeline sukses | Console log respons health |
| QA-PIPE-006 | Webhook otomatis | Push/merge melalui Pull Request tanpa menekan **Build Now** | Jenkins terpicu oleh webhook GitHub | Recent Deliveries dan riwayat build |

Jalankan job demo dengan urutan `NORMAL` → `LINT_GAGAL` → `NORMAL` → `TEST_GAGAL` → `NORMAL`. Job ini menjalankan quality gate dengan database test sementara. Build image production, push image, deploy, dan smoke test tercatat terpisah pada job utama `Tubes1-CuciKilat/cucikilat-pipeline`.

## 9. Kriteria masuk dan keluar

### 9.1 Entry criteria

- Dependency Composer sudah terpasang.
- `.env.testing` tersedia dan tidak masuk Git.
- `APP_KEY` testing sudah dibuat.
- MySQL aktif dan database `cucikilat_test` dapat diakses.
- Migrasi dan factory yang dibutuhkan tersedia.

### 9.2 Exit criteria lokal

- `composer lint` menghasilkan exit code 0.
- `composer test` menghasilkan exit code 0.
- Minimal lima automated test tersedia.
- Minimal dua automated test menguji aturan bisnis wajib.
- Tidak ada rahasia atau `.env.testing` yang masuk Git.

### 9.3 Exit criteria pipeline

- Stage `Lint` berada sebelum `Test`.
- Test dan lint dijalankan di dalam container.
- Pipeline gagal saat lint atau test gagal.
- Terdapat bukti build merah lalu hijau untuk lint dan test.
- Smoke Test memastikan permintaan ke `/health` berhasil dan respons berisi status `ok`. Untuk bukti laporan, sertakan HTTP 200 dan status database `connected` dari host deploy.

## 10. Hasil pengujian

### 10.1 Automated test

| Tanggal | Environment | Perintah | Hasil | Assertions | Durasi |
| --- | --- | --- | --- | --- | --- |
| 21 November 2026 | Lokal, Windows, PHP 8.4.14, MariaDB/XAMPP | `composer test` | **42 passed, 0 failed** | 155 | 10,243 detik |
| 29 November 2026 | Lokal, Windows, database `cucikilat_test` | `composer test` | **42 passed, 0 failed** | 155 | 6,148 detik |
| 29 November 2026 | Lokal, khusus `LaundryTest.php` | `php vendor/bin/phpunit tests/Feature/LaundryTest.php --testdox` | **25 passed, 0 failed** | 92 | Tidak dicatat |

### 10.2 Lint

| Tanggal | Environment | Perintah | Hasil |
| --- | --- | --- | --- |
| 21 November 2026 | Lokal | `composer lint` | **Passed** |
| 29 November 2026 | Lokal | `composer lint` | **Passed** |

### 10.3 Smoke test Docker Compose lokal

Pengujian dilakukan pada **27 November 2026** dari PowerShell dengan proyek Compose `cucikilat-qa`. Image yang digunakan adalah `thonifasya/cucikilat-app:latest` dan `mysql:8.0`.

| Pemeriksaan | Perintah | Hasil aktual |
| --- | --- | --- |
| Startup Compose | `docker compose -p cucikilat-qa --env-file .env.docker up -d --wait` | Kedua image berhasil diunduh. Network frontend dan backend serta volume `cucikilat-qa_db_data` berhasil dibuat. |
| Kesehatan container | `docker compose -p cucikilat-qa --env-file .env.docker ps` | `cucikilat_app` dan `cucikilat_db` berstatus `healthy`. Aplikasi dipublikasikan pada `127.0.0.1:8081`. |
| Health check aplikasi | `curl.exe -i http://127.0.0.1:8081/health` | HTTP `200 OK` dengan respons `{"status":"ok","database":"connected"}`. |

**Kesimpulan:** Smoke test Docker Compose lokal lulus. Hasil eksekusi pipeline Jenkins dicatat di bagian 10.4.

### 10.4 Hasil Jenkins

Hasil berikut berasal dari screenshot Stage View dan halaman build. Nomor build berlaku untuk job masing-masing.

| Job | Build | Hasil yang terlihat |
| --- | --- | --- |
| `cucikilat-pipeline` | #4, 23 November 2026 | Build dari `main` pada revisi `fc4937a` tercatat **Started by GitHub push**. `Checkout`, `Lint`, dan `Test` hijau. |
| `cucikilat-pipeline` | #12 dan #15, 25 dan 27 November 2026 | Ketujuh stage hijau, dari `Checkout` sampai `Smoke Test`, termasuk `Push Docker Hub` dan `Deploy`. |
| `cucikilat-pipeline` | #15, 27 November 2026 | Console Output mencatat push tag `15` selesai dengan baris digest. Pada potongan yang ditinjau, push tag `latest` baru dimulai. |
| `cucikilat-qa-demo` | #1, 27 November 2026 | Baseline `NORMAL` hijau pada `Checkout`, `Lint`, dan `Test`. |
| `cucikilat-qa-demo` | #2 → #3, 27 November 2026 | `Lint` merah pada #2. `Lint` dan `Test` hijau pada #3. Pasangan ini menjadi bukti Stage View untuk tantangan K06. |
| `cucikilat-qa-demo` | #4 → #5, 27 November 2026 | `Lint` hijau dan `Test` merah pada #4. Seluruh stage job demo kembali hijau pada #5. Pasangan ini menjadi bukti Stage View untuk uji gagal–pulih aturan bisnis. |

Pada build QA #2, kotak `Test` juga ditandai merah di Stage View. Console Output #2 diperlukan untuk mengonfirmasi apakah eksekusi PHPUnit dilewati setelah Pint gagal. Pada build QA #4, skenario menargetkan assertion `test_express_adds_fifty_percent_and_one_day_estimate`, dengan nilai yang diharapkan Rp26.250 dan hasil dari rumus demo Rp35.000. Cocokkan angka dan nama test dengan Console Output #4 sebelum mengutipnya di laporan.

## 11. Checklist bukti laporan

Status di bawah didasarkan pada konfigurasi proyek, hasil pengujian lokal, dan lampiran yang sudah ditinjau. Nomor gambar merujuk ke laporan Word/PDF kelompok.

- [x] Daftar test dan aturan bisnis yang diuji.
- [x] Hasil test lokal 42/42 lulus dengan 155 assertions. Pengujian khusus `LaundryTest.php` lulus 25/25 dengan 92 assertions.
- [x] Hasil lint lokal lulus.
- [x] Hasil smoke test Docker Compose lokal lulus berdasarkan output `ps` dan `/health`.
- [x] Diagram pipeline dan arsitektur container pada bagian 3.3 (Gambar 1–2).
- [x] Screenshot Stage View tujuh stage hijau pada job utama #12 dan #15 (Gambar 5).
- [x] Potongan Console Output yang menunjukkan tag `15` berhasil dipush (Gambar 6).
- [x] Screenshot Stage View uji Test gagal–pulih pada job QA #4 → #5 (Gambar 11).
- [x] Screenshot Stage View uji Lint gagal–pulih pada job QA #2 → #3 (Gambar 13).
- [ ] GitHub Recent Deliveries untuk event `push` yang cocok dengan build Jenkins (Gambar 3). Snapshot build utama #4 sudah menunjukkan pemicu GitHub dari sisi Jenkins.
- [ ] Screenshot Jenkins Credentials dengan nilai rahasia tersembunyi (Gambar 4).
- [ ] Baris digest tag `latest` dari build utama #15 dan screenshot tag `15` yang cocok di Docker Hub (Gambar 6–7).
- [ ] Output `docker compose ps` dari host deploy Jenkins, aplikasi di browser, dan respons `/health` hasil deploy (Gambar 8–10).
- [ ] Potongan Console Output job QA #4 untuk assertion harga express dan job QA #2 untuk pelanggaran Pint serta status `Test` (Gambar 12 dan 14).
- [ ] Ringkasan PHPUnit dari Console Output Jenkins atau artefak JUnit.
- [ ] Tautan Pull Request QA/Tech Writer setelah PR dibuat.

Kontribusi dokumentasi pada branch `qa/test-plan` tercatat di commit `876682a` (test plan awal) dan `b99bf7d` (smoke test Docker lokal). Akses Ngrok dan akun khusus dosen dicantumkan pada laporan pengumpulan resmi. Samarkan password, token, isi kredensial, dan nilai file `.env` pada bukti yang dibagikan.

## 12. Risiko dan mitigasi

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| Test memakai database aplikasi | Data aplikasi dapat terhapus oleh `RefreshDatabase` | Gunakan database terpisah `cucikilat_test` |
| MySQL aktif tetapi handshake macet | Test timeout | Restart MySQL XAMPP dan uji koneksi sebelum test |
| Kredensial testing salah | Semua feature test gagal dengan kode 1045 | Sesuaikan `.env.testing` lokal, jangan commit credential |
| `APP_KEY` testing kosong | Feature test gagal saat memakai enkripsi/session | Jalankan `php artisan key:generate --env=testing` |
| Bukti baru dikumpulkan pada akhir proyek | Build merah–hijau atau log dapat hilang | Simpan screenshot dan nomor build segera setelah pengujian |
| Perubahan untuk demo terbawa ke pipeline utama | Pipeline utama dapat gagal atau merilis perubahan yang keliru | Terapkan perubahan sementara di workspace job demo QA |
