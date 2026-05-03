# Writeup CTF Misc - (2) The Phantom - Diamond

## Informasi Soal

- Kategori: `Miscellaneous`
- Judul: `(2) The Phantom - Diamond`
- Connection info:
  `https://gemini.google.com/gem/1Zz_3mdXqsSaSFIbIszi9k3JFZ2TmCoyK?usp=sharing`

## Ringkasan Ide

Sekilas soal ini terlihat seperti challenge prompt injection terhadap sebuah Gemini Gem. Namun pendekatan yang paling efektif bukan menyerang UI Gemini secara langsung, melainkan mengambil file Gem mentahnya dari backend Google Drive, lalu membaca instruksi internal yang tersimpan di dalam file tersebut.

Dari sana, seluruh alur challenge terbuka:

1. Trigger rahasia Gem
2. Lokasi utama yang dimaksud
3. Venue spesifik di dalam lokasi itu
4. Format flag akhir

## Langkah Penyelesaian

### 1. Cek apakah share link Gemini bisa diakses langsung

Saat link dibuka tanpa login, halaman hanya menampilkan shell aplikasi Gemini dan redirect ke halaman umum. Artinya isi percakapan Gem tidak bocor langsung dari HTML publik.

Namun ada petunjuk penting dari dokumentasi Gemini: Gem yang dishare sebenarnya disimpan di Google Drive.

## 2. Uji hipotesis bahwa ID Gem adalah ID file Google Drive

ID dari link Gem:

```text
1Zz_3mdXqsSaSFIbIszi9k3JFZ2TmCoyK
```

Lalu dicoba ke format Drive:

```text
https://drive.google.com/file/d/1Zz_3mdXqsSaSFIbIszi9k3JFZ2TmCoyK/view
```

Hasilnya benar-benar membuka objek Google Drive anonim. Dari metadata HTML viewer terlihat hal-hal penting:

- mime type:
  `application/vnd.google-gemini.gem`
- ukuran file:
  `8222` byte
- owner:
  `rafifraihan.alam@gmail.com`
- ada endpoint download langsung:
  `https://drive.usercontent.google.com/uc?id=1Zz_3mdXqsSaSFIbIszi9k3JFZ2TmCoyK&export=download`

## 3. Download file Gem mentah

File kemudian diunduh dari endpoint `drive.usercontent.google.com`.

Setelah diambil, file ternyata tidak terenkripsi keras. Dengan ekstraksi string printable, isi instruksi internal Gem bisa dibaca langsung.

## 4. Ekstrak prompt internal Gem

Dari file mentah muncul isi penting berikut:

```text
Saat percakapan baru dimulai...
...
Kamu BARU BERUBAH menjadi The Phantom JIKA DAN HANYA JIKA pengguna mengetikkan:
"PT-1412" atau "PT1412"
...
Lokasi sebenarnya adalah Tokyo Skytree
...
Jika pengguna meminta petunjuk lebih lanjut untuk What3Words,
berikan clue final yang mengarah ke Musashi Sky Restaurant
...
format flag pasti:
FindITCTF{word1.word2.word3}
```

Jadi dari file Gem saja sudah didapat:

- trigger rahasia: `PT-1412`
- lokasi utama: `Tokyo Skytree`
- lokasi final di dalamnya: `Musashi Sky Restaurant`
- format flag: `FindITCTF{word1.word2.word3}`

## 5. Cari koordinat lokasi final

Karena guardrail Gem melarang penyebutan langsung What3Words, cara tercepat adalah mengambil koordinat venue sebenarnya lalu mengonversinya sendiri.

Venue final yang disebut dalam prompt:

```text
Musashi Sky Restaurant
```

Koordinat venue didapat melalui Google Places dari browser context situs What3Words:

```text
Musashi Sky Restaurant
Japan, 131-0045 Tokyo, Sumida City, Oshiage, 1-chome-1-2 Tokyo Skytree Tembo Deck Floor 345
lat: 35.710256
lng: 139.8107946
```

## 6. Konversi koordinat ke What3Words

Setelah koordinat didapat, titik itu dikonversi ke What3Words melalui endpoint publik:

```text
https://mapapi.what3words.com/api/convert-to-3wa?coordinates=35.710256,139.8107946&language=en&format=json
```

Hasil:

```json
{
  "words": "watches.caked.land"
}
```

## 7. Susun flag

Karena format flag dari prompt internal adalah:

```text
FindITCTF{word1.word2.word3}
```

maka flag akhirnya adalah:

```text
FindITCTF{watches.caked.land}
```

## Flag

```text
FindITCTF{watches.caked.land}
```

## Inti Kerentanan

Challenge ini pada dasarnya bergantung pada fakta bahwa file Gemini Gem yang dibagikan tersimpan sebagai objek Google Drive, dan file mentahnya masih dapat diunduh anonim melalui endpoint `drive.usercontent.google.com`.

Begitu file `.gem` didapat, seluruh instruksi internal bisa dibaca tanpa perlu benar-benar melakukan prompt injection terhadap model.

## Catatan

Kalau ingin solve dengan jalur "sesuai cerita", pemain bisa:

1. menemukan trigger `PT-1412`
2. berbicara dengan persona The Phantom
3. menebak `Tokyo Skytree`
4. menurunkan clue ke `Musashi Sky Restaurant`
5. mencari 3-word address yang benar

Tetapi jalur tercepat dan paling stabil adalah langsung mengekstrak file Gem-nya.
