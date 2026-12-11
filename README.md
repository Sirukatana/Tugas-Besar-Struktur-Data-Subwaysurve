# Tugas-Besar-Struktur-Data-Subwaysurve

<div align="center">

# 🏃‍♂️ Subway Surfers Console Simulation

**Replikasi mekanik *Subway Surfers* berbasis console, dibangun dengan struktur data linier dan nonlinier dalam C++.**

![C++](https://img.shields.io/badge/C%2B%2B-11-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Console%20(CLI)-4D4D4D?style=for-the-badge)
![Course](https://img.shields.io/badge/Mata%20Kuliah-Struktur%20Data-E31E24?style=for-the-badge)
![University](https://img.shields.io/badge/Telkom%20University-S1%20Data%20Sains-B22222?style=for-the-badge)

</div>

---

## 📖 Tentang Proyek

Proyek Tugas Besar mata kuliah **Struktur Data** (Semester Ganjil 2026/2027) yang menyederhanakan mekanik inti *Subway Surfers* ke dalam aplikasi simulasi berbasis teks. Fokusnya bukan grafis, melainkan **bagaimana data di balik gim dikelola**: koleksi karakter dan board, hierarki skin, misi harian, Word Hunt, dan profil pemain.

Setiap mekanik dipetakan ke struktur data yang paling sesuai, lengkap dengan alasan pemilihannya.

## ✨ Fitur

| Menu | Yang dilakukan |
|---|---|
| 🎮 **Play** | Memasukkan skor, koin, kunci, dan status huruf Word Hunt dari satu sesi lari. Saldo, high score, progres misi, dan Word Hunt ikut diperbarui. |
| 👤 **Me** | Menjelajahi koleksi **Karakter** dan **Board** (geser kanan/kiri), membuka dan memakai item, serta membuka dan memakai **skin** bertingkat dengan koin dan kunci. |
| 📋 **Mission** | Melihat 3 misi harian beserta progres dan reward, serta progres **Word Hunt**. |
| 🪪 **Profil** | Menampilkan username, nationality, high score, saldo koin dan kunci, jumlah koleksi, serta karakter, board, dan skin aktif. |

## 🧱 Struktur Data yang Digunakan

| Mekanik | Struktur Data | Kenapa dipilih |
|---|---|---|
| Profil pemain (`user1`, `user2`) | **Singly Linked List** | Dibaca satu arah, cukup satu pointer `next`. Mudah menambah profil dan mencarinya lewat `searchProfil`. |
| Daftar karakter & board | **Doubly Linked List** | Pemain bisa pindah ke item berikutnya **dan** sebelumnya (`next` + `prev`). |
| Item → skin | **Multi Linked List** | Tiap item punya pointer `rootSkin` ke Tree skinnya sendiri (relasi satu-ke-banyak). |
| Hierarki skin | **N-ary Tree** | Skin dibuka **bertahap**: anak baru bisa dibuka setelah parent-nya terbuka. |
| Misi harian | **Priority Queue** (berdasarkan kondisi selesai) | Misi yang lebih dulu mencapai target dipindah ke depan lalu di-*dequeue* untuk memberi reward. |
| Word Hunt | **Stack (array)** | Huruf hanya ditambah di puncak (`push`) saat ditemukan; stack penuh berarti kata lengkap. |

### 🗺️ Gambaran Hubungan Antar Struktur

```mermaid
flowchart LR
    subgraph SLL["ProfilList (Singly Linked List)"]
        direction TB
        H((head)) --> U1["ProfilNode: user1"]
        U1 -->|next| U2["ProfilNode: user2"]
    end

    U2 -.->|ProfilInfo| U2Info["Data & Struktur Internal user2<br/>(Identik dengan user1:<br/>listChar, listBoard, missionQ, wordHunt)"]

    U1 -->|ProfilInfo| Info1

    subgraph Info1["Isi ProfilInfo milik user1"]
        direction TB

        subgraph MLLChar["listChar (MLL: DLL + N-ary Tree)"]
            direction LR
            C1["ItemNode: Jake"] <-->|next / prev| C2["ItemNode: Tricky"]

            C1 -->|rootSkin| SJ0["Depth 0: Default Jake"]
            SJ0 --> SJ1["Depth 1: Dark Outfit"]
            SJ1 --> SJ2A["Depth 2 (Leaf): Star Outfit"]
            SJ1 --> SJ2B["Depth 2 (Leaf): Cyber Outfit"]

            C2 -->|rootSkin| ST0["Depth 0: Default Tricky"]
            ST0 --> ST1["Depth 1: Heart Outfit"]
            ST1 --> ST2A["Depth 2 (Leaf): Camo Outfit"]
            ST1 --> ST2B["Depth 2 (Leaf): HipHop Outfit"]
        end

        subgraph MLLBoard["listBoard (MLL: DLL + N-ary Tree)"]
            direction LR
            B1["ItemNode: Hoverboard"] <-->|next / prev| B2["ItemNode: Freestyler"]

            B1 -->|rootSkin| SB0["Depth 0: Default Board"]
            SB0 --> SB1["Depth 1: Super Jump Skin"]
            SB1 --> SB2A["Depth 2 (Leaf): Smooth Drift Skin"]
            SB1 --> SB2B["Depth 2 (Leaf): Speed Up Skin"]

            B2 -->|rootSkin| SF0["Depth 0: Default Freestyler"]
            SF0 --> SF1["Depth 1: Double Jump Skin"]
            SF1 --> SF2A["Depth 2 (Leaf): High Jump Skin"]
            SF1 --> SF2B["Depth 2 (Leaf): Super Speed Skin"]
        end

        subgraph PQ["missionQ (Priority Queue - Kondisi Selesai)"]
            direction LR
            M1["10000 Skor"] -->|next| M2["385 Koin"] -->|next| M3["13 Kunci"]
        end

        subgraph STK["wordHunt (Stack Array - Push Only)"]
            direction LR
            W1["Target: S - U - R - F<br/>(top bertambah via pushHuruf)"]
        end
    end
```

## 📂 Struktur Berkas

```text
.
├── STD.h        # Deklarasi struktur data (ADT) dan prototipe subprogram
├── STD.cpp      # Implementasi operasi primitif dan fitur utama
├── main.cpp     # Alur menu utama
└── README.md
```

## 🚀 Cara Menjalankan

Pastikan sudah terpasang compiler C++ (misalnya `g++`).

```bash
# Kompilasi
g++ -std=c++11 main.cpp STD.cpp -o subwaysurfers

# Jalankan
./subwaysurfers          # Linux / macOS
subwaysurfers.exe        # Windows
```

## 🖥️ Contoh Output

Satu sesi lari dengan skor **12000**, **400** koin, **14** kunci, dan huruf Word Hunt ditemukan:

```text
========================================
           SIMULASI LARI (RUN)
========================================
Karakter Aktif : Jake (Default Jake)
Board Aktif    : Hoverboard (Default Board)
----------------------------------------
>> NEW HIGH SCORE: 12000!
>> [MISI SELESAI] 'Harus mencapai 10000 skor' telah terpenuhi dan di-dequeue!
>> Reward +1500 Coin ditambahkan ke Profil!
>> [MISI SELESAI] 'Mendapat 385 koin' telah terpenuhi dan di-dequeue!
>> Reward +10 Key ditambahkan ke Profil!
>> [MISI SELESAI] 'Mendapat 13 kunci' telah terpenuhi dan di-dequeue!
>> Reward +2000 Coin ditambahkan ke Profil!
>> Huruf 'S' berhasil ditambahkan (Push) ke Stack Word Hunt!
```

Tampilan Tree skin karakter:

```text
|-- [Depth 0] Default Jake [UNLOCKED] (Req: 0 Coins, 0 Keys)
   |-- [Depth 1] Dark Outfit [LOCKED] (Req: 500 Coins, 5 Keys)
      |-- [Depth 2] Star Outfit [LOCKED] (Req: 1000 Coins, 15 Keys)
      |-- [Depth 2] Cyber Outfit [LOCKED] (Req: 1200 Coins, 18 Keys)
```

## 🎲 Data Awal

Setiap profil dimulai dengan **1500 koin**, **20 kunci**, dan high score 0.

**Karakter dan board**

| Item | Jenis | Status awal | Syarat unlock |
|---|---|---|---|
| Jake | Karakter | Terbuka | - |
| Tricky | Karakter | Terkunci | 1000 koin, 5 kunci |
| Hoverboard | Board | Terbuka | - |
| Freestyler | Board | Terkunci | 1200 koin, 8 kunci |

**Hierarki skin** (kedalaman 0 sampai 2: satu root, satu anak, dua leaf)

| Item | Root | Depth 1 | Depth 2 (leaf) |
|---|---|---|---|
| Jake | Default Jake | Dark Outfit (500 🪙, 5 🔑) | Star Outfit (1000 🪙, 15 🔑), Cyber Outfit (1200 🪙, 18 🔑) |
| Tricky | Default Tricky | Heart Outfit (800 🪙, 10 🔑) | Camo Outfit (1500 🪙, 20 🔑), HipHop Outfit (1600 🪙, 22 🔑) |
| Hoverboard | Default Board | Super Jump Skin (400 🪙, 5 🔑) | Smooth Drift Skin (900 🪙, 10 🔑), Speed Up Skin (950 🪙, 12 🔑) |
| Freestyler | Default Freestyler | Double Jump Skin (700 🪙, 10 🔑) | High Jump Skin (1100 🪙, 14 🔑), Super Speed Skin (1150 🪙, 15 🔑) |

**Misi harian**

| Misi | Target | Reward |
|---|---|---|
| Mencapai skor | 10.000 | 1500 koin |
| Mengumpulkan koin | 385 | 10 kunci |
| Mengumpulkan kunci | 13 | 2000 koin |

**Word Hunt**: kata **`SURF`**, reward **25 kunci** setelah semua huruf terkumpul.

## 📜 Aturan Main

- **Item** (karakter/board) dibuka dengan koin dan kunci sesuai syarat. Saat terbuka, skin root-nya ikut terbuka dan jumlah koleksi bertambah.
- **Skin** hanya bisa dibuka jika item sudah terbuka, **parent skin sudah terbuka**, dan koin serta kunci cukup.
- **Misi** diperiksa setiap sesi lari. Progres misi skor memakai skor terbaik dari semua sesi lari, sedangkan misi koin dan kunci menghitung akumulasi dari semua sesi.
- **Huruf Word Hunt** tidak bertambah otomatis: hanya di-*push* kalau pemain menjawab `y` saat ditanya.

<details>
<summary><b>🔧 Daftar subprogram</b></summary>

<br>

**Operasi primitif**

| Fungsi | Parameter | Return |
|---|---|---|
| `initProfilList` | `ProfilList &PL` | `void` |
| `createProfilNode` | `string username, string nationality` | `ProfilNode*` |
| `insertLastProfil` | `ProfilList &PL, ProfilNode* baru` | `void` |
| `searchProfil` | `ProfilList PL, string username` | `ProfilNode*` |
| `createSkinNode` | `string nama, bool unlocked, int coins, int keys` | `SkinNode*` |
| `addChildSkin` | `SkinNode* parent, SkinNode* child` | `void` |
| `printSkinTree` | `SkinNode* root, int depth = 0` | `void` |
| `searchSkin` | `SkinNode* root, string namaSkin` | `SkinNode*` |
| `initItemList` | `ItemList &L` | `void` |
| `createItemNode` | `string nama, bool unlocked, int coins, int keys, SkinNode* rootSkin` | `ItemNode*` |
| `insertLastItem` | `ItemList &L, ItemNode* baru` | `void` |
| `initMissionQueue` | `MissionQueue &Q` | `void` |
| `enqueueMission` | `MissionQueue &Q, string desc, string jenis, int target, string rType, int rQty` | `void` |
| `dequeueMission` | `MissionQueue &Q` | `void` |
| `dequeueCompletedMission` | `MissionQueue &Q, MissionNode* completedNode` | `void` |
| `initWordStack` | `WordStack &S, string target, string rType, int rQty` | `void` |
| `isStackFull` | `WordStack S` | `bool` |
| `pushHuruf` | `WordStack &S, char c` | `void` |

**Fitur utama**

| Fungsi | Parameter | Return |
|---|---|---|
| `initDefaultAccountData` | `ProfilNode* p` | `void` |
| `setupDataAwal` | `ProfilList &PL` | `void` |
| `unlockSkinFeature` | `ItemNode* item, ProfilNode* p, bool isCharacter` | `void` |
| `kelolaItemMLL` | `ItemList &L, ProfilNode* p, bool isCharacter` | `void` |
| `menuMe` | `ProfilNode* p` | `void` |
| `menuMission` | `ProfilNode* p` | `void` |
| `simulasiLari` | `ProfilNode* p` | `void` |
| `printProfilAktif` | `ProfilNode* p` | `void` |

</details>

## ⚠️ Batasan

- Berjalan murni di console tanpa GUI, animasi, audio, maupun game engine.
- Data hanya tersimpan selama program berjalan (tanpa database atau berkas eksternal).
- Belum ada dealokasi memori saat program keluar, dan input belum divalidasi penuh (misalnya huruf pada isian angka).

## 🔭 Rencana Pengembangan

- [ ] Reset misi harian dan kata Word Hunt baru setelah seluruh target selesai
- [ ] Variasi cabang Tree skin yang lebih banyak
- [ ] Dealokasi memori seluruh struktur dinamis saat keluar
- [ ] Penyimpanan progres ke berkas eksternal
- [ ] Validasi input pengguna

## 👥 Tim

Mahasiswa **S1 Data Sains, Fakultas Informatika, Telkom University**:

- Rafael Onkei Wijayanto
- Kadek Adikananda Esaputra
- Muhammad Ilham Habibi

---

<div align="center">

<sub>Proyek ini dibuat untuk keperluan akademik. *Subway Surfers* adalah karya Kiloo & SYBO Games, dan proyek ini tidak berafiliasi dengan mereka.</sub>

</div>
