# Sistem Pakar Pemilihan Spesifikasi Laptop

**[https://github.com/yurikofarhan/sistem-pakar-laptop](https://github.com/yurikofarhan/sistem-pakar-laptop)**

## Tentang Aplikasi

Aplikasi ini adalah sistem pakar berbasis web yang membantu mahasiswa memilih laptop sesuai kebutuhan. Daripada menebak-nebak dari daftar spesifikasi, pengguna cukup menjawab beberapa pertanyaan soal kebutuhan pemakaian, lalu sistem yang menyaring kandidatnya.

Alurnya berjalan seperti ini. Pengguna mengisi kebutuhan lewat wizard tiga langkah, mulai dari jenis pemakaian, aplikasi yang sering dipakai, sampai anggaran. Jawaban itu jadi fakta awal yang diproses dengan metode Forward Chaining. Sistem mencocokkannya dengan basis rule yang aktif, menyimpulkan kebutuhan perangkat seperti kelas prosesor, kapasitas RAM, dan jenis kartu grafis, kemudian mengevaluasi setiap laptop di katalog terhadap kebutuhan tersebut. Hasilnya berupa daftar rekomendasi yang paling sesuai, ditambah beberapa alternatif terdekat kalau anggaran mepet.

Dari sisi pengguna, ada fitur untuk memilih kebutuhan, melihat hasil rekomendasi, membandingkan beberapa kandidat, dan membuka riwayat konsultasi yang pernah dilakukan. Sisi admin punya dashboard tersendiri untuk mengelola rule, mengelola katalog laptop, mengelola pengguna, dan memantau riwayat konsultasi seluruh pengguna. Selain itu ada panel teknisi untuk mengajukan dan memverifikasi spesifikasi laptop.

## Contoh Rule (If-Then)

Aturan sistem disimpan sebagai rule, dan tiap rule terdiri dari beberapa kondisi plus satu atau lebih kesimpulan. Semua kondisi dalam satu rule digabung dengan logika AND, dan rule dievaluasi dari prioritas tertinggi. Kesimpulan bertipe spesifikasi diberi awalan `rec_`, misalnya `rec_ram_gb` dan `rec_gpu`.

Bentuk umumnya seperti ini:

```text
IF <condition 1> AND <condition 2> AND ...
THEN <conclusion 1>, <conclusion 2>, ...
```

Contoh aturan untuk kebutuhan pemrograman yang berat:

```text
Rule  : Heavy Programming (priority 10)
IF    : usage            in   ["programming"]
        usage_intensity  =    "berat"
        graphics_need    =    "tinggi"
THEN  : rec_processor = "kelas-menengah"
        rec_ram_gb    = 16
        rec_gpu       = "dedicated"
```

Dalam bentuk data, kondisi dan kesimpulan disimpan terpisah. Field `operator` menentukan jenis pencocokan (`in` dan `not_in` menerima nilai berupa array, operator lain menerima nilai tunggal).

```json
{
  "name": "Heavy Programming",
  "activation": "aktif",
  "priority": 10,
  "conditions": [
    { "fact_key": "usage",           "operator": "in", "expected_value": ["programming"] },
    { "fact_key": "usage_intensity", "operator": "=",  "expected_value": "berat" },
    { "fact_key": "graphics_need",   "operator": "=",  "expected_value": "tinggi" }
  ],
  "conclusions": [
    { "conclusion_code": "rec_processor", "conclusion_value": "kelas-menengah" },
    { "conclusion_code": "rec_ram_gb",    "conclusion_value": 16 },
    { "conclusion_code": "rec_gpu",       "conclusion_value": "dedicated" }
  ]
}
```

Ada juga rule untuk kebutuhan yang lebih ringan, yang praktis jadi cabang sebaliknya:

```text
Rule  : Light Usage (priority 5)
IF    : usage_intensity  =    "ringan"
        multitasking     =    "rendah"
THEN  : rec_ram_gb    = 8
        rec_gpu       = "integrated"
```

Kalau tidak ada kondisi yang cocok, rule itu sekadar dilewati dan sistem lanjut memeriksa rule berikutnya, jadi tidak ada rule yang wajib terpenuhi. Kesimpulan dari rule yang terpenuhi lalu digabung: untuk RAM dan Storage diambil kapasitas terbesar, untuk kelas prosesor diambil yang tertinggi, dan GPU dedicated dianggap lebih kuat daripada integrated.

## Diagram

Sumber diagram ada di folder `diagram-drawio/` (format `.drawio`). Hasil render PNG-nya ada di `diagram-png/`, dikelompokkan per jenis diagram.

- **Use Case** - `diagram-png/Use-Case-Diagram/` (1 halaman)
- **Activity** - `diagram-png/Activity-Diagram/` (9 halaman)
- **Sequence** - `diagram-png/Sequence-Diagram/` (12 halaman)
- **Class** - `diagram-png/Class-Diagram/` (2 halaman)
- **Object** - `diagram-png/Object-Diagram/` (2 halaman)
- **State Machine** - `diagram-png/State-Machine-Diagram/` (4 halaman)
- **Deployment** - `diagram-png/Deployment-Diagram/` (2 halaman)

Desain antarmuka (UI) ada di `ui-png/`, dikelompokkan per bagian aplikasi. Rancangan UI-nya tersedia di Penpot: [Desain UI Sistem Pakar Laptop](https://design.penpot.app/?screen=viewer&file-id=7d3e61e0-34c6-81f6-8009-04c3b15a4aa7&page-id=7d3e61e0-34c6-81f6-8009-04c3b15a4aa8&section=interactions&index=0&share-id=f6984d90-352e-444d-99e3-16821a8eafb3).

- **Design System** - `ui-png/01-design-system/`
- **Auth** - `ui-png/02-auth/`
- **Publik dan Konsultasi** - `ui-png/03-publik-konsultasi/`
- **Admin** - `ui-png/04-admin/`
- **Teknisi** - `ui-png/05-teknisi/`
- **Profil** - `ui-png/06-profil/`

## Teknologi

- **Backend** - PHP 8.3+ dengan framework Laravel 13
- **Frontend** - Vue 3, Inertia.js, Tailwind CSS
- **Build** - Node.js dan Vite
- **Database** - PostgreSQL
- **Autentikasi** - session untuk halaman web, token Sanctum untuk API

## Struktur Folder

```text
.
|-- README.md
|-- diagram-drawio/
|   `-- *-v2.drawio
|-- diagram-png/
|   |-- Activity-Diagram/
|   |-- Class-Diagram/
|   |-- Deployment-Diagram/
|   |-- Object-Diagram/
|   |-- Sequence-Diagram/
|   |-- State-Machine-Diagram/
|   `-- Use-Case-Diagram/
`-- ui-png/
    |-- 01-design-system/
    |-- 02-auth/
    |-- 03-publik-konsultasi/
    |-- 04-admin/
    |-- 05-teknisi/
    `-- 06-profil/
```
