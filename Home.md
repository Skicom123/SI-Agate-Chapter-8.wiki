# |Technical Design Document|
# Incremental Game

# Content version history
| Time  | Version | Author | Changes/Improvement
| ------------- | ------------- | ------------- | ------------- |
| 04-10-2021  | 0.0  | Fajar Rahmana Rajab | Initial Document | 

#Table Of Content
* [Technical Design Document](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/_new#technical-design-document)
* [Incremental Game](https://github.com/Skicom123/SI-Agate-Chapter-8/wiki/_new#incremental-game)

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