# character-manager-fx-kel-2# Character Manager FX v0.7 — Kelompok [Kode Kelompok]

Migrasi Character Manager dari Swing (v0.6) ke JavaFX + FXML (v0.7).
Mata Kuliah Java Visual (SIH-6406) · UNPRI Prodi Sistem Informasi.

## Anggota dan Peran
| Nama | NIM | Peran | Username GitHub | Branch |
|------|-----|-------|-----------------|--------|
| [LOUREN KRISTIN BR BRAHMANA] | [253303621270] | Model Manager      | [rennsmb] | feature/model |
| [LOUREN KRISTIN BR BRAHMANA] | [253303621270] | View Manager       | [rennsmb] | feature/view |
| [LOUREN KRISTIN BR BRAHMANA] | [253303621270] | Controller Manager | [rennsmb] | feature/controller |

## Teknologi
Java 17 · JavaFX 21 · Maven · Scene Builder · VS Code

## Cara Menjalankan
    git clone [https://github.com/rennsmb/character-manager-fx-kel-2.git]
    cd [character-manager-fx-kel-2]
    mvn javafx:run

## Struktur Project
character-manager-fx-kel-2/
│
├── .vscode/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/unpri/charactermanager/
│   │   │       ├── model/
│   │   │       │   ├── Character.java
│   │   │       │   ├── CharacterManager.java
│   │   │       │   └── CharacterType.java
│   │   │       │
│   │   │       ├── view/
│   │   │       │   └── CharacterController.java
│   │   │       │
│   │   │       └── CharacterManagerApp.java
│   │   │
│   │   └── resources/
│   │       └── com/unpri/charactermanager/view/
│   │           └── CharacterView.fxml
│   │
│   └── test/
│       └── java/
│
├── target/
│
├── .gitignore
├── CONTRACT.MD
├── image.png
├── image-1.png
├── image-2.png
├── pom.xml
└── README.md

## Alur MVC (tombol Simpan)
View (klik Simpan) -> Controller.handleSave() -> Model.addCharacter()
-> Controller.refreshList() -> View (kartu dan bar status diperbarui)

## Screenshot
![Aplikasi kosong](image.png)
![Aplikasi berisi data](image-1.png)
![Pesan error validasi](image-2.png)
![Scene Builder](docs/04-scene-builder.png)

## Bukti Model Bersih
Perintah: grep -rn "javafx\|javax.swing" src/main/java/com/unpri/charactermanager/model
Hasil: (kosong)

## Tabel Uji

## Tabel Pengujian

| No | Input | Hasil diharapkan | Hasil nyata | Lapisan yang menangkap |
|---|---|---|---|---|
| 1 | Nama kosong (`"   "`) | Pesan "Nama wajib diisi" | Sesuai harapan | Controller |
| 2 | Level `0` | Pesan "Level harus 1-99" | Sesuai harapan | Model |
| 3 | Level `100` | Pesan "Level harus 1-99" | Sesuai harapan | Model |
| 4 | Level bukan angka (`"abc"`) | Pesan "Level harus berupa angka" | Sesuai harapan | Controller |
| 5 | Nama kurang dari 3 karakter (`"Al"`) | Pesan "Nama harus 3-20 karakter" | Sesuai harapan | Controller |
| 6 | Nama mengandung angka/simbol (`"Arjuna123"`) | Pesan "Nama hanya huruf dan spasi" | Sesuai harapan | Controller |
| 7 | Nama duplikat beda huruf kapital (`"arjuna"`) | Pesan "Nama sudah dipakai" | Sesuai harapan | Controller & Model |
| 8 | Role `MAGE`, level `65` | Pesan "Level MAGE maksimal 60" | Sesuai harapan | Model |
| 9 | Nama `Gatotkaca`, role `WARRIOR`, level `10` | Karakter tersimpan, kartu tampil (HP:200, ATK:60), pesan "Tersimpan: Gatotkaca" | Sesuai harapan | Controller & Model |
| 10 | Centang filter MAGE, kemudian reset form | Daftar hanya menampilkan MAGE dan form kembali kosong tanpa pesan error | Sesuai harapan | Controller |

### Kesimpulan Pengujian

Berdasarkan 10 skenario pengujian, seluruh fitur validasi input, penambahan karakter, dan filter MAGE berjalan sesuai dengan hasil yang diharapkan.


## Kolaborasi Git
- Merge strategy: [Squash and merge / Merge commit]
- Pull Request yang sudah merged:
  - [PR #1 judul](url)
  - [PR #2 judul](url)
  - [PR #3 judul](url)

## Pembagian Kerja (jika kelompok 2 orang, tulis perangkapan peran)
Kelompok 2 beranggotakan 3 orang sehingga tidak ada perangkapan peran. Setiap anggota mengerjakan bagiannya secara terpisah sesuai arsitektur MVC:namun kelopok ini hanya 1 orang yang bekerja.

## Analisis Individu (Google Docs, Bagian E di AP22)
- [Nama 1]: [link]
- [Nama 2]: [link]
- [Nama 3]: [link]
