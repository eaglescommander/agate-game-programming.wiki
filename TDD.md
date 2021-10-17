# Technical Design Document

# **[Incremental Game]**

## Content version history

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **18-10-2021** | 0.0 | Nadhif | Initial Document |

# Table of Contents

[Technical Design Document](#_Technical_Design_Document)

[Content version history](#_Content_version_history)

[Introduction](#_Toc85392199)

[Purpose &amp; Objective](#_Toc85392200)

[Project Scope](#_Toc85392201)

[Technical Overview](#_Toc85392202)

[Target System Requirements](#_Toc85392203)

[Tools Used](#_Toc85392204)

[Engines &amp; Middleware](#_Toc85392205)

[File Format](#_Toc85392206)

[Technical Code](#_Toc85392207)

[Technical Feature](#_Toc85392208)

[Click Pada Koin](#_Toc85392209)

[Koleksi Otomatis Gold](#_Toc85392210)

[Sistem Upgrade](#_Toc85392211)

[Sistem Achievement](#_Toc85392212)

[Sistem Penyimpanan](#_Toc85392213)

[Technical Design](#_Toc85392214)

[Class Diagram](#_Toc85392215)

[Activity Diagram](#_Toc85392216)

[Reusable Codes](#_Toc85392217)

[Achievement Module](#_Toc85392218)

[Other Notes](#_Toc85392219)

## Introduction

Incremental Game merupakan sebuah game _idle clicker_ di mana pemain mengumpulkan _gold_ dengan cara menekan koin yang ada di layar berulang kali atau menunggu pengumpulan _gold_ secara otomatis. Pemain dapat menukar _gold_ tersebut untuk sebuah _upgrade_ yang meningkatkan jumlah _gold_ yang bisa didapatkannya. Setiap _upgrade_ dapat dilakukan berkali-kali dengan harga yang terus bertambah. Setiap _upgrade_ baru yang dibuka juga akan memeberikan _achievement_. Game ini juga mengimplementasikan opsi penyimpanan _online_ berupa Firebase maupun penyimpanan lokal.

### Purpose &amp; Objective

Incremental Game ditargetkan untuk pemain casual, terutama pemain game _clicker_ yang ingin menghabiskan beberapa waktu pada sela-sela aktivitas para pemain.

Target utama game ini adalah untuk membuka semua _upgrade_ dan mendapatkan semua _achievement_. Pemain dapat menekan koin yang ada di tengah layar atau menunggu sampai mendapatkan koin yang cukup untuk membeli _upgrade_, setelah itu player mengumpulkan _gold_ lagi namun dengan volume yang lebih besar.

### Project Scope

Pada game ini akan diimplementasikan fitur-fitur berikut:

- Sistem menekan koin untuk mendapatkan _gold_
- Sistem koleksi otomatis untuk mendapatkan _gold_ tanpa klik
- Sistem _upgrade_ yang menambah _gold_ yang didapat perklik dan otomatis
- Sistem _achievement_ yang dibuka jika pemain melakukan jenis _upgrade_ baru
- Sistem penyimpanan lokal dan _cloud_ menggunakan Firebase

## Technical Overview

### Target System Requirements

**Platform/OS** : Android 4.1 API level 16

**RAM** : 512 MB

### Tools Used

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Programmer** | Java SDK | **jdk\_v1.8.0 and jre\_v1.8.0** |
| **Programmer** | Unity | **Ver 2018.3.3f1** |
| **Programmer** | Firebase SDK | **Ver 8.3.0** |

### Engines &amp; Middleware

Game ini dibuat menggunakan Unity2D game engine. Game ini juga menggunakan Firebase sebagai sarana penyimpanan data secara _cloud_.

### File Format

| **Assets** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Image used in game |
| **Code script** | .cs | Game script |

### Technical Code

#### Technical specification

| **Type** | **Description** |
| --- | --- |
| **Platform:** | Android Mobile |
| **Programming language:** | C# |

## Technical Feature

### Click Pada Koin

Pada game, pemain dapat menekan koin di layar untuk mendapatkan _gold_.

#### Solution 1

Buat sebuah _sprite_ koin yang dengan sebuah area yang hanya dapat ditekan di koin tersebut saja. Penekanan dilakukan dengan script pada koin.

#### Solution 2

Buat _sprite_ dan area menekan secara terpisah agar player tidak harus menekan tepat pada koin. Penekanan dilakukan dengan script pada area.

#### Selected Implementation

Solusi 2 dipilih untuk memberikan pemain keleluasaan untuk menekan tombol.

### Koleksi Otomatis Gold

Pada game, pemain dapat mendapatkan _gold_ secara otomatis meskipun tidak menekan koin

#### Solution 1

Membuat fungsi _collect_ yang dicek setiap _update_ dari game.

#### Solution 2

Membuat fungsi _collect_ yang di chain dari coroutine _collect_ sebelumnya.

#### Selected Implementation

Solusi 1 dipilih karna memanfaatkan fungsi _update_ yang sudah menjadi dasar dari Unity.

### Sistem Upgrade

Pada game, pemain dapat menukar _gold_ untuk _upgrade_ dan mendapatkan _gain_ lebih besar.

#### Solution 1

Membuat setiap _upgrade_ sebagai script rigid yang sudah di code di dalam game.

#### Solution 2

Mengisi _upgrade_ pada editor saja sebagai bagian dari suatu array.

#### Selected Implementation

Sama seperti upgrade, solusi 2 dipilih karena lebih mudah dan solusi 1 dikhawatirkan membutuhkan pattern dan inheritance untuk menerapkan dengan baik.

### Sistem Achievement

Pada game, ketika pemain membuka suatu _upgrade_ untuk pertama kalinya, akan ada sebuah _popup_ bahwa mereka sudah membuka suatu _achievement._

#### Solution 1

Membuat setiap _achievement_ sebagai script rigid yang sudah di code di dalam game.

#### Solution 2

Mengisi _achievement_ dan tipenya pada editor saja sebagai bagian dari suatu array.

#### Selected Implementation

Sama seperti _upgrade_, solusi 2 dipilih karena lebih mudah dan solusi 1 dikhawatirkan membutuhkan _pattern_ dan inheritance untuk menerapkan dengan baik.

### Sistem Penyimpanan

Pada game, progress pemain akan disimpan untuk di_load_ pada sesi selanjutnya.

#### Solution 1

Membuat penyimpanan manual jika pemain menginginkannya.

#### Solution 2

Membuat penyimpanan otomatis setiap beberapa detik.

#### Selected Implementation

Solusi 2 dipakai karna lebih cocok dengan game _idle_ agar user tidak kehilangan _progress_.

## Technical Design

### Class Diagram

![](RackMultipart20211017-4-18bfqgp_html_1c246e1327835e4f.png)

### Activity Diagram

![](RackMultipart20211017-4-18bfqgp_html_a20e5a465efd9498.png)

1. **Administrative Data**
  1. _ **Server** _

| Item | Value | Note |
| --- | --- | --- |
| None | - | - |

  2. _ **Database** _

| Item | Value | Note |
| --- | --- | --- |
| None | - | - |

  3. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Email firebase | nadhif.ap@gmail.com | Hubungi Nadhif untuk dapat detail. |
| Nama project firebase | nadhif-incremental-game | Hubungi Nadhif untuk dapat detail. |

## Reusable Codes

### Achievement Module

#### Description

Modul ini digunakan untuk mengimplementasikan sistem _achievement_. _Achievement_ yang dibuat akan dimunculkan secara _popup_ selama beberapa detik yang dapat diatur. Modul ini dapat dipasangkan dengan _controller_ lain untuk membuka beberapa _achievement_ yang bisa di _set_ sendiri pada _editor_.

Modul ini terdiri dari kelas bernama AchievementController, AchievementData, dan Achievement type yang semuanya ada di AchievementController.cs.

#### How to Use

Modul dapat dipasangkan dengan sebuah text dan popup di game. Lalu setiap _achievement_ dapat dimasukkan di editor. Untuk sistem _unlock_, modul dapat dipanggil dari script lain dengan fungsi UnlockAchievement().

## Other Notes

Proyek ini merupakan bagian dari tutorial pada course academy DILO. Pengimplementasian yang dilakukan hanyalah dasar dan game sendiri belum mempunyai judul.