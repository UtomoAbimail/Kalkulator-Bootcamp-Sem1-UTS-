# Kalkulator Biaya Bootcamp

Kalkulator harga bootcamp berbasis web. Calon peserta tinggal centang mata kuliah yang mau diambil, lalu total biayanya muncul otomatis — termasuk potongan harga paket, tanpa perlu tanya-tanya admin dulu.

Satu file HTML, tanpa framework, tanpa build step. Buka langsung di browser atau taruh di hosting statis mana pun.

## Fitur

- 7 mata kuliah, dikelompokkan berdasarkan tier harga
- Harga paket 2 matkul dihitung otomatis
- Untuk 3 matkul atau lebih: kombinasi paket paling menguntungkan dicari dulu, sisanya dihitung harga satuan
- Tombol "Salin rincian" untuk menyalin ringkasan pilihan + total, siap dikirim lewat chat
- Responsif sampai layar ponsel, mendukung navigasi keyboard dan `prefers-reduced-motion`

## Daftar harga

| Tier | Mata kuliah | Harga satuan |
|---|---|---|
| S++ | Algorithm and Programming, Calculus | Rp200.000 |
| Reguler | Intro to Data Science, Discrete Math, Artificial Intelligence, Linear Algebra, Program Design Method, Basic Statistic | Rp180.000 |

Paket 2 mata kuliah:

| Kombinasi | Harga | Hemat |
|---|---|---|
| S++ & S++ | Rp360.000 | Rp40.000 |
| S++ & reguler | Rp350.000 | Rp30.000 |
| Reguler & reguler | Rp335.000 | Rp25.000 |

## Cara menjalankan

Buka `index.html` di browser. Selesai — tidak ada dependensi yang perlu diinstal.

Untuk mengembangkan sambil melihat perubahan lewat server lokal:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Cara publish

**GitHub Pages** — push repo ini, lalu buka Settings → Pages, pilih branch `main` dan folder `/ (root)`. Situsnya akan tersedia di `https://<username>.github.io/<nama-repo>/`.

**Netlify Drop** — seret folder ini ke [app.netlify.com/drop](https://app.netlify.com/drop). Langsung dapat URL tanpa perlu akun.

## Cara mengubah harga

Semua angka ada di blok `<script>` di dalam `index.html`, di bagian paling atas:

```js
var S = 200000, A = 180000;
var PAIR = { ss: 360000, sa: 350000, aa: 335000 };
```

`S` harga satuan tier S++, `A` harga satuan tier reguler, dan `PAIR` harga paket untuk tiap kombinasi 2 matkul. Besaran diskon dihitung sendiri dari selisih kedua angka itu, jadi cukup ubah di satu tempat.

## Cara menambah mata kuliah

Salin salah satu blok `<button class="pick">` di `index.html`, lalu sesuaikan:

```html
<button class="pick" type="button" aria-pressed="false" data-tier="a" data-name="Nama Matkul">
  <span class="box" aria-hidden="true"></span>
  <span class="pick-name">Nama Matkul</span>
</button>
```

Gunakan `data-tier="s"` untuk tier S++ dan `data-tier="a"` untuk reguler. Nilai `data-name` yang dipakai di rincian dan teks salinan, jadi pastikan sama dengan teks yang tampil.

## Struktur

```
kalkulator-bootcamp/
├── index.html    # seluruh aplikasi: markup, style, dan logika harga
└── README.md
```
