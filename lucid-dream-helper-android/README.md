# Lucid Dream Helper Android 1.1.0

Proyek Android native Kotlin + Jetpack Compose. Folder ini terisolasi dari source WaShield dan hanya memakai workflow khusus Lucid Dream Helper.

## Source bundle

File `source-bundle/00.part` sampai `06.part` berisi arsip source terkompresi dalam Base64, dibagi agar bisa disimpan lewat GitHub Contents API. Workflow akan menggabungkan bagian-bagian ini, memverifikasi SHA-256, lalu mengekstrak source Android sebelum build.

SHA-256 arsip terkompresi:
`d8e76fecfec539db855a7deb53b2c631688c773c862138548eeed69fdcc69c1b`

## Fitur

- Dashboard ringkas dan rutinitas
- Jurnal mimpi lokal: tambah, edit, hapus, cari, tag, suasana, vividness, lucid flag
- Impor/ekspor CSV untuk migrasi jurnal desktop
- Latihan MILD bertahap
- Personal prospective-memory cue
- Reality check dan pengingat saat aplikasi terbuka
- Dream Detective (6 ronde) dan Dream Snapshot (15 detik)
- Layout responsif satu kolom dengan area bergulir dan dialog yang aman untuk layar kecil

## Build

Workflow: `.github/workflows/build-lucid-dream-helper.yml` (root repo).
Artifact: `lucid-dream-helper-android-debug`, berisi APK debug untuk uji pribadi.

## Data dan migrasi

Database Android disimpan privat di `com.gokilkeren.luciddreamhelper`. Update aplikasi dengan applicationId sama mempertahankan data Android. Database desktop dan Android tidak tersinkron otomatis; ekspor CSV di Linux Mint dan impor CSV dari aplikasi Android untuk memindahkan jurnal.

## Catatan

Aplikasi adalah alat jurnal dan latihan kebiasaan, bukan jaminan lucid dream. Mini-game melatih perhatian/memori tetapi belum terbukti secara langsung meningkatkan frekuensi lucid dream. Hindari begadang atau mengurangi waktu tidur.

Referensi:
- Tan & Fan (2023), DOI: 10.1111/jsr.13786
- Denholm (2020), DOI: 10.3389/fpsyg.2020.01746
