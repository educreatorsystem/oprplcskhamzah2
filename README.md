# Sistem OPR PLC — Sekolah Kebangsaan Hamzah 2

Pakej ini sedia diterbitkan melalui GitHub Pages.

## Cara menerbitkan

1. Ekstrak fail ZIP.
2. Muat naik `index.html`, `Code.gs`, `.nojekyll`, `README.md` dan folder `assets` ke bahagian utama repository GitHub.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, kemudian klik **Save**.
6. Tunggu sehingga pautan GitHub Pages dipaparkan.

Jangan ubah nama atau lokasi folder `assets` kerana header dan lencana sekolah menggunakan fail di dalam folder tersebut.

## Konfigurasi sistem

- Nama sekolah: **SEKOLAH KEBANGSAAN HAMZAH 2**
- Sheet ID: `1kntNqcAnj2Qy2JkBB5GmcG4oIhwH47Zq8qa2pCRVKXA`
- Drive Folder ID: `1l7KEf8H5S_3KQ49f4ybb8ZWf4Qa7F-y5`
- CSV rekod OPR: `gid=0`
- CSV nama guru: `gid=1130301879`
- URL Apps Script baharu telah dimasukkan ke dalam `index.html`.

> **Penting:** Semakan pada 12 Disember 2026 mendapati URL Apps Script masih memberikan nama sistem lama **Sistem OPR PLC SK Parit Merkom**. Ikuti langkah deployment di bawah menggunakan fail `Code.gs` dalam pakej ini sebelum menguji fungsi simpan.

## Apps Script

Fail `Code.gs` yang lengkap disertakan. Untuk memastikan backend menggunakan konfigurasi sekolah ini:

1. Padam semua kod lama dalam projek Apps Script.
2. Salin seluruh kandungan fail `Code.gs`.
3. Jalankan fungsi `setupSistem` sekali dan benarkan akses.
4. Pilih **Deploy → Manage deployments → Edit**.
5. Pilih **New version**.
6. Tetapkan **Execute as: Me** dan **Who has access: Anyone**.
7. Klik **Deploy**.

## Pembetulan cetakan

Versi ini mengekalkan pembetulan gambar Print Preview: sistem menukar laluan gambar kepada URL mutlak, menunggu lencana dan gambar evidens selesai dimuatkan, serta memastikan gambar kekal kelihatan semasa cetakan atau simpanan PDF.

