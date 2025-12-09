# Laporan Mid Test: Reconnaissance & Information Gathering

**Mata Kuliah:** Jaringan Komputer / Ethical Hacking
**Nama:** Firrofiqil A’la Kadram
**NIM:** 105841115023
**Kelas:** 5A
**Target Audit:** `gowakab.go.id`

---

## 📋 Ringkasan Proyek
Repositori ini berisi dokumentasi dan laporan hasil *Penetration Testing* tahap *Reconnaissance* (Pengumpulan Informasi) terhadap infrastruktur digital Pemerintah Kabupaten Gowa. Audit dilakukan menggunakan metode **Passive Reconnaissance** (OSINT) dan **Active Reconnaissance** (Scanning).

## 📂 Struktur Repositori
* **/Laporan**: Berisi laporan resmi dalam format PDF yang mencakup metodologi, analisis, dan rekomendasi mitigasi.
* **/Documentasi**: Berisi bukti tangkapan layar (*screenshots*) hasil scanning dan temuan celah keamanan.

## 🛠️ Tools yang Digunakan
* **Reconnaissance:** Subfinder, Google Dorks, Wappalyzer.
* **Scanning:** Nmap, Wireshark.
* **Analisis:** GitHub Search, Browser DevTools.

## 🔍 Temuan Utama (Key Findings)

Berdasarkan proses audit, ditemukan beberapa celah keamanan (*vulnerabilities*) yang signifikan:

| Kategori | Tingkat Risiko | Deskripsi Temuan |
| :--- | :--- | :--- |
| **Information Disclosure** | 🔴 **Critical** | Ditemukan dokumen PDF internal (Data Pegawai & Daftar ASN) di direktori publik yang memuat **Nama Lengkap, Jabatan, dan NIP** pegawai secara gamblang. Data ini berisiko digunakan untuk serangan *Social Engineering* atau *Brute Force*. |
| **Admin Panel Exposure** | 🟠 **High** | Portal login administratif seperti **Masunggu App**, **e-SAKIP**, dan **WBS** dapat diakses dari internet publik tanpa pembatasan IP atau VPN. |
| **Directory Listing** | 🟡 **Medium** | Subdomain `disdukcapil` memiliki konfigurasi server yang menampilkan indeks direktori (`Index of /`), mengekspos struktur folder `/layanan` dan `/wp`. |
| **Source Code Leak** | 🔵 **Low** | Ditemukan artefak file SQL pada repositori pihak ketiga di GitHub yang mengekspos struktur tabel database RSUD (meskipun tanpa kredensial aktif). |

## 📸 Highlight Bukti (Evidence)

1.  **Kebocoran Data Pegawai (PDF):**
    Dokumen `DATA-PEGAWAI-DISKOMINFO-SP-2023.pdf` yang terekspos memuat daftar NIP pejabat penting.
2.  **Eksposur Halaman Login:**
    Halaman login admin Masunggu dan e-SAKIP terekspos tanpa proteksi tambahan.
3.  **Analisis Jaringan:**
    Hasil tangkapan layar Wireshark menunjukkan komunikasi protokol TCP dan TLS selama proses scanning aktif.

## 🛡️ Rekomendasi Perbaikan
1.  **Hapus Dokumen Sensitif:** Segera *takedown* dokumen PDF berisi NIP dari direktori `/wp-content/uploads/` atau lakukan sensor data.
2.  **Batasi Akses Login:** Implementasikan penggunaan **VPN** atau *IP Whitelisting* untuk mengakses halaman login administrator.
3.  **Hardening Server:** Nonaktifkan fitur *Directory Listing* pada konfigurasi web server.

---
*Disclaimer: Laporan ini dibuat semata-mata untuk tujuan pendidikan (Educational Purpose) dalam rangka pemenuhan tugas kuliah. Tidak ada tindakan perusakan yang dilakukan terhadap sistem target.*