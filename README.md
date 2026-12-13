# Latihan Git — Menelusuri riwayat berkas

5 Maret 2025 · Kristian Dwi Putra

Empat commit latihan memakai pesan `filesatu`. Untuk menelusuri perubahan, baca riwayat dari commit paling awal dan bandingkan kondisi awal dengan kondisi akhir latihan.

## Berkas latihan

[filesatu.txt](./filesatu.txt) · [filedua.txt](./filedua.txt) · [filetiga.txt](./filetiga.txt)

## Memeriksa perubahan

Jalankan perintah berikut di terminal dengan Git terpasang.

```bash
git clone https://github.com/kristiandwiputra/init-24782047-kristiandwiputra.git
cd init-24782047-kristiandwiputra
git log --reverse --oneline c1a1816
git diff 178ebaa c1a1816
```
