# 🚀 Selenium Automation Test on LambdaTest
Repositori ini berisi skrip **Otomasi Pengujian** menggunakan **Selenium WebDriver** yang terintegrasi dengan **LambdaTest Cloud Grid**.

Proyek ini melakukan pengujian website **https://ecommerce-playground.lambdatest.io/index.php?route=common/home** di berbagai kombinasi browser dan sistem operasi (Cross-browser Testing) secara paralel tanpa perlu menginstal browser lokal.

## ✨ Fitur Utama
- **Cloud Execution**: Menjalankan tes di infrastruktur cloud LambdaTest yang stabil.
- **Cross-Browser Testing**: Verifikasi kompatibilitas di Chrome.
- **Multi-OS Support**: Pengujian di Windows 11.
- **Parallel Testing**: Menjalankan beberapa tes secara bersamaan untuk mempercepat waktu eksekusi.
- **Video & Logs**: Perekaman otomatis video sesi tes dan network logs melalui dashboard LambdaTest.

## 🛠 Teknologi
- **Bahasa Pemrograman**: [Python]
- **Framework**: Selenium WebDriver
- **Cloud Grid**: [LambdaTest](https://www.lambdatest.com/)
- **Test Runner**: [Pytest]

## ⚙️ Prasyarat
Sebelum memulai, pastikan Anda memiliki:
1.  **Akun LambdaTest**: Daftar di [lambdatest.com](https://accounts.lambdatest.com/register).
2.  **Username & Access Key**: Didapatkan dari *LambdaTest Profile > Settings*.
3.  **[Python]**: Terinstal di mesin lokal Anda.

## 🔑 Konfigurasi LambdaTest
Agar skrip dapat terhubung ke cloud LambdaTest, Anda perlu mengatur kredensial. Disarankan menggunakan **Environment Variables** agar kunci rahasia Anda tidak terekspos di kode.

Sebelum menjalankan `testing.py`, isi dua variabel ini di PowerShell (jangan ditulis di dalam kode):

```powershell
$env:LT_USERNAME = "username_kamu"
$env:LT_ACCESS_KEY = "access_key_kamu"
python testing.py
```
