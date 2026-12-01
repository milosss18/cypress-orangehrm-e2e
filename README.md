# Cypress OrangeHRM E2E

End-to-end tests for the [OrangeHRM public demo](https://opensource-demo.orangehrmlive.com/) written with Cypress. A personal practice project for learning test automation.

Proyek latihan automation testing dengan Cypress pada situs demo publik OrangeHRM (login, dashboard, dan menu admin).

## Cakupan

| Spec | Isi | Jumlah test |
| --- | --- | --- |
| `Login.cy.js` | Login berhasil, username salah, password salah, username kosong, password kosong, dan keduanya kosong | 6 (1 positif, 5 negatif) |
| `fitur_Dashboard.cy.js` | Judul dan header, pencarian menu, menu samping, widget, opsi profil (About, Support, Change Password, Logout), navigasi widget, dan tooltip pie chart | 16 |
| `Admin.cy.js` | Filter pada User Management (dalam pengerjaan, belum ada asersi hasil) | 1 |

Total: 23 test.

## Hasil run terakhir

Dijalankan dengan `npx cypress run` (mode headless) pada 1 Desember 2026.

| Spec | Hasil | Durasi |
| --- | --- | --- |
| `Login.cy.js` | 6 dari 6 lulus | sekitar 26 detik |
| `fitur_Dashboard.cy.js` | 16 dari 16 lulus | sekitar 17 menit 42 detik |
| `Admin.cy.js` | 1 dari 1 lulus (setelah 1 kali percobaan ulang) | sekitar 50 detik |

Catatan: pada satu run sebelumnya, `fitur_Dashboard.cy.js` menghasilkan 15 dari 16 lulus. Test yang gagal adalah tooltip pie chart (Employee Distribution by Location). Pada run berikutnya semua lulus, jadi test ini masih tidak stabil. Spec Admin juga lulus setelah satu kali percobaan ulang (retry): percobaan pertama gagal, percobaan kedua lulus.

## Teknik yang dipakai

- `cy.session` agar login dipakai ulang antar test
- `cy.request` untuk memeriksa sesi tanpa membuka halaman
- Pencarian irisan pie chart dengan hover pada berbagai sudut dan jarak dari pusat
- Screenshot sebagai bukti visual
- Konfigurasi retry: 2 kali di mode run dan 1 kali di mode open

## Cara menjalankan

Butuh Node.js dan npm versi yang didukung Cypress, serta koneksi internet.

```sh
npm ci
npx cypress open                                    # mode interaktif
npx cypress run                                     # semua spec, headless
npx cypress run --spec "cypress/e2e/Login.cy.js"    # satu spec
```

Akun demo (`Admin` / `admin123`) bersifat publik dan tertera di halaman login situs demo.

## Keterbatasan

- Test berjalan di situs demo publik. Datanya bisa berubah atau di-reset, sehingga sebagian test bisa gagal atau tidak stabil.
- Durasi lama, terutama test tooltip pie chart yang mencoba banyak titik hover.
- Masih ada jeda tetap (`cy.wait`) dan selektor berbasis urutan (`nth-child`) yang rapuh.
- Beberapa test hanya mengambil screenshot dan belum memiliki asersi yang cukup.
- Spec Admin belum selesai, dan lulus hanya setelah retry.

## Rencana perbaikan

- Mengganti jeda tetap dengan asersi, dan selektor `nth-child` dengan `cy.contains`
- Mempercepat test tooltip pie chart
- Melengkapi spec Admin dan menambah asersi

## Struktur proyek

```text
cypress/
  e2e/
    Login.cy.js
    fitur_Dashboard.cy.js
    Admin.cy.js
  fixtures/
  screenshots/    contoh hasil run
  support/
cypress.config.js
package.json
```
