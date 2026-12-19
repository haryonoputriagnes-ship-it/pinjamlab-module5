# PREDICTION.md — Lab 1 (Module 5)

Commit ini dibuat **sebelum** menjalankan `./run_tests.sh` / pytest untuk
keperluan prediksi. Prediksi di bawah ditulis berdasarkan pembacaan kode
starter, bukan dari hasil eksekusi.

## (a) Method yang diketahui buggy di Langkah 3 — lulus atau gagal?

**Method buggy:** `LoanDao::findByMemberVulnerable()` (C++) dan
`find_by_member_vulnerable()` (Python).

**Prediksi:** Test yang menguji method rentan ini sebagai target eksploitasi
akan **LULUS**, bukan gagal — tetapi dengan makna yang terbalik dari biasanya.

**Alasan:**
- `cpp/tests/test_injection.cpp` dan `py/tests/test_injection.py` ditulis
  untuk membuktikan bahwa kerentanan memang ada. Assertion-nya mengharapkan
  hasil yang "salah" (mis. payload `M-101' OR '1'='1` mengembalikan 30 baris,
  bukan 2), sesuai capture di `sample-data/exploit-inputs.txt`.
- Karena itu, selama method rentan masih berupa konkatenasi string
  (`+ memberId +` / f-string), test eksploitasi lulus — ia mengonfirmasi bug,
  bukan memperbaikinya.
- Test untuk method aman (`findByMember` / `find_by_member`, memakai `?` +
  bind) juga lulus, karena payload yang sama mengembalikan 0 baris (tidak ada
  member bernama literal `M-101' OR '1'='1`).
- Jika method rentan "diperbaiki" dengan parameterisasi, test eksploitasi
  justru akan gagal (karena sekarang mengembalikan 0 baris, bukan 30). Jadi
  test injeksi di starter ini sengaja bersifat characterization test untuk
  kerentanan yang di-seed.

Kesimpulan (a): **lulus**, karena test dirancang untuk mengonfirmasi
keberadaan kerentanan, bukan menuntut perbaikan.

## (b) ID anggota rekayasa — sebelum dan sesudah perbaikan

**Payload rekayasa:** `M-101' OR '1'='1`

**Sebelum perbaikan** (`findByMemberVulnerable` / `find_by_member_vulnerable`,
konkatenasi string):
- SQL menjadi:
  `SELECT ... WHERE member_id = 'M-101' OR '1'='1'`
- Klausa `OR '1'='1'` selalu benar → mengembalikan seluruh baris tabel `loans`.
- Prediksi jumlah baris: **30 baris** (sesuai seed 30 loans di
  `sample-data/sample-data.sql` dan capture `exploit-inputs.txt`).
- ID anggota yang muncul: semua member yang punya pinjaman di seed
  (M-101, M-102, M-104, M-106, M-107, M-111, dst.) — data lintas member bocor.

**Sesudah perbaikan** (pakai bound parameter `?` + `bindText`/tuple):
- SQL tetap:
  `SELECT ... WHERE member_id = ?` dengan parameter `"M-101' OR '1'='1"`
  sebagai data, bukan SQL.
- Tidak ada member yang namanya literal `M-101' OR '1'='1`.
- Prediksi jumlah baris: **0 baris**.
- ID anggota yang dikembalikan: tidak ada (list kosong).

## (c) Apakah runner dari-nol akan sepakat dengan pytest? Di mana beda pertama?

**Prediksi:** **Tidak sepenuhnya sepakat.**

- `tools/minirunner.py` memanggil setiap fungsi `test_*` dengan nol argumen
  (tidak ada sistem fixture).
- Tiga file test utama — `test_dao.py`, `test_injection.py`,
  `test_service_rules.py` — semuanya menerima fixture `db` dari `conftest.py`.
- **Perbedaan pertama yang diperkirakan:** saat minirunner mencoba menjalankan
  test pertama di `test_dao.py` (atau file fixture-based pertama yang
  ditemukan), pemanggilan `test_xxx()` akan gagal dengan
  `TypeError: test_xxx() missing 1 required positional argument: 'db'`.
  Ini terhitung **ERROR** (bug pemanggil), bukan **FAIL** (assertion gagal).
- Satu-satunya file yang sepakat di kedua runner adalah
  `test_runner_compat.py`, karena setiap test membuka database in-memory
  sendiri tanpa fixture. Prediksi: **3 passed, 0 failed** di pytest maupun
  minirunner.
- Jadi angka yang diperkirakan: pytest menjalankan seluruh suite (15 test
  fixture-based + 3 compat = **18 passed**), sedangkan minirunner hanya bisa
  menjalankan `test_runner_compat.py` (**3 passed**) dan error pada sisanya
  jika dipaksa.

Kesimpulan (c): runner dari-nol tidak sepakat dengan pytest untuk suite
penuh; beda pertama muncul pada test pertama yang membutuhkan fixture `db`
(`TypeError: missing 1 required positional argument: 'db'`), dan kesepakatan
hanya terjadi pada `test_runner_compat.py`.
