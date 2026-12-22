<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Pelesir: aplikasi pemesanan tur

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Pelesir adalah antarmuka pemesanan tur. Wisatawan menjelajah tur dan petualangan di beranda, membuka tur dengan tab ringkasan dan ulasan, mencari, menyimpan perjalanan, dan mengubah pengaturan.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan tur contoh.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |   |
|---|---|
| <img src="https://i.postimg.cc/1XMkGDp4/Screenshot-2023-06-26-at-09-40-47.png" alt="Pelesir 1" width="200" /> | <img src="https://i.postimg.cc/L5Hdgxgr/Screenshot-2023-06-26-at-09-40-55.png" alt="Pelesir 2" width="200" /> |

Video demo: [Instagram](https://www.instagram.com/p/Ct7-MVuBwv-/)

## Latar belakang

Proyek ini melatih halaman detail bertab dan bilah bawah beranimasi gaya ular, dengan flutter_animate untuk efek masuk.

## Fitur

**Tur**
- Beranda dengan tab Tour dan Adventures.
- Detail tur dengan ringkasan dan ulasan, durasi, dan rating.
- Pencarian dan bookmark.

**Navigasi**
- Bilah bawah gaya ular untuk Beranda, Cari, Bookmark, dan Pengaturan.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | Google Fonts, flutter_svg |
| Animasi | flutter_animate |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/pelesir.git
cd pelesir
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
