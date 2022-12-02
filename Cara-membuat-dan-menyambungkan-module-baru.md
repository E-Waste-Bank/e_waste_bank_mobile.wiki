1. Pastikan sudah berada di branch masing-masing. (bisa cek dengan `git status`, untuk pindah branch bisa `git switch <nama_branch>`)
2. Jalankan perintah ini di terminal: `flutter create --template=package <nama_modul>`. Pastikan anda berada di *root directory* dari repo ini saat menjalankan perintah ini.
3. Di file [`pubspec.yaml` yang ada pada *root directory*](https://github.com/E-Waste-Bank/e_waste_bank_mobile/blob/main/pubspec.yaml), tambahkan modul anda pada `dependencies`. Contohnya sebagai berikut:  
    ```yaml
    ...

    dependencies:
      flutter:
        sdk: flutter

      <nama_module>:
        path: <nama_module>
    
    ...
    ```
    > NOTE: Perhatikan indentasi yang sesuai pada file `pubspec.yaml` (2 *space* per level), karena YAML sensitif terhadap indentasi (ya intinya mirip Python).

    Jika sudah ada modul **buatan anggota lain** yang didaftarkan sebagai *dependency* pada `pubspec.yaml`, tambahkan modul anda **SETELAH** modul-modul buatan anggota lain tersebut. Contohnya, jika anda ingin mendaftarkan `module_c` pada `pubspec.yaml` yang sudah berisi sebagai berikut:
    ```yaml
    ...

    dependencies:
      flutter:
        sdk: flutter

      module_a:
        path: module_a

      module_b:
        path: module_b
    
    ...
    ```
    Tambahkan modul anda setelah `module_b`, namun sebelum *dependency* lain.

4. Setelah memastikan tidak ada error (perhatikan error yang muncul di IDE), *add-commit-push* ke branch anda, kemudian PR ke staging.

Modified from: [Flutter: Mastering Modularization — In Several Ways](https://medium.com/flutter-community/mastering-flutter-modularization-in-several-ways-f5bced19101a)