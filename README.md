# Project IOS - Firebase Auth Test

Aplikasi Flutter sederhana untuk menguji integrasi Firebase Authentication dengan fitur:

- Login Email dan Password
- Daftar akun Email dan Password
- Login dengan Google
- Logout
- Cek status login otomatis saat aplikasi dibuka

Tujuan utama project ini adalah validasi integrasi Firebase Auth dengan struktur kode modular dan mudah dipahami pemula.

## Fitur Utama

1. Auth gate saat startup:
   - User sudah login -> langsung ke Home
   - User belum login -> ke Login
2. Login menggunakan Email dan Password
3. Registrasi akun baru menggunakan Email dan Password
4. Login menggunakan akun Google
5. Menampilkan email user aktif setelah login
6. Logout dan kembali otomatis ke halaman login
7. Error message jelas untuk kasus umum (password salah, email tidak valid, akun belum ada, dan lain-lain)

## Struktur Folder

lib/

- main.dart
- firebase_options.dart
- screens/
  - login_screen.dart
  - home_screen.dart
- services/
  - auth_service.dart

## Dependency

Pastikan dependency berikut ada di pubspec.yaml:

```yaml
dependencies:
  flutter:
	 sdk: flutter
  firebase_core: ^4.7.0
  firebase_auth: ^6.4.0
  google_sign_in: ^7.2.0
```

## Konfigurasi Firebase

### 1. Aktifkan Provider Login

Di Firebase Console -> Authentication -> Sign-in method:

- Email/Password: Enabled
- Google: Enabled

### 2. Android SHA-1 dan SHA-256

Untuk Google Sign-In Android, tambahkan SHA certificate ke Firebase project settings.

Perintah untuk melihat debug keystore fingerprint di PowerShell:

```powershell
keytool -list -v -keystore "$env:USERPROFILE\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android
```

Lalu masukkan nilai SHA-1 dan SHA-256 ke:
Firebase Console -> Project settings -> Your apps (Android).

Setelah update, pastikan file google-services.json sudah terbaru.

## Menjalankan Project

1. Ambil dependency:

```bash
flutter pub get
```

2. Jalankan aplikasi:

```bash
flutter run
```

## Alur Aplikasi

1. main.dart melakukan Firebase.initializeApp dengan DefaultFirebaseOptions.currentPlatform
2. AuthGate memantau authStateChanges dari FirebaseAuth
3. Jika ada user aktif, HomeScreen ditampilkan
4. Jika tidak ada user aktif, LoginScreen ditampilkan
5. LoginScreen mendukung:
   - Mode Login
   - Mode Daftar
   - Login dengan Google
6. Setelah login sukses, user otomatis masuk HomeScreen
7. Saat logout, user otomatis kembali ke LoginScreen

## Cara Testing Cepat

### A. Test Daftar Akun Baru

1. Buka aplikasi
2. Pilih opsi Daftar
3. Masukkan email baru dan password minimal 6 karakter
4. Tekan tombol Daftar
5. Pastikan masuk ke Home dan email tampil

### B. Test Login Email/Password

1. Logout jika masih login
2. Masukkan email dan password yang benar
3. Tekan Login
4. Pastikan masuk ke Home

### C. Test Login Google

1. Logout jika masih login
2. Tekan Login dengan Google
3. Pilih akun Google
4. Pastikan masuk ke Home

### D. Test Persist Session

1. Login sukses
2. Tutup aplikasi
3. Buka lagi aplikasi
4. Pastikan langsung masuk Home tanpa login ulang

### E. Test Error Handling

1. Login dengan password salah -> muncul pesan error
2. Login dengan email tidak valid -> validasi form muncul
3. Daftar dengan email yang sudah dipakai -> muncul pesan email sudah digunakan

## Troubleshooting

1. Login Google gagal di Android:
   - Pastikan SHA-1 dan SHA-256 sudah benar di Firebase
   - Pastikan google-services.json sudah terbaru
   - Jalankan ulang aplikasi setelah konfigurasi berubah

2. Provider tidak bisa dipakai:
   - Cek Authentication -> Sign-in method
   - Pastikan provider Email/Password dan Google sama-sama Enabled

3. Error network-request-failed:
   - Cek koneksi internet device/emulator

## Catatan

- Project ini fokus pada autentikasi untuk pengujian integrasi, bukan UI kompleks.
- Kode menggunakan async/await, null safety, dan struktur modular sederhana.
