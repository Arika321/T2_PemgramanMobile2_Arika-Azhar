# 📱 Tugas Flutter E-Learning: Profile Card App  

Proyek ini merupakan bagian dari **tugas e-learning mata kuliah Pemrograman Mobile 2** menggunakan **Flutter Framework**.  
Aplikasi ini menampilkan **kartu profil (Profile Card)** yang berisi identitas pengguna, informasi kontak, serta halaman tentang aplikasi (About Page).  

Selain itu, aplikasi juga menerapkan **tema gelap (dark mode)** dan **tema terang (light mode)** yang dapat berganti secara otomatis.  

---

## 🌿 Fitur Utama Aplikasi  

| No | Fitur | Deskripsi |
|----|-------|-----------|
| 1 | **Profile Page** | Menampilkan informasi pengguna berupa nama, email, dan foto profil. |
| 2 | **About Page** | Menjelaskan informasi tentang aplikasi. |
| 3 | **Dark & Light Mode** | Aplikasi dapat berganti tema otomatis (terang ↔ gelap). |
| 4 | **Custom Theme** | Menggunakan file `app_theme.dart` untuk mengatur warna, gaya teks, dan tema aplikasi. |
| 5 | **Navigasi Halaman** | Perpindahan antar halaman menggunakan `Navigator`. |

---

##  📂 Struktur Folder
lib/
│
├── main.dart           // Entry point aplikasi
├── app_theme.dart      // Pengaturan tema light & dark
├── pages/
│   ├── profile_page.dart  // Halaman profil pengguna
│   └── about_page.dart    // Halaman tentang aplikasi
└── widgets/
    └── profile_card.dart  // Widget kartu profil pengguna

---

## 🎯 Tujuan Pembelajaran

1. Menerapkan konsep dasar **Flutter widgets** seperti `Container`, `Column`, `Row`, `Text`, `Image`, dan `Card`.  
2. Memahami cara membuat **navigasi antar halaman (Screen Navigation)** dengan `Navigator.push` dan `Navigator.pop`.  
3. Menerapkan **tema aplikasi (light & dark theme)** menggunakan file terpisah.  
4. Menunjukkan struktur dasar sebuah **project Flutter** dan cara menjalankannya di web (localhost).  
