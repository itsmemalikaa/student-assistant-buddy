# Student Assistant Buddy — Tugas REST API (Flutter)

**Mobile Programming — Bab 6: REST API & JSON**
Aplikasi Flutter *Student Life Assistant* (tugas, jadwal, keuangan) yang dilengkapi fitur **Cari Buku** memakai **Open Library API**.

| | |
|---|---|
| **Kelompok** | Malika Larasati (32602500037) • Hendro • Ahmad *(lengkapi nama lengkap dan NIM)* |
| **Kampus** | S1 Informatika, UNISSULA |
| **Demo (Flutter Web)** | https://student-life-assistant.vercel.app |
| **API yang dipakai** | [Open Library Search API](https://openlibrary.org/dev/docs/api/search) — gratis, tanpa API key |

## Ringkasan

Aplikasi dasar (tugas, jadwal, keuangan, penyimpanan lokal) dibuat pada Bab 1–5. Pada Bab 6, aplikasi ditambah:

1. **Cari Buku** — mencari buku dari Open Library, hasil ditampilkan dalam grid responsif.
2. **Detail Buku** — cover, judul, penulis, tahun terbit pertama, jumlah edisi.
3. **Integrasi dengan tugas** — di detail tugas ada tombol **Cari referensi buku** yang membuka pencarian dengan nama mata kuliah terisi.
4. **Tugas Eksternal** — contoh GET lain ke JSONPlaceholder (`/todos`).

## Pemenuhan Ketentuan Tugas

| Ketentuan | Implementasi | Lokasi |
|---|---|---|
| Satu API berbeda dari demo utama | **Open Library** (pilihan proyek tambahan di slide). Demo utama di kelas: DummyJSON, JSONPlaceholder, Open-Meteo | — |
| Request GET | `GET https://openlibrary.org/search.json?q=...&limit=20` | `lib/services/book_service.dart` |
| Model data | `Book` + `Book.fromJson` | `lib/models/book.dart` |
| Data ditampilkan | Grid hasil pencarian | `lib/screens/book_search_screen.dart` |
| Halaman detail | Detail buku | `lib/screens/book_detail_screen.dart` |
| State loading / empty / error / retry | `FutureBuilder` + `LoadingView`, `EmptyView`, `ErrorView` (tombol **Coba Lagi**) | `lib/widgets/state_views.dart` |
| Layout responsif | `SliverGridDelegateWithMaxCrossAxisExtent`, `ConstrainedBox`, `LayoutBuilder` | `book_search_screen.dart`, `home_screen.dart` |
| Service layer terpisah | `BookService` (HTTP + penanganan error), UI tidak memanggil `http` langsung | `lib/services/` |
| Git / GitHub | Repo ini beserta riwayat commit | — |
| README | Dokumen ini | `README.md` |
| Postman collection | 4 request (sukses, query parameter, hasil kosong, error 4xx) + test otomatis + environment | `docs/postman/` |
| Penjelasan kode | Alur data, model, service, state | `docs/penjelasan_open_library.md`, `docs/penjelasan_bab06.md` |

## Alur Data

```text
UI (initState / tombol cari)
  -> BookService.search(query)        # HTTP GET + timeout + cek status code
  -> jsonDecode -> Book.fromJson      # model
  -> FutureBuilder                    # loading / error / empty / sukses
  -> GridView -> BookDetailScreen
```

## Struktur Utama

```text
lib/
├── models/            # Book, ExternalTodo, TaskItem, ...
├── services/          # book_service.dart, external_todo_service.dart
├── screens/           # book_search_screen, book_detail_screen, home, tugas, jadwal, keuangan
├── widgets/           # header_bar, task_card, pill_nav_bar, state_views
├── state/             # controller (ChangeNotifier)
├── repositories/      # shared_preferences
└── theme/app_theme.dart
docs/
├── postman/           # collection Postman
├── penjelasan_*.md    # penjelasan kode
└── deploy_vercel.md   # cara deploy Flutter Web
```

## Menjalankan

```bash
flutter pub get
flutter run -d chrome      # atau: flutter run (emulator / HP)
flutter test
```

Android memerlukan izin internet (`INTERNET`) yang sudah ada di `AndroidManifest.xml`.

## Menguji dengan Postman

1. Postman → **Import** → pilih dua file di `docs/postman/`: `open_library.postman_collection.json` dan `open_library.postman_environment.json`.
2. Pilih environment **Open Library** (kanan atas), variabel `base_url` = `https://openlibrary.org`.
3. Jalankan request satu per satu, atau klik **Run collection** untuk menjalankan semuanya.

| Request | Yang dibuktikan |
|---|---|
| 1. Cari buku | GET sukses: status 200, JSON, `numFound`, `docs` tidak kosong, `title` ada |
| 2. Query parameter | `limit` dan `fields` bekerja (hasil ≤ 5) |
| 3. Hasil kosong | Status 200 tetapi `docs` kosong (dasar *empty state* di aplikasi) |
| 4. Path tidak ada | Status 4xx (dasar *error state* + retry di aplikasi) |

Bukti pengujian: screenshot tab **Test Results** tiap request atau hasil **Run collection**.

## Deploy

Flutter Web di-build di laptop lalu di-upload ke Vercel. Langkah lengkap: [`docs/deploy_vercel.md`](docs/deploy_vercel.md).

```bash
flutter build web --release
cd build/web
npx vercel --prod
```

## Pembagian Tugas

| Anggota | Bagian |
|---|---|
| Malika | *(isi)* |
| Hendro | *(isi)* |
| Ahmad | *(isi)* |

## Bukti Pengujian

Tambahkan screenshot ke folder `docs/screenshots/` lalu tautkan di sini: daftar buku, detail buku, empty state, error + retry, tampilan sempit (responsif), hasil Postman.
