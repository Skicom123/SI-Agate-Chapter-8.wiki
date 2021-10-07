# |Technical Design Document|
# Incremental Game

# Content version history
| Time  | Version | Author | Changes/Improvement
| ------------- | ------------- | ------------- | ------------- |
| 04-10-2021  | 0.0  | Fajar Rahmana Rajab | Initial Document | 

# Table Of Content
* [Technical Design Document](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/_new#technical-design-document)
* [Incremental Game](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/_new#incremental-game)
* [Content Version History](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#content-version-history)
* [Table of Content](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#table-of-content)
* [1. Introduction](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#1-introduction)
  * [1.1. _Purpose & Objective_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#11-purpose--objective)
  * [1.2. _Project Scope_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#12-project-scope)
* [2. _Technical Overview_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#2-technical-overview)
  * [2.1. _Target System Requirements_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#2-1-target-system-requirements)
  * [2.2. _Tools Used_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#2-2-tools-used)
  * [2.3. _Engines & Middleware_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#2-3-engines--middleware)
  * [2.4. _File Format_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#2-4-file-format)
  * [2.5. _Technical Code_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#2-5-technical-code)
* [3. _Technical Feature_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-technical-feature)
  * [3.1. _Unlock Resource_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-1-unlock-resource)
    * [3.1.1. _Active/Deactive Game Object_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-1-1-activedeactive-game-object)
    * [3.1.2. _Selected Implementation_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-1-2-selected-implementation)
  * [3.2. _Upgrade Level Resource_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-2-upgrade-level-resource)
    * [3.2.1. _Property with Private Access_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-1-2-selected-implementation)
    * [3.2.2. _Selected Implementation_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-2-2-selected-implementation)
  * [3.3. _Auto Collect Gold_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-3-auto-collect-gold)
    * [3.3.1. _Game Manager_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-3-1-game-manager)
    * [3.3.2. _Selected Implementation_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-2-2-selected-implementation)
  * [3.4. _Tap Collect Gold_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-4-tap-collect-gold)
    * [3.4.1. _Tap Area_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-4-1-tap-area)
    * [3.4.2. _Selected Implementation_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-4-2-selected-implementation)
  * [3.5. _Achievement_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-5-achievement)
    * [3.5.1. _Singleton Class_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-5-1-singleton-class)
    * [3.5.2. _Selected Implementation_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-5-2-selected-implementation)
  * [3.6. _Local Save Game_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-6-local-save-game)
    * [3.6.1. _PlayerPrefs_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-6-1-playerprefs)
    * [3.6.2. _Manual File Save Game_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-6-2-manual-file-save-game)
    * [3.6.3. _Selected Implementation_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-6-3-selected-implementation)
  * [3.7. _Cloud Save Game_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-7-cloud-save-game)
    * [3.7.1. _Firebase_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-7-1-firebase)
    * [3.7.2. _AWS S3 Bucket_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-7-2-aws-s3-bucket)
    * [3.7.3. _Selected Implementation_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#3-7-3-selected-implementation)
  * [4. _Technical Design_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#4-technical-design)
    * [4.1. _Class Diagram_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#4-1-class-diagram)
    * [4.2. _Activity Diagram_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#4-1-class-diagram)
  * [5. _Administrative Data_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#5-administrative-data)
    * [5.1. _Firebase_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#5-1-firebase)
    * [6. _Other Notes_](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/Home/_edit#6-other-notes)

# 1. Introduction
Incremental Game merupakan game Idle Tapper dengan _gameplay_ mengklik objek koin yang ada untuk mendapatkan koin, terdapat juga pertambahan koin otomatis perdetiknya. Game ini akan mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP).

## 1.1 _Purpose & Objective_
Incremental Game ditargetkan untuk pemain casual bermain game hanya untuk membuang waktu saja di selang-selang aktifitas para pemain. Game ini merupakan game bergenre _idle-tapper_ yang bertujuan untuk mengupgrade dari resourse sehingga daya tarik dari game game bergenre ini adalah keingintauan pemain akan level selanjutnya pada saat diupgrade.  

## 1.2 _Project Scope_
Pada game ini akan diimplementasikan fitur-fitur berikut:

* Tap to collect gold
* Auto collect gold
* Unlock resource
* Upgrade level resource
* Achievement
* Local Save Game
* Cloud Save Game

# 2. _Technical Overview_
## 2. 1. _Target System Requirements_
**Platform/OS:** Android 10, API 29

**RAM:** 512MB
## 2. 2. _Tools Used_
| User  | Tools | Use
| ------------- | ------------- | ------------- | 
| prog  | Java SDK | jdk_v1.8.0_291 and jre_v1.8.0_291-b10 | 
| prog  | Unity| 2018.3.3f1 | 
| prog  | Android SDK | Android SDK Build Tools 26 | 
| prog  | Firebase SDK | Firebase Unity SDK | 

## 2. 3. _Engines & Middleware_
Game ini akan dibuat menggunakan Unity Game Engine (2D). Menggunakan Fitur Canvas UI untuk mempermudah pengerjaan. Untuk fitur save cloud, akan menggunakan Firebase yang diakses dengan library Firebase Unity SDK.
## 2. 4. _File Format_
| | | |
| --- | --- | --- |
| Assets | .png | Gambar yang digunakan dalam game |
| Code Script | .cs | Game Script |

## 2. 5. _Technical Code_
| | |
| --- | --- |
| Platform | Android Mobile |
| Programming Language | C# |

# 3. _Technical Feature_

## 3. 1. _Unlock Resource_

Pada game Incremental Game ini terdapat _resource_ yang dapat di _unlock_ yaitu _click_,Pegawai Magang, Pegawai tetap, Manager.
_Resource_ yang terdapat pada awal permulaian game adalah _click_ lalu meng- _unlock_ Pegawai Magang dan seterusnya.

### 3. 1. 1. _Active/Deactive Game Object_
Setiap Resource Unlock Cost akan aktif ketika _game object_ resource unlock cost active.
### 3. 1. 2. _Selected Implementation_
Fitur Unlock Resource akan mengimplementasikan Active/Deactive Game Object karena lebih mudah dalam pengerjaannya.
## 3. 2. _Upgrade Level Resource_
Setiap resource dapat diupgrade level-nya sehingga mengakibatkan gold yang kita dapatkan lebih banyak sesuai level resource-nya

### 3. 2. 1. _Property with Private Access_
Setiap peningkatan level resource akan disimpan didalam property dari masing-masing resource dengan hak akses private. Jadi, setiap button “Upgrade” di-tap, maka level akan dinaikkan satu.

### 3. 2. 2. _Selected Implementation_
Fitur Upgrade Level Resource akan mengimplementasikan Private Property karena lebih mudah dalam pengerjaannya.

## 3. 3. _Auto Collect Gold_
Gold akan otomatis ter-collect setiap detik tanpa harus tap untuk collect, tetapi hanya mendapatkan 10% dari gold yang sebenarnya ketika di-tap.

### 3. 3. 1. _Game Manager_
Fungsi auto collect gold akan dieksekusi Game Manager setiap detik. Dalam fungsi tersebut terdapat fungsi yang berisi hitungan jumlah gold yang didapat.

### 3. 3. 2. _Selected Implementation_
Game Manager dipilih karena property total gold memiliki akses private sehingga harus dilakukan di dalam Game Manager.

## 3. 4. _Tap Collect Gold_
Player dapat melakukan tap ikon gold untuk mendapatkan gold lebih banyak. Banyaknya gold yang didapatkan tergantung total output gold dari setiap resource yang ter-unlock.

### 3. 4. 1. _Tap Area_
Membuat game object Tap Area dan sesuaikan dengan area yang dapat di-tap oleh player beserta tambahkan event listener onPointDown untuk mendapatkan gold.

### 3. 4. 2. _Selected Implementation_
Tap Area dipilih karena lebih akurat dan lebih simpel dalam pengimplementasiannya.

## 3. 5. _Achievement_
Ketika player meng-unlock resource baru, akan ditampilkan Achievement.

### 3. 5. 1. _Singleton Class_
Singleton untuk meng-handle player ketika unlock resource baru.

### 3. 5. 2. _Selected Implementation_
Menggunakan Singleton Class karena hanya menggunakan satu instance saja.

## 3. 6. _Local Save Game_
Ketika player keluar game, progress tidak akan ter-reset karena ada sebuah file save game.

### 3. 6. 1. _PlayerPrefs_
PlayerPrefs fitur yang didukung Unity untuk menyimpan save game.

### 3. 6. 2. _Manual File Save Game_
Membuat file save game secara manual.

### 3. 6. 3. _Selected Implementation_
PlayerPrefs dipilih karena sudah didukung oleh Unity. Pengerjaannya juga cepat dan mudah.

## 3. 7. _Cloud Save Game_
Progress game akan dikirim ke server cloud yang kita pilih

### 3. 7. 1. _Firebase_
Progress game akan dikirim ke Storage Firebase. Pengimplementasian ini memerlukan Firebase Unity SDK.

### 3. 7. 2. _AWS S3 Bucket_
Progress game akan dikirim ke Cloud Storage Amazon S3 Bucket.

### 3. 7. 3. _Selected Implementation_
Karena Firebase sudah didesain untuk digunakan pada aplikasi mobile dan juga pengerjaannya cukup simpel, maka Firebase dipilih sebagai tempat Cloud Storage untuk game Incremental Game.

# 4. _Technical Design_
## 4. 1. _Class Diagram_
![UML](https://github.com/Skicom123/SI-Agate-Chapter-8/blob/Step-1/wikiImage/Untitled%20Diagram.png)
## 4. 2. _Activity Diagram_
![](https://github.com/Skicom123/SI-Agate-Chapter-8/blob/Step-1/wikiImage/ACT%20Diagram.png)

# 5. _Administrative Data_
## 5. 1. _Firebase_
Send [me](fajarrahmanarajab@gmail.com) an email for more information.

# 6. _Other Notes_