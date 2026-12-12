# CONTRACT — Character Manager v0.7

## 1. Model (milik: [LOUREN KRISTIN BR BRAHMANA])
Package: com.unpri.charactermanager.model

| Class            | Anggota yang dipakai Controller                          |
|------------------|----------------------------------------------------------|
| Character        | new Character(name, type, level) -> IllegalArgumentException |
|                  | jika nama kosong / type null / level di luar 1-99        |
|                  | getName(), getType(), getLevel(), getHitPoints(),        |
|                  | getAttackPower()                                         |
| CharacterType    | values() (WARRIOR, MAGE, ARCHER, HEALER)                 |
| CharacterManager | addCharacter(Character)                                  |
|                  | ArrayList getAllCharacters()                             |
|                  | int getTotalCharacters()                                 |
|                  | isNameTaken                                              |
|                  | getAverageLevel()                                        |



## 2. View / FXML (milik: [LOUREN KRISTIN BR BRAHMANA])
Berkas: src/main/resources/com/unpri/charactermanager/view/CharacterView.fxml
fx:controller = com.unpri.charactermanager.view.CharacterController

| fx:id          | Tipe node  | Fungsi                                  |
|----------------|------------|-----------------------------------------|
| nameField      | TextField  | Input nama (onAction = #handleSave)     |
| typeCombo      | ComboBox   | Pilihan CharacterType                   |
| levelSpinner   | Spinner    | Input level                             |
| messageLabel   | Label      | Pesan error / sukses                    |
| cardsBox       | VBox       | Wadah kartu karakter                    |
| countLabel     | Label      | Jumlah karakter                         |
| avgLevelLabel  | Label      | Rata-rata level                         |
| statusLabel    | Label      | Ringkasan status di bar bawah           |

| Tombol | onAction       |
|--------|----------------|
| Simpan | #handleSave    |
| Reset  | #handleReset   |

## 3. Controller (milik: [NLOUREN KRISTIN BR BRAHMANA])
Class: com.unpri.charactermanager.view.CharacterController

| Method                           | Keterangan                                   |
|----------------------------------|----------------------------------------------|
| initialize()                     | Isi typeCombo, atur levelSpinner (1–99), bersihkan pesan|
| setManager(CharacterManager)     | Dipanggil oleh CharacterManagerApp           |
| handleSave()                     | Baca input -> Model -> refreshList()         |
| handleReset()                    | Kosongkan input dan pesan                    |
| refreshList()                    | Bangun ulang kartu + countLabel + avgLevelLabel |

