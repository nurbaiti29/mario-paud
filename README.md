# Mario PAUD — Petualangan Lompat

Game lari otomatis satu tombol untuk anak PAUD (usia 3–6 tahun), gaya kartun kertas (paper-cut): warna pastel hangat, bentuk membulat, garis tebal. Bukan pixel art.

**Main di browser:** https://nurbaiti29.github.io/mario-paud/

![Tampilan game](screenshot.png)

## Cara main

- Mario berlari sendiri ke kanan.
- Ketuk layar, tekan tombol **LOMPAT**, atau tekan `Spasi` / `↑` untuk melompat.
- Sentuh kotak **?** — lari berhenti dan muncul kuis bergambar.
- Tidak ada nyawa, waktu habis, atau game over.
- Kumpulkan sampai 8 bintang: 5 dari kuis, 3 bintang terbang di udara.

## Kuis PAUD

| Kuis | Isi |
| --- | --- |
| Berhitung | "Ada berapa apel?" 2–4 apel, pilihan angka + titik |
| Warna | "Mana bunga merah / biru / kuning?" |
| Bentuk | "Mana bentuk bulat / kotak / segitiga?" |
| Hewan | "Meong! Mana kucing?" lawan "Wek wek! Mana bebek?" |
| Ukuran | "Mana apel yang besar?" |

Dua pilihan jawaban bergambar besar, tanpa teks yang harus dibaca anak. Setiap soal dibacakan narator Bahasa Indonesia. Jawaban salah hanya bergoyang dan soal diulang — tidak ada hukuman.

Menu orang tua dikunci soal hitung (8 + 7) dan berisi pengaturan suara efek, narator, dan ulangi permainan.

## Gaya visual

Kartun kertas: latar krem hangat, bukit mint bertumpuk (parallax), rumput dengan tepi bergelombang, teksur butiran kertas halus, bayangan lembut, karakter berhidung bulat dengan topi merah. Semua digambar prosedural di canvas — tanpa file gambar dan tanpa internet.

## Suara narator

Memakai suara Bahasa Indonesia bawaan perangkat (Web Speech API). Bila belum ada, menu orang tua menampilkan cara memasangnya:

- Windows: Pengaturan > Waktu & Bahasa > Ucapan > Tambah suara > Indonesia.
- Android: Pengaturan > Bahasa & masukan > Output teks-ke-ucapan > unduh Bahasa Indonesia.

## Menjalankan lokal

Buka `index.html` langsung di browser, atau:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Struktur

```
index.html   seluruh game (HTML, CSS, JS) dalam satu file
screenshot.png
```