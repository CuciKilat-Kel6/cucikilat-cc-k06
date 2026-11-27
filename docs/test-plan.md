# Test Plan CuciKilat (K06)

## 1. Identitas dokumen

| Item | Keterangan |
| --- | --- |
| Proyek | CuciKilat — layanan laundry kiloan dan satuan |
| Studi kasus | K06, Tugas Besar 1 DevOps CI/CD Pipeline Jenkins |
| Peran pemilik dokumen | QA Engineer & Tech Writer |
| Branch penyusunan | `qa/test-plan` |
| Versi awal | 1.0 |
| Tanggal baseline | 21 November 2026 |
| Status | Automated test, lint, dan smoke test Docker lokal lulus. Pengujian Jenkins masih menunggu eksekusi. |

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

### 3.2 Belum termasuk dalam baseline lokal

- Build image dari `dockerfile` serta eksekusi lint dan automated test di dalam container Docker.
- Stage Jenkins `Lint` dan `Test`.
- Uji gagal–pulih pada pipeline Jenkins.
- Smoke test terhadap aplikasi hasil deploy.
- Pengujian webhook GitHub, Docker Hub, dan deployment.

Hasil smoke test Docker Compose lokal tercatat di bagian 10.3. Bukti deploy melalui Jenkins dicatat setelah pipeline dijalankan.

## 4. Aturan bisnis wajib K06

| ID | Aturan bisnis | Kriteria penerimaan |
| --- | --- | --- |
| BR-01 | Berat dibulatkan ke atas setiap 0,5 kg | 2,001 kg menjadi 2,5 kg; 2,501 kg menjadi 3 kg |
| BR-02 | Berat minimum tagihan adalah 2 kg | Berat aktual di bawah 2 kg tetap ditagih sebagai 2 kg |
| BR-03 | Express dikenai tambahan 50% | Total express = biaya dasar × 1,5 |
| BR-04 | Estimasi express satu hari | `due_at` adalah satu hari dari waktu order dibuat |
| BR-05 | Estimasi reguler tiga hari | `due_at` adalah tiga hari dari waktu order dibuat |
| BR-06 | Order berstatus `DIAMBIL` tidak dapat diubah | Perubahan detail, status, dan pembayaran ditolak oleh server |
| BR-07 | Harga dihitung oleh server | Nilai total yang dikirim browser tidak digunakan |

## 5. Lingkungan pengujian lokal

| Komponen | Nilai baseline |
| --- | --- |
| Sistem operasi | Windows, PowerShell |
| PHP | 8.4.14 |
| Laravel | 13.42.0 |
| Database | MariaDB/XAMPP 10.4.32 |
| Database khusus test | `cucikilat_test` |
| Test runner | PHPUnit melalui `php artisan test` |
| Linter | Laravel Pint melalui `composer lint` |
| Environment | `APP_ENV=testing` |

Kredensial lokal disimpan di `.env.testing`. File tersebut tidak boleh di-commit. Database testing harus berbeda dari database aplikasi karena test menggunakan `RefreshDatabase` dan dapat membuat ulang tabel.

## 6. Persiapan dan perintah pengujian

```powershell
composer install
Copy-Item .env.testing.example .env.testing
php artisan key:generate --env=testing
php artisan config:clear --env=testing
composer lint
composer test
```

Untuk menghasilkan laporan JUnit:

```powershell
php artisan test --log-junit storage/logs/junit.xml
```

Pastikan MySQL aktif, database `cucikilat_test` tersedia, dan koneksi pada `.env.testing` memakai akun lokal yang memiliki akses ke database tersebut.

## 7. Matriks automated test

### 7.1 Fitur dan aturan bisnis laundry

Sumber: `tests/Feature/LaundryTest.php`.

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

Sumber: `tests/Feature/ReceiptTest.php`.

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

Sumber: `tests/Feature/LocalLoginTest.php`, `tests/Feature/ExampleTest.php`, dan `tests/Unit/ExampleTest.php`.

| ID | Skenario | Test otomatis | Hasil yang diharapkan |
| --- | --- | --- | --- |
| QA-AUX-001 | Login demo dari loopback lokal | `test_local_login_is_prefilled_for_loopback_visitors` | Form lokal terisi sesuai konfigurasi |
| QA-AUX-002 | Login demo di production | `test_production_login_never_exposes_demo_credentials` | Kredensial demo tidak ditampilkan |
| QA-AUX-003 | Login demo dari alamat remote | `test_remote_visitors_do_not_receive_demo_credentials` | Kredensial demo tidak ditampilkan |
| QA-AUX-004 | Halaman utama | `test_the_application_returns_a_successful_response` | HTTP 200 |
| QA-AUX-005 | Sanity check PHPUnit | `test_that_true_is_true` | Test runner berfungsi |

Total baseline adalah **42 kasus test**. Method pricing pada `LaundryTest` memakai lima dataset sehingga dihitung sebagai lima kasus oleh PHPUnit.

## 8. Skenario quality gate dan pipeline

Skenario berikut masih berstatus **belum dieksekusi** dan harus dilakukan setelah Jenkins tersedia.

