# Scraper Products

Kumpulan data kategori dan kartu produk dari situs [Machines Malaysia](https://www.machines.com.my/), disimpan dalam format JSON untuk diproses lebih lanjut.

File data utama saat ini adalah **[`kat.json`](./kat.json)**.

## Tujuan

Proyek ini mengumpulkan struktur katalog Machines Malaysia, meliputi:

- Kategori utama dan URL halaman kategori.
- URL halaman koleksi atau produk yang ditemukan pada setiap kategori.
- Nama produk/kartu yang tampil pada halaman terkait.
- Pilihan warna produk beserta URL gambar yang sesuai, jika data tersebut sudah berhasil diekstrak dan diverifikasi.

## Struktur data

Struktur tingkat atas `kat.json` berupa array kategori. Setiap kategori memiliki `id`, `kategori`, `url_kategori`, dan array `products`.

Contoh bentuk data:

```json
[
  {
    "id": 1,
    "kategori": "Mac",
    "url_kategori": "https://www.machines.com.my/pages/mac",
    "products": [
      {
        "url": "https://www.machines.com.my/collections/macbook-pro",
        "collection": [
          {
            "card": {
              "name": "Nama produk"
            }
          }
        ]
      }
    ]
  }
]
```

### Keterangan field

| Field | Keterangan |
| --- | --- |
| `id` | ID kategori. |
| `kategori` | Nama kategori utama, misalnya Mac, iPad, atau iPhone. |
| `url_kategori` | URL halaman kategori pada Machines Malaysia. |
| `products` | Daftar URL koleksi atau halaman produk yang terkait dengan kategori. |
| `products[].url` | URL sumber yang digunakan untuk memeriksa kartu produk. |
| `products[].collection` | Daftar kartu produk yang ditemukan pada URL tersebut. |
| `collection[].card.name` | Nama kartu produk yang dibaca dari halaman. |
| `collection[].card.colors` | Daftar warna dan URL gambar yang sudah diekstrak. |
| `colors[].color` | Nilai warna dari input radio pada halaman. |
| `colors[].imgurl` | URL gambar yang tampil untuk pilihan warna tersebut. |

Field `colors` hanya ditambahkan ketika pasangan warna dan gambar berhasil diperoleh. Tidak adanya field tersebut bukan berarti produk dipastikan tidak memiliki pilihan warna.

## Metode ekstraksi kartu produk

Ekstraksi nama kartu mengikuti elemen DOM yang digunakan oleh situs Machines Malaysia.

1. Buka URL persis dari `products[].url`.
2. Cari elemen kartu dengan class:

   `image-with-text image-with-text--no-overlap isolate collapse-corners section-template--28752106291311__product-grid-padding custom_plp_cards apl-section-card-product-plp`

3. Ambil nama kartu dari elemen:

   `h2.apl-section-image-with-text-title`

4. Simpan setiap kartu yang cocok ke dalam `products[].collection` sebagai objek `card`.

URL tidak boleh ditebak dari nama produk atau slug kategori. URL yang diperiksa harus berasal dari nilai `products[].url`.

## Metode ekstraksi warna dan gambar

Metode ekstraksi warna yang disepakati menggunakan interaksi langsung dengan elemen halaman:

1. Temukan kartu produk dengan selector kartu yang disebutkan di atas.
2. Temukan input `input[type="radio"]` pada kartu.
3. Ambil nilai atribut `value` sebagai nama warna.
4. Hilangkan nilai radio yang berulang, misalnya akibat duplikasi tampilan desktop dan mobile.
5. Pilih setiap radio satu per satu.
6. Tunggu sampai gambar pada kartu tersebut berubah mengikuti pilihan warna.
7. Ambil atribut `src` dari gambar dengan class:

   `image_with_text_media_img image-with-text__media image-with-text__media--adapt gradient color- global-media-settings media`

8. Simpan pasangan warna dan URL gambar ke dalam `card.colors[]`.

Contoh:

```json
{
  "card": {
    "name": "Nama produk",
    "colors": [
      {
        "color": "Silver",
        "imgurl": "https://www.machines.com.my/cdn/shop/files/contoh-gambar.jpg"
      },
      {
        "color": "Space Black",
        "imgurl": "https://www.machines.com.my/cdn/shop/files/contoh-gambar-lain.jpg"
      }
    ]
  }
}
```

### Aturan validasi

- Jangan menebak nama warna atau URL gambar.
- Ambil warna dari nilai `input[type="radio"]`, bukan dari perkiraan visual.
- Ambil URL gambar dari atribut `src` setelah pilihan warna diaktifkan dan gambar selesai diperbarui.
- Deduplicasi nilai warna yang sama pada kartu yang sama.
- Jika kartu dengan selector yang ditentukan tidak ditemukan, jangan membuat entri warna untuk kartu tersebut.
- Jika gambar tidak berhasil diperbarui atau URL gambar tidak dapat dibaca, jangan menyimpan pasangan warna yang belum terverifikasi.
- Pertahankan URL sumber asli dari `products[].url`.

## Firecrawl

Firecrawl digunakan sebagai sarana pengambilan halaman dan interaksi browser.

Pendekatan yang akan dievaluasi untuk mempercepat ekstraksi:

1. **Pemeriksaan HTML terlebih dahulu** — periksa apakah HTML sudah menyediakan pemetaan warna dan gambar melalui atribut seperti `data-image`, `data-src`, atau atribut varian lainnya.
2. **Interaksi browser sebagai fallback** — jika pemetaan tidak tersedia di HTML, pilih radio satu per satu, tunggu perubahan gambar, lalu baca URL gambar dari DOM.

Pendekatan pertama dapat mengurangi jumlah interaksi browser jika data yang dibutuhkan memang tersedia. Namun, hasilnya harus dibandingkan dengan gambar yang benar-benar tampil setelah pilihan warna diubah. Jangan menganggap atribut kandidat sebagai pemetaan yang valid sebelum diverifikasi.

## Status data

- `kat.json` merupakan file data utama.
- Data kategori, URL, dan nama kartu disimpan dalam struktur `products[].collection[].card`.
- Data warna dan gambar telah diuji serta disimpan untuk beberapa kartu produk sebagai sampel.
- Data warna belum lengkap untuk seluruh kartu atau seluruh kategori.
- Metode ekstraksi warna dan gambar di atas menjadi acuan untuk pengambilan data berikutnya.

## Prinsip perubahan data

- Pertahankan struktur JSON yang sudah ada kecuali ada perubahan skema yang disepakati.
- Diskusikan perubahan struktur sebelum menerapkannya.
- Verifikasi hasil ekstraksi sebelum menulisnya ke `kat.json`.
- Hindari membuat data duplikat ketika URL atau kartu yang sama muncul lebih dari sekali dalam file.
- Setelah perubahan, pastikan JSON tetap valid dan periksa kembali hasil yang tersimpan.

## Sumber

- Situs sumber: [Machines Malaysia](https://www.machines.com.my/)
- File data: [kat.json](./kat.json)
