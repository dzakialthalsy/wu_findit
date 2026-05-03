# Writeup CTF: The Phantom - Locked Drive

## Deskripsi Singkat

Diberikan sebuah file bernama `flash_drive` yang diekstrak dari flash drive terenkripsi milik pelaku bernama **The Phantom**. Tugasnya adalah membongkar binary tersebut dan menemukan flag.

File target:

```text
C:\Users\dzakialthalsyah\Downloads\flash_drive
```

---

## 1. Identifikasi Awal

Langkah pertama adalah mengidentifikasi tipe file. Dari header binary terlihat:

```text
7F 45 4C 46
```

Itu adalah magic bytes untuk **ELF**, sehingga file ini adalah **binary Linux 64-bit**.

Dari string yang berhasil diambil juga terlihat beberapa simbol penting:

- `ptrace`
- `/proc/self/status`
- `TracerPi`
- `__isoc99_scanf`
- `strlen`

Ini langsung memberi indikasi bahwa binary memiliki:

- mekanisme input interaktif
- anti-debug / anti-tracing

---

## 2. Gambaran Umum Binary

Binary utama menggunakan semacam **state machine**, dengan beberapa state yang melompat ke blok validasi berbeda. Dari analisis disassembly, alurnya kira-kira:

1. cek anti-debug
2. tampilkan banner
3. minta `Input 1`
4. minta `Input 2`
5. minta `Input 3`
6. validasi ketiga input
7. jika benar, decrypt flag

Pesan-pesan di dalam binary juga di-obfuscate memakai XOR sederhana dengan seed yang berubah setiap byte.

---

## 3. Anti-Debug

Binary memanggil:

- `ptrace`
- membuka `/proc/self/status`
- mencari string `TracerPid`

Tujuannya untuk mendeteksi apakah program sedang dijalankan di bawah debugger. Jika terdeteksi, flow akan gagal.

Karena targetnya hanya mendapatkan flag, saya tidak perlu menjalankan binary secara penuh. Saya cukup melakukan **static reversing** dan menurunkan input yang benar langsung dari logic assembly.

---

## 4. Validasi Input 1

Fungsi validator pertama menerima string sepanjang **4 byte**.

Dari disassembly, algoritmanya adalah varian **TEA-like encryption** terhadap 1 blok 32-bit dengan nilai awal pasangan:

- `v0 = input[0..3]`
- `v1 = 0`

Setelah 32 ronde, hasilnya dibandingkan dengan konstanta:

- `0x528f4dd2`
- `0xec0da7e9`

Dengan membalik prosesnya, didapat nilai plaintext:

```text
Input 1 = sham
```

---

## 5. Validasi Input 2

Fungsi validator kedua menerima string sepanjang **6 byte**.

Input diproses per pasangan karakter. Untuk setiap dua karakter `(a, b)`, dihitung dua nilai:

```text
rol4(5*a + 3*b)
rol4(2*a + 7*b)
```

Lalu dibandingkan dengan bytes target:

```text
b4 5d f6 5b 52 68
```

Bruteforce karakter printable per pasangan menghasilkan solusi unik:

- pasangan 1: `fo`
- pasangan 2: `rg`
- pasangan 3: `ed`

Sehingga:

```text
Input 2 = forged
```

---

## 6. Validasi Input 3

Fungsi validator ketiga menerima string sepanjang **12 byte**.

Pertama, binary menghitung:

- jumlah ASCII 4 byte pertama dari `Input 1`
- jumlah ASCII 6 byte pertama dari `Input 2`

Lalu kedua jumlah ini dikalikan menjadi accumulator awal.

Setelah itu, setiap byte `Input 3` diuji dengan skema:

```text
tmp = input3[i] XOR acc
tmp = rol4(tmp)
tmp harus sama dengan byte target
acc += 0x13
```

Byte target yang tertanam di binary adalah:

```text
ce dc 0c 6a fa b8 37 27 24 35 93 31
```

Dengan `Input 1 = sham` dan `Input 2 = forged`, hasil deobfuscation memberi:

```text
Input 3 = counterfeits
```

---

## 7. Jalur Sukses

Jika semua input benar, binary menampilkan pesan sukses seperti:

```text
[+] ACCESS GRANTED. SYSTEM UNLOCKED.
[!] DETECTING HIDDEN MESSAGE...
[!] DECRYPTING....
```

Kemudian binary menghitung hash **FNV-1a** dari ketiga input:

- `sham`
- `forged`
- `counterfeits`

Hash ini dipakai sebagai seed untuk mendekripsi buffer flag yang tersimpan di `.rodata`.

Hasil akhirnya adalah:

```text
FindITCTF{no_appetite_for_glittering_lies}
```

---

## 8. Final Answer

```text
Flag: FindITCTF{no_appetite_for_glittering_lies}
```

Input yang dibutuhkan:

```text
Input 1: sham
Input 2: forged
Input 3: counterfeits
```

---

## 9. Ringkasan Teknik

Teknik yang dipakai untuk solve challenge ini:

- identifikasi ELF 64-bit
- ekstraksi string statis
- pembacaan `.rodata` dan pointer function table
- analisis state machine di `.text`
- reverse algoritma TEA-like pada input 1
- brute force persamaan byte pada input 2
- pembalikan transformasi XOR + rotate pada input 3
- dekripsi flag final menggunakan hash FNV-1a

---

## 10. Catatan

Challenge ini menarik karena:

- ada anti-debug yang cukup jelas
- semua output penting di-obfuscate
- validasi input dibuat berlapis
- flag tidak langsung hardcoded sebagai plain text

Pendekatan paling efisien di sini adalah **static reverse engineering**, bukan memaksa eksekusi binary.
