# Dashboard Data Sekolah - TECHNOGRAM

Aplikasi ini dipindahkan daripada milokopi01/data_ppd ke TECHNOGRAM pada 1 Jan 2027. Repo dan link lama kekal, tidak dipadam.

- Aplikasi live: https://technogram-kbb.github.io/data-ppd/
- Repo: https://github.com/TECHNOGRAM-KBB/data-ppd
- Database Sheet baharu (Drive TECHNOGRAM > Dashboard Data Sekolah): https://docs.google.com/spreadsheets/d/1LFNZRdsXtW21Jmqk2ia_Hqi38_o1MSDdPi3Z8eimwYs/edit
- Folder Drive: https://drive.google.com/drive/folders/1FC8uwXCXy9603SoB0z8GKdrWK7CXBe1k
- Projek Apps Script: Backend Dashboard Data Sekolah - TECHNOGRAM (dalam folder Drive di atas)
- Web App API: https://script.google.com/a/moe-dl.edu.my/macros/s/AKfycbz_py4Dd8DwTouwmilOfnGUQCpAOf6je4rLdxl2gGaQaxMOj8hFTO5GDwQDHFVg3OY-/exec

## Fail
- index.html - antara muka; window.GAS_URL menunjuk ke Web App TECHNOGRAM di atas.
- code.gs - backend penuh; membuka Sheet baharu dengan SpreadsheetApp.openById. Projek Apps Script memuatkan code.gs ini dari repo ini dan menjalankan doGet/doPost/setupSistem/binaSemulaIndeks.
- manifest.json, sw.js - PWA.

## Data dipindahkan (1 Jan 2027)
- DATA_MURID: 58,067 rekod
- DATA_GURU: 4,891 rekod
- DATA_AKP: 606 rekod
- 119 sekolah
Bilangan sama dengan database lama semasa migrasi. Fungsi migrasiDariDatabaseLama, semakDatabaseLama dan semakBilanganRekod ada dalam projek Apps Script.

## Penyelenggaraan
- Ubah code.gs dalam repo ini; backend akan memuatkan versi terkini (cache sehingga 5 minit).
- Selepas muat naik data besar, jalankan binaSemulaIndeks dalam Apps Script jika perlu.
- Jangan padam tab DATA_MURID, DATA_GURU, DATA_AKP dan INDEKS_SEKOLAH.

## Susunan baharu Sort Mudah (1 Jan 2027)
- Header Technogram DATA PENDIDIKAN KHAS KBB 2027 (header.png) lebar penuh.
- Menu: Dashboard | Cari & Tapis Semua Sekolah | Admin (Muat Naik Excel + Tetapan bawah Admin).
- Tab Murid/Guru/AKP besar, lalai Murid. Kad ringkasan Sekolah/Murid/Guru/AKP.
- Jalur sort jelas: Cari, Susun ikut, A→Z/Z→A, Tapis, Pilih Kolum, Eksport Paparan Ini; cip tapisan/susunan boleh buang; ikon ⇅ kekal kepala kolum, butang tapis 40px.
- Cari & Tapis Semua Sekolah: Papar Senarai terus tanpa wajib Kira Jumlah dahulu.
- Eksport Paparan Ini ikut carian/tapisan/susunan skrin; Eksport Semua Data Sekolah berasingan.
- Telefon: kolum nama melekat kiri, zoom cubit dibenarkan. Cache sw.js v13-sort-mudah.
- Database/backend tidak diubah dalam versi ini.
