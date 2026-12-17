# Panduan GitHub untuk setiap anggota

## 1. Persiapan satu kali

Instal Git, lalu buka PowerShell/terminal VS Code. Atur identitas commit sesuai akun masing-masing:

```powershell
git config --global user.name "Nama Anggota"
git config --global user.email "email-yang-terhubung-ke-GitHub"
git config --global --get user.name
git config --global --get user.email
```

Identitas ini menentukan nama/email pada commit. Pastikan email sesuai dengan akun GitHub agar kontribusi dapat dikaitkan dengan akun yang benar.

## 2. Clone repository (bukan membuat repository baru)

Minta URL repository GitHub dari ketua kelompok. Jalankan dari folder tempat proyek ingin disimpan:

```powershell
git clone URL_REPOSITORY
cd NAMA_FOLDER_REPOSITORY
```

Jangan menjalankan `git init` jika folder berasal dari hasil `git clone`.

## 3. Buat branch pribadi

Gunakan nama branch sesuai pekerjaan, misalnya:

```powershell
git switch -c feature/katalog
```

Contoh lain: `feature/jual-barang` atau `feature/keranjang`. Jangan bekerja langsung di `main`.

## 4. Periksa perubahan dan commit

Setelah mengedit dan menguji file:

```powershell
git status
git diff
```

Tambahkan hanya file yang memang dikerjakan:

```powershell
git add index.html catalog.js
git commit -m "feat: menambahkan pencarian katalog"
```

Commit berikutnya sebaiknya mewakili satu perubahan logis yang benar-benar selesai, bukan memecah perubahan secara artifisial hanya untuk memperbanyak jumlah commit.

## 5. Push branch ke GitHub

```powershell
git push -u origin feature/katalog
```

Untuk push berikutnya pada branch yang sama:

```powershell
git push
```

Setelah itu buat Pull Request dari branch pribadi ke `main`, lalu minta anggota lain meninjau sebelum digabung.

## 6. Sebelum mulai sesi kerja berikutnya

```powershell
git switch main
git pull origin main
git switch feature/katalog
git merge main
```

Jika muncul konflik, jangan asal memilih salah satu versi. Periksa bagian konflik, sepakati versi yang benar dengan pemilik perubahan, lalu uji aplikasi.

## Catatan penting

- Jangan pernah mengirim folder `.git` melalui ZIP.
- Jangan memakai akun GitHub orang lain untuk membuat commit.
- Jangan mengubah `user.name`/`user.email` hanya untuk membuat commit seolah-olah berasal dari anggota lain.
- Jangan `git push --force` ke branch bersama atau `main`.
- Jangan commit file rahasia seperti `.env`, token, atau password.
- Simpan bukti pekerjaan dan dokumentasikan kontribusi sesuai pekerjaan nyata.
