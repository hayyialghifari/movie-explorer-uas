# Movie Explorer UAS

Aplikasi Movie Explorer merupakan aplikasi berbasis Flutter yang digunakan untuk mencari dan menjelajahi informasi film melalui API The Movie Database (TMDB).

## Fitur Aplikasi

- Menampilkan daftar film populer.
- Mencari film berdasarkan judul.
- Melihat detail informasi film.
- Menambahkan dan menghapus film dari daftar favorit.
- Menjelajahi film berdasarkan genre melalui halaman **Discover Movies**.

## Fitur Baru UAS: Discover Movies

Fitur Discover Movies merupakan pengembangan dari aplikasi UTS. Pengguna dapat melihat daftar genre film, memilih genre, kemudian aplikasi menampilkan film yang sesuai dengan genre tersebut.

Data genre dan film diperoleh dari TMDB API. Aplikasi juga menyediakan tampilan loading, error, dan hasil pencarian film.

## Teknologi yang Digunakan

- Flutter
- Dart
- REST API
- The Movie Database (TMDB)
- HTTP

## Cara Menjalankan Aplikasi

1. Clone repository ini:
   ```bash
   git clone https://github.com/hayyialghifari/movie-explorer-uas.git
   ```

2. Masuk ke folder project:
   ```bash
   cd movie-explorer-uas
   ```

3. Install dependencies:
   ```bash
   flutter pub get
   ```

4. Jalankan aplikasi dengan API Key TMDB:
   ```bash
   flutter run --dart-define=TMDB_API_KEY=API_KEY_TMDB_KAMU
   ```

Ganti `API_KEY_TMDB_KAMU` dengan API Key TMDB milik sendiri.

## API

Aplikasi menggunakan TMDB API untuk mengambil data film, detail film, dan genre.

Website: https://www.themoviedb.org/

## Repository

https://github.com/hayyialghifari/movie-explorer-uas