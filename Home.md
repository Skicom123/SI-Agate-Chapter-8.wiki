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
    * [3.2.2. _Selected Implementation_]
  * [3.3. _Auto Collect Gold_]
    * [3.3.1. _Game Manager_]
    * [3.3.2. _Selected Implementation_]
  * [3.4. _Tap Collect Gold_]
    * [3.4.1. _Tap Area_]
    * [3.4.2. _Selected Implementation_]
  * [3.5. _Achievement_]
    * [3.5.1. _Singleton Class_]
    * [3.5.2. _Selected Implementation_]
  * [3.6. _Local Save Game_]
    * [3.6.1. _PlayerPrefs_]
    * [3.6.2. _Manual File Save Game_]
    * [3.6.3. _Selected Implementation_]
  * [3. 7. _Cloud Save Game_]
    * [3.7.1. _Firebase_]
    * [3.7.2. _AWS S3 Bucket_]
    * [3.7.3. _Selected Implementation_]
  * [4. _Technical Design_]
    * [4.1. _Class Diagram_]
    * [4.2. _Activity Diagram_]
  * [5. _Administrative Data_]
    * [5.1. _Firebase_]
    * [6. _Other Notes_]

# 1. Introduction
Incremental Game adalah game Idle Tapper dimana player diharuskan untuk meng-tap objek koin yang ada untuk mendapatkan koin tambahan selain dari koin yang otomatis didapatkan perdetiknya. Game ini akan mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP).

## 1.1 _Purpose & Objective_
Incremental Game ditargetkan untuk pemain casual yang hanya untuk killing-time saja. Game Incremental Game termasuk kedalam kategori Idle Tapper, jadi player tidak butuh banyak melakukan aksi.  Game ini bertujuan untuk meng-upgrade setiap resource yang ada untuk meningkatkan level-nya dan mendapatkan gold lebih banyak sesuai dari level _resource_ -nya.

## 1.2 _Project Scope_
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Auto collect gold
* Tap to collect gold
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
## 2. 3. _Engines & Middleware_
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
### 3. 1. 1. _Active/Deactive Game Object_
### 3. 1. 2. _Selected Implementation_
## 3. 2. _Upgrade Level Resource_
### 3. 2. 1. _Property with Private Access_
### 3. 2. 2. _Selected Implementation_
## 3. 3. _Auto Collect Gold_
### 3. 3. 1. _Game Manager_
### 3. 3. 2. _Selected Implementation_
## 3. 4. _Tap Collect Gold_
### 3. 4. 1. _Tap Area_
### 3. 4. 2. _Selected Implementation_
## 3. 5. _Achievement_
### 3. 5. 1. _Singleton Class_
### 3. 5. 2. _Selected Implementation_
## 3. 6. _Local Save Game_
### 3. 6. 1. _PlayerPrefs_
### 3. 6. 2. _Manual File Save Game_
### 3. 6. 3. _Selected Implementation_
## 3. 7. _Cloud Save Game_
### 3. 7. 1. _Firebase_
### 3. 7. 2. _AWS S3 Bucket_
### 3. 7. 3. _Selected Implementation_

# 4. _Technical Design_
## 4. 1. _Class Diagram_
## 4. 2. _Activity Diagram_

# 5. _Administrative Data_
## 5. 1. _Firebase_

# 6. _Other Notes_