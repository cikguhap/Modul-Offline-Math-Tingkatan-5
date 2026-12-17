# PROGRESS: Permainan Interaktif Matematik Tingkatan 5

Fail ini untuk Tingkatan 5 sahaja. Tingkatan 4 mempunyai `PROGRESS.md` sendiri dalam repo T4
(murid dan modul berbeza).

- Dikemas kini: 17 Dis 2026
- Status: **Fasa 1 diluluskan. Kerja T5 bermula selepas T4 siap** (enjin dibina dan diuji dahulu dalam repo T4).

---

## 1. Keputusan guru (17 Dis 2026)

| # | Perkara | Keputusan |
|---|---|---|
| 1 | Seni bina | `permainan.html` berasingan (satu fail HTML) |
| 2 | Pintu masuk | Tambah butang **Mod Permainan** dalam modul sedia ada (`index.html`). Ini satu-satunya perubahan yang dibenarkan pada modul |
| 3 | Sumber | `index.html` dalam repo GitHub ialah sumber kanonik |
| 4 | Log masuk | `permainan.html` guna `pengawal.js` (log masuk lobi Sekolah Maya) seperti modul |
| 5 | PROGRESS.md | Diasingkan daripada T4 |
| 6 | GitHub | Claude menolak cawangan dan membuka PR. Guru yang menggabungkan |
| 7 | Susunan | Satu bab satu cawangan; cawangan baharu selepas PR sebelumnya digabungkan |
| 8 | Jenis permainan | Claude memeriksa soalan setiap bab dan memilih (bahagian 3) |
| 9 | Pemasa | Pilihan, lalai MATI |
| 10 | Penjana baharu | Dibenarkan, dengan contoh kepada guru untuk disahkan sebelum PR |
| 11 | Liputan SP | Dipersetujui |

---

## 2. Senarai bab dan status

Modul T5 (`index.html`, commit 24946d9): 8 bab, 28 modul, 159 misi. Semua bab dwibahasa BM/EN dengan
"Saya tersangkut" + Petak Jawapan.

| Bab | Tajuk | Modul | Misi | Penjana soalan | Modul ulang kaji | Permainan |
|---|---|---|---|---|---|---|
| 1 | Ubahan | 3 | 17 | 23 | Siap | Belum |
| 2 | Matriks | 3 | 16 | 21 | Siap | Belum |
| 3 | Insurans | 3 | 18 | 17 | Siap | Belum |
| 4 | Percukaian | 4 | 24 | 24 | Siap | Belum |
| 5 | Kekongruenan, Pembesaran dan Gabungan Transformasi | 4 | 22 | 15 | Siap | Belum |
| 6 | Nisbah dan Graf Fungsi Trigonometri | 4 | 24 | 20 | Siap | Belum |
| 7 | Sukatan Serakan Data Terkumpul | 5 | 26 | 30 | Siap | Belum |
| 8 | Pemodelan Matematik | 2 | 12 | 12 | Siap | Belum |

Jurang SP sedia diketahui dalam modul (tidak ditutup oleh permainan): 2.1.1, 7.2.5, 8.1.2 (separa).

---

## 3. Pemeriksaan soalan dan pilihan permainan

Setiap modul dibuka dalam Edge tanpa rangkaian, dan setiap penjana `U.challenge` dipanggil 4 kali
(162 penjana, 648 sampel, 0 ralat).

| Bab | Aneka pilihan | Satu petak nombor | Beberapa petak (matriks, koordinat, darjah-minit) |
|---|---|---|---|
| 1 | 24 | 68 | 0 |
| 2 | 24 | 24 | 36 |
| 3 | 24 | 36 | 8 |
| 4 | 24 | 69 | 3 |
| 5 | 12 | 28 | 20 |
| 6 | 20 | 0 | 60 |
| 7 | 48 | 72 | 0 |
| 8 | 28 | 20 | 0 |

Kesimpulan: T5 banyak menggunakan petak berbilang (matriks, koordinat, darjah dan minit). Permainan
**mesti memaparkan soalan melalui `U.challenge` modul itu sendiri** supaya petak-petak ini, bantuan dan
Petak Jawapan kekal sama. Modul Teselasi (Bab 5 Modul 4) tiada penjana soalan, jadi ia kekal dalam modul sahaja.

| Bab | Permainan | Mod | Alasan | Penjana | Kekal dalam modul sahaja |
|---|---|---|---|---|---|
| 1 | **Makmal Ubahan** | Misi Berperingkat (langsung → songsang → bergabung + bos) | Hampir semua soalan nombor dalam konteks; tertib jenis ubahan penting | Guna semula | – |
| 2 | **Kunci Matriks** | Misi Berperingkat (operasi → songsang → persamaan serentak) | Setiap peringkat bergantung pada yang sebelumnya; petak matriks digunakan terus | Guna semula | – |
| 3 | **Ejen Insurans** | Kad Pantas (istilah dan jenis polisi), kemudian Misi Berperingkat (premium, deduktibel, ko-insurans) | Soalan istilah sesuai untuk keputusan pantas; pengiraan di peringkat | Guna semula | – |
| 4 | **Pegawai Cukai** | Kad Pantas (jenis cukai, pengutip), kemudian Misi Berperingkat | Modul 1 ialah aneka pilihan istilah; Modul 2–4 pengiraan berperingkat (jadual cukai sedia ada) | Guna semula | – |
| 5 | **Bengkel Transformasi** | Misi Berperingkat (kekongruenan → pembesaran → gabungan) | Soalan koordinat imej dan faktor skala | Guna semula | Teselasi (Modul 4) |
| 6 | **Perlumbaan Bulatan Unit** | Perlumbaan | 60 daripada 80 sampel ialah sudut dan nilai trigonometri; kelancaran penting | Guna semula | – |
| 7 | **Detektif Data Terkumpul** | Misi Berperingkat | Bacaan histogram, ogif (julat diterima) dan pengiraan sisihan piawai | Guna semula | – |
| 8 | **Makmal Model** | Kad Pantas (komponen pemodelan, jenis fungsi), kemudian Misi Berperingkat | Soalan pilihan tentang proses dan jenis fungsi | Guna semula | – |

Tiada penjana baharu dirancang untuk T5.

---

## 4. Seni bina

Sama seperti T4 (lihat `PROGRESS.md` repo T4 bahagian 4). Enjin disalin daripada repo T4 selepas siap,
dengan kunci T5: bahasa `modulT5-lang`, simpanan `T5-G-B0N`, `pengawal.js` `data-bilik="matematik-t5"`.
`permainan.html` tidak memuat `kiraan.js` (GoatCounter). `index.html` T5 sudah 7.5 MB, jadi permainan
berada dalam fail berasingan.

---

## 5. Susunan kerja dan cawangan

| # | Cawangan | Isi | Status |
|---|---|---|---|
| 1 | `permainan/t5-bab01` | Enjin + skrip binaan + ujian + shell + butang Mod Permainan + `sw.js` + Bab 1 | Belum (selepas T4) |
| 2–8 | `permainan/t5-bab02` … `permainan/t5-bab08` | Satu bab setiap cawangan | Belum |

Semakan sebelum bab ditanda "Selesai": sama seperti T4 (main dari awal hingga akhir, 0 ralat konsol BM/EN,
luar talian, jawapan betul/salah/Petak Jawapan disahkan, 320–390 px, tiada BM tertinggal dalam EN, blok bab
`index.html` tidak berubah).

---

## Templat arahan bab (diselaraskan dengan keputusan Fasa 1)

```
Bab: Tingkatan 5, Bab [N] - [tajuk bab]
Cawangan: permainan/t5-bab[NN], dicipta daripada main selepas PR sebelumnya digabungkan
Jenis permainan: [jenis dalam bahagian 3 PROGRESS.md ini]
Fail sasaran: permainan.html (fail tunggal bagi seluruh T5, bab ini ditambah sebagai bahagian baharu)
```

Bahagian lain templat kekal. Satu-satunya perubahan yang dibenarkan pada `index.html` ialah butang
Mod Permainan (keputusan guru 17 Dis 2026); blok bab modul mesti kekal sama bait demi bait.

---

## 6. Senarai tugasan
- [x] Fasa 1: senarai bab, pemeriksaan soalan, pilihan permainan, keputusan guru
- [ ] `permainan/t5-bab01` … `permainan/t5-bab08`

### Ralat diketahui
- Tiada lagi (belum ada kod permainan).
