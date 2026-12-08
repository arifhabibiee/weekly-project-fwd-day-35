<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/nexxa-logo-light.svg">
  <img src="public/images/nexxa-logo-dark.svg" alt="Nexxa" width="180">
</picture>

# Nexxa — Product Catalog

**Website:** [https://nexxa-fwd13.netlify.app](https://nexxa-fwd13.netlify.app)

Website di-deploy melalui Netlify dan dapat diakses secara publik. Untuk mencoba fitur autentikasi dan pengelolaan produk, gunakan akun pada bagian [Akun Demo](#akun-demo).

## Tentang Project

Nexxa adalah aplikasi frontend katalog produk berbasis React yang dikembangkan untuk Mini Project Full Stack Web Development Bootcamp Batch 13 (Day 30) di Dibimbing dan dilanjutkan pada Weekly Project Day 35 melalui deployment frontend ke Netlify. Project ini mengintegrasikan Fake Store API dengan antarmuka bertema Olive Street.

- Repository: [weekly-project-fwd-day-35](https://github.com/arifhabibiee/weekly-project-fwd-day-35)
- Project sebelumnya: [mini-project-fwd-day-30](https://github.com/arifhabibiee/mini-project-fwd-day-30)

## Fitur

### Fitur utama

- Menampilkan daftar produk, kategori, dan detail produk dari Fake Store API.
- Category filtering melalui endpoint kategori API.
- Pagination dengan enam produk per halaman.
- Loading, empty, error, dan retry state untuk pengambilan data.
- Layout responsif untuk desktop dan mobile dengan reusable React components.

### Fitur tambahan

- Pencarian produk berdasarkan judul dan sorting berdasarkan harga, nama, atau rating.
- Penyimpanan search, kategori, sorting, dan halaman katalog dalam URL.
- Rating lima bintang dengan pengisian sesuai nilai rating API.
- Default product image ketika gambar tidak tersedia atau gagal dimuat.
- Login, register, logout, dan validasi form.
- Protected routes untuk seller menggunakan session dan token dari API.
- Manage Products: tambah, edit, hapus, thumbnail, preview gambar, dan urutan produk baru di bagian atas daftar.
- User Directory dan detail user, termasuk pencarian berdasarkan nama, username, email, atau kota.
- Hamburger menu pada layar kecil, footer navigation, serta Error Boundary untuk kesalahan rendering React.

## Teknologi dan Library

| Teknologi            | Versi utama | Penggunaan                                      |
| -------------------- | ----------- | ----------------------------------------------- |
| React dan React DOM  | 19          | Komponen dan rendering UI                       |
| React Router DOM     | 7           | Routing, URL state, dan protected routes        |
| Vite                 | 7           | Development server dan production build         |
| Tailwind CSS         | 4           | Styling berbasis komponen dan responsive layout |
| @vitejs/plugin-react | 5           | Integrasi React dengan Vite                     |
| @tailwindcss/vite    | 4           | Integrasi Tailwind CSS dengan Vite              |

Project menggunakan JavaScript (JSX), HTML, CSS, Fetch API, React Context, custom hooks, dan sessionStorage. Versi dependency yang terpasang secara tepat tercatat dalam `package-lock.json`.

## Cara Menjalankan Project

### Prasyarat

- Node.js 20.19+ pada jalur 20.x atau Node.js 22.12+ (disarankan Node.js 22 LTS yang kompatibel).
- npm dan Git.
- Koneksi internet untuk instalasi dependency dan mengakses Fake Store API.

### Instalasi dan development

```powershell
git clone https://github.com/arifhabibiee/weekly-project-fwd-day-35.git
cd weekly-project-fwd-day-35
npm.cmd ci
npm.cmd run dev
```

Buka alamat localhost yang ditampilkan di terminal Vite (biasanya `http://localhost:5173`). Perintah menggunakan `npm.cmd` untuk Windows PowerShell. Pada sistem lain, gunakan `npm`.

### Production build dan preview

```powershell
npm.cmd run build
npm.cmd run preview
```

Hasil build tersimpan dalam folder `dist/`. Preview biasanya berjalan pada `http://localhost:4173`. Tidak diperlukan API key atau file `.env` untuk konfigurasi yang tersedia saat ini.

## Deployment

| Konfigurasi           | Nilai                                       |
| --------------------- | ------------------------------------------- |
| Hosting               | Netlify                                     |
| Framework             | React + Vite                                |
| Production branch     | `main`                                      |
| Build command         | `npm run build`                             |
| Publish directory     | `dist`                                      |
| API base URL          | `https://fakestoreapi.com`                  |
| Environment variables | Tidak diperlukan untuk konfigurasi saat ini |

Repository GitHub terhubung dengan Netlify untuk continuous deployment. Setiap push ke branch `main` memicu proses build dan deployment otomatis.

### SPA Routing

Aplikasi menggunakan React Router dengan `BrowserRouter`. File `public/_redirects` berisi aturan berikut:

```text
/* /index.html 200
```

Vite menyalin file tersebut ke folder `dist/` saat production build. Aturan ini memungkinkan Netlify menyajikan `index.html` ketika pengguna membuka atau memuat ulang route aplikasi secara langsung, sehingga navigasi ditangani oleh React Router.

## Akun Demo

Buka halaman Login (`/login`) dan gunakan salah satu akun berikut untuk mencoba aplikasi.

| Role             | Username   | Password  | Halaman setelah login |
| ---------------- | ---------- | --------- | --------------------- |
| Seller (Penjual) | `mor_2314` | `83r5^_`  | Manage Products       |
| Buyer (Pembeli)  | `johnd`    | `m38rmF$` | Product Catalog       |

Kredensial tersebut merupakan data contoh publik dari [Fake Store API](https://fakestoreapi.com/docs) untuk keperluan demonstrasi. Ketersediaan login bergantung pada layanan API. Jangan menggunakan kredensial tersebut untuk akun pribadi atau layanan lain.

Dalam aplikasi ini, `mor_2314` dipetakan sebagai seller, sedangkan akun lain yang berhasil login dipetakan sebagai buyer. Seller memiliki hak pengelolaan produk dan akses direktori pengguna; tidak terdapat role admin terpisah.

## Hak Akses Pengguna

| Fitur                                      | Guest | Buyer | Seller |
| ------------------------------------------ | :---: | :---: | :----: |
| Product Catalog dan Product Detail         |  Ya   |  Ya   |   Ya   |
| Search, sorting, filtering, dan pagination |  Ya   |  Ya   |   Ya   |
| Login dan Register                         |  Ya   |   —   |   —    |
| Manage Products                            |   —   |   —   |   Ya   |
| Tambah, edit, dan hapus produk             |   —   |   —   |   Ya   |
| User Directory dan User Detail             |   —   |   —   |   Ya   |
| Logout                                     |   —   |  Ya   |   Ya   |

Guest yang membuka halaman khusus seller diarahkan ke Login. Buyer yang mencoba mengakses halaman tersebut akan melihat pesan Access restricted.

## Halaman Aplikasi

| Route              | Halaman         | Akses  |
| ------------------ | --------------- | ------ |
| `/`                | Product Catalog | Publik |
| `/products/:id`    | Product Detail  | Publik |
| `/login`           | Login           | Guest  |
| `/register`        | Register        | Guest  |
| `/manage-products` | Manage Products | Seller |
| `/users`           | User Directory  | Seller |
| `/users/:id`       | User Detail     | Seller |

Route yang tidak dikenali menampilkan halaman Page not found dengan tautan kembali ke katalog. Gunakan data fiktif saat mencoba registrasi.

## Integrasi API

Base URL: `https://fakestoreapi.com`

| Method | Endpoint                       | Penggunaan                                               |
| ------ | ------------------------------ | -------------------------------------------------------- |
| GET    | `/products`                    | Daftar produk dan data dasar katalog                     |
| GET    | `/products?limit=6`            | Contoh pengambilan produk dengan limit                   |
| GET    | `/products/:id`                | Detail produk                                            |
| GET    | `/products/categories`         | Daftar kategori                                          |
| GET    | `/products/category/:category` | Daftar produk per kategori, dengan limit jika diperlukan |
| POST   | `/products`                    | Menambah produk                                          |
| PUT    | `/products/:id`                | Mengubah produk dari API                                 |
| DELETE | `/products/:id`                | Menghapus produk dari API                                |
| POST   | `/auth/login`                  | Login dan memperoleh token                               |
| POST   | `/users`                       | Simulasi registrasi                                      |
| GET    | `/users`                       | Daftar user                                              |
| GET    | `/users/:id`                   | Detail user                                              |

API service berada di `src/services/api.js`. Pengambilan data menggunakan custom hook `useRequest`, dengan penanganan loading, error, retry, pembatalan request yang sudah tidak relevan, dan validasi respons produk.

### Strategi pagination, search, dan sorting

Fake Store API mendukung parameter `limit`, tetapi project ini tidak mengandalkan server-side offset atau pencarian berdasarkan keyword. Pada mode default, aplikasi meminta data dengan limit bertambah sesuai halaman (misalnya 6, 12, dan 18), lalu mengambil enam produk yang sesuai melalui JavaScript. Data lengkap juga digunakan untuk mengetahui jumlah produk secara keseluruhan dan per kategori.

Ketika search atau sorting aktif, aplikasi menggunakan dataset lengkap untuk kategori yang dipilih, melakukan pencarian dan pengurutan terlebih dahulu, kemudian pagination. Pendekatan ini merupakan kombinasi pengambilan data dari API dan pengolahan data di frontend, bukan server-side pagination penuh.

### Keterbatasan simulasi

- Fake Store API adalah API latihan. Operasi tambah, edit, dan hapus tidak disimpan permanen di server.
- Manage Products menampilkan perubahan sementara dalam React state. Produk yang baru ditambahkan memiliki identitas lokal agar tidak bentrok dengan ID hasil simulasi API. Edit dan hapus produk baru dilakukan pada state lokal; perubahan produk asli menggunakan request PUT atau DELETE dan diperbarui pada state lokal. Perubahan ini tidak tersimpan setelah halaman Manage Products dimuat ulang atau ditinggalkan.
- Registrasi tidak membuat akun permanen yang dapat digunakan untuk login. Gunakan akun contoh API yang telah tersedia untuk mencoba autentikasi.
- Role seller/buyer, pemeriksaan token, dan protected routes diterapkan di frontend untuk demonstrasi. Session disimpan dalam sessionStorage. Pemeriksaan ini bukan pengganti verifikasi token dan otorisasi pada backend production.
- Link sosial pada footer mengarah ke halaman utama platform TikTok, Instagram, Facebook, dan X, bukan akun resmi Nexxa.

## Struktur Project

```text
public/
  _redirects
  images/
    icons/
    social/
    nexxa-favicon.svg
    nexxa-hero.webp
    nexxa-logo-dark.svg
    nexxa-logo-light.svg
    product-placeholder.svg
src/
  components/
  context/
  hooks/
  pages/
  services/
  utils/
  App.jsx
  index.css
  main.jsx
index.html
package.json
package-lock.json
vite.config.js
README.md
```

| Folder / File       | Fungsi                                   |
| ------------------- | ---------------------------------------- |
| `public/_redirects` | Konfigurasi SPA routing pada Netlify     |
| `public/images/`    | Aset logo, hero, ikon, dan placeholder   |
| `src/components/`   | Komponen UI yang dapat digunakan kembali |
| `src/context/`      | Pengelolaan session autentikasi          |
| `src/hooks/`        | Custom hook pengambilan data             |
| `src/pages/`        | Halaman aplikasi                         |
| `src/services/`     | Request API dan validasi respons         |
| `src/utils/`        | Fungsi bantuan autentikasi dan user      |
| `src/App.jsx`       | Struktur aplikasi dan routing            |
| `src/main.jsx`      | Entry point React dan Error Boundary     |
| `src/index.css`     | Tailwind theme dan styling global        |

## Panduan Pengujian Manual

- Buka katalog, pilih kategori, pindah halaman, lakukan pencarian dan sorting, lalu buka detail produk.
- Coba login dengan kedua akun demo, uji kredensial yang salah, dan logout.
- Sebagai seller, buka Manage Products, tambah produk dengan atau tanpa gambar, edit, dan hapus produk. Periksa juga daftar serta detail user.
- Sebagai guest atau buyer, coba akses route khusus seller untuk memastikan pembatasan akses tampil.
- Uji registrasi dengan data fiktif yang valid dan tidak valid. Periksa respons ketika registrasi berhasil atau ditolak.
- Periksa tampilan pada desktop dan mobile, termasuk menu hamburger, footer, gambar, dan navigasi keyboard.

## Pengembang dan Repository

- GitHub: [arifhabibiee](https://github.com/arifhabibiee)
- Repository: [weekly-project-fwd-day-35](https://github.com/arifhabibiee/weekly-project-fwd-day-35)
- Live website: [nexxa-fwd13.netlify.app](https://nexxa-fwd13.netlify.app)

## Referensi

- [Fake Store API](https://fakestoreapi.com/docs)
- [React Documentation](https://react.dev/)
- [React Router Documentation](https://reactrouter.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Vite Documentation](https://vite.dev/guide/)