| ID | Skenario | Langkah ringkas | Hasil yang diharapkan | Bukti |
| --- | --- | --- | --- | --- |
| QA-PIPE-001 | Test aturan bisnis gagal | Pada branch demonstrasi, ubah sementara satu expected result aturan bisnis, push, lalu jalankan pipeline | Stage `Test` merah; stage berikutnya tidak berjalan; aplikasi lama tetap aktif | Stage View dan console log |
| QA-PIPE-002 | Test kembali pulih | Kembalikan expected result yang benar dan push commit perbaikan | Pipeline hijau sampai Smoke Test | Stage View hijau dan console log |
| QA-PIPE-003 | Lint gagal | Buat pelanggaran format yang aman pada branch demonstrasi | Stage `Lint` merah dan `Test` tidak berjalan | Stage View dan output Pint |
| QA-PIPE-004 | Lint kembali pulih | Jalankan Pint, commit hasil format, lalu push | Stage `Lint` hijau dan pipeline berlanjut | Stage View hijau |
| QA-PIPE-005 | Smoke test berhasil | Pipeline memanggil `GET /health` setelah deploy | HTTP 200 dan pipeline sukses | Console log respons health |
| QA-PIPE-006 | Webhook otomatis | Push/merge melalui Pull Request tanpa menekan **Build Now** | Jenkins terpicu oleh webhook GitHub | Recent Deliveries dan riwayat build |

Perubahan yang sengaja dibuat gagal hanya untuk demonstrasi quality gate. Jangan meninggalkan kode rusak pada `main`.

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
- Smoke Test gagal apabila `/health` tidak mengembalikan HTTP 200.

## 10. Hasil baseline

### 10.1 Automated test

| Tanggal | Environment | Perintah | Hasil | Assertions | Durasi |
| --- | --- | --- | --- | --- | --- |
| 21 November 2026 | Lokal, Windows, PHP 8.4.14, MariaDB/XAMPP | `composer test` | **42 passed, 0 failed** | 155 | 10,243 detik |

### 10.2 Lint

| Tanggal | Environment | Perintah | Hasil |
| --- | --- | --- | --- |
| 21 November 2026 | Lokal | `composer lint` | **Passed** |

### 10.3 Smoke test Docker Compose lokal

Pengujian dilakukan pada **27 November 2026** dari PowerShell dengan proyek Compose `cucikilat-qa`. Image yang digunakan adalah `thonifasya/cucikilat-app:latest` dan `mysql:8.0`.

| Pemeriksaan | Perintah | Hasil aktual |
| --- | --- | --- |
| Startup Compose | `docker compose -p cucikilat-qa --env-file .env.docker up -d --wait` | Kedua image berhasil diunduh. Network frontend dan backend serta volume `cucikilat-qa_db_data` berhasil dibuat. |
| Kesehatan container | `docker compose -p cucikilat-qa --env-file .env.docker ps` | `cucikilat_app` dan `cucikilat_db` berstatus `healthy`. Aplikasi dipublikasikan pada `127.0.0.1:8081`. |
| Health check aplikasi | `curl.exe -i http://127.0.0.1:8081/health` | HTTP `200 OK` dengan respons `{"status":"ok","database":"connected"}`. |

**Kesimpulan:** Smoke test Docker Compose lokal lulus. Build image dari source, lint dan automated test dalam container, serta Smoke Test setelah deploy Jenkins masih menunggu eksekusi.

## 11. Checklist bukti laporan

- [x] Daftar test dan aturan bisnis yang diuji.
- [x] Hasil test lokal 42/42 lulus.
- [x] Hasil lint lokal lulus.
- [x] Hasil smoke test Docker Compose lokal lulus berdasarkan output `ps` dan `/health`.
- [ ] Screenshot Jenkins Stage View dengan stage `Lint` dan enam stage wajib.
- [ ] Screenshot build gagal pada stage `Test`.
- [ ] Screenshot build hijau setelah test diperbaiki.
- [ ] Screenshot build gagal pada stage `Lint`.
- [ ] Screenshot build hijau setelah lint diperbaiki.
- [ ] Console log Smoke Test `/health` berhasil.
- [ ] Screenshot GitHub webhook Recent Deliveries berhasil.
- [ ] Laporan JUnit atau console output test dari Jenkins.
- [ ] Diagram pipeline dan arsitektur container.
- [ ] Tautan Pull Request dan commit QA/Tech Writer.

Screenshot tidak boleh menampilkan password, token, isi credential, atau nilai file `.env`.

## 12. Risiko dan mitigasi

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| Test memakai database aplikasi | Data aplikasi dapat terhapus oleh `RefreshDatabase` | Gunakan database terpisah `cucikilat_test` |
| MySQL aktif tetapi handshake macet | Test timeout | Restart MySQL XAMPP dan uji koneksi sebelum test |
| Kredensial testing salah | Semua feature test gagal dengan kode 1045 | Sesuaikan `.env.testing` lokal, jangan commit credential |
| `APP_KEY` testing kosong | Feature test gagal saat memakai enkripsi/session | Jalankan `php artisan key:generate --env=testing` |
| Bukti baru dikumpulkan pada akhir proyek | Build merah–hijau atau log dapat hilang | Simpan screenshot dan nomor build segera setelah pengujian |
| Test sengaja gagal masuk ke `main` | Pipeline utama rusak | Lakukan pada branch demonstrasi dan segera commit perbaikan |

## 13. Persetujuan hasil

| Peran | Nama | Tanggal | Status |
| --- | --- | --- | --- |
| QA Engineer & Tech Writer |  |  |  |
| Tech Lead / Backend |  |  |  |
| DevOps Engineer |  |  |  |
| Container Engineer |  |  |  |
