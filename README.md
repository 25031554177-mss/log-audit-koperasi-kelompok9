# Evaluasi Keamanan Sistem Log Audit Koperasi Mahasiswa

Proyek Studi Kasus Mata Kuliah **Keamanan dan Integritas Data** — Semester Gasal 2026/2027  
Program Studi S1 Sains Data, FMIPA, Universitas Negeri Surabaya

## Identitas Kelompok 9
| No | Nama Lengkap | NIM |
| --- | --- | --- |
| 1 | Nabil Aryo Suharnoto | 25031554092 |
| 2 | Aulia Lutfi Tri Malika | 25031554134 |
| 3 | Leonard Saputra | 25031554230 |
| 4 | Moses Yeshara Freno | 25031554177 |

## Konfigurasi Eksperimen
* **Seed:** `9237`
* **Jumlah entri:** `5000` (data sintetis)
* **Ukuran batch Merkle:** `500` (10 checkpoint)
* **Algoritma tanda tangan:** `Ed25519`
* **ID Konfigurasi:** `bc9d9cfe`

## Primitif Kriptografi yang Digunakan
* **Hash chain (SHA-256)** — mengaitkan setiap entri dengan entri sebelumnya untuk integritas dan urutan.
* **Merkle tree (SHA-256)** — meringkas setiap batch menjadi satu root dan menghasilkan bukti per baris.
* **HMAC-SHA256** — tag autentikasi simetris pada setiap entri.
* **Ed25519** — tanda tangan digital asimetris bendahara pada setiap checkpoint (nomor batch, jumlah entri, root Merkle, dan waktu).

## Ringkasan Hasil Pengujian (7 Skenario Serangan)
| Skenario Serangan | V-hash | V-hmac | V-ttd |
| --- | --- | --- | --- |
| A1. Ubah nilai satu baris | Terdeteksi | Terdeteksi | Terdeteksi |
| A2. Hapus satu baris di tengah | Terdeteksi | Terdeteksi | Terdeteksi |
| A3. Sisipkan baris palsu | Terdeteksi | Terdeteksi | Terdeteksi |
| A4. Tukar urutan dua baris | Terdeteksi | Terdeteksi | Terdeteksi |
| A5. Hitung ulang hash tanpa kunci | LOLOS | Terdeteksi | Terdeteksi |
| A6. Hitung ulang dengan kunci HMAC bocor | LOLOS | LOLOS | Terdeteksi |
| A7. Memotong entri terakhir (truncation) | LOLOS | LOLOS | Terdeteksi |
| **Tingkat Deteksi** | **4/7 (57%)** | **5/7 (71%)** | **7/7 (100%)** |

## Isi Repositori
* Notebook implementasi dan analisis (`.ipynb`)
* `Laporan_Akhir_KID_Kelompok9.docx` — laporan akhir evaluasi keamanan
* `konfig_kelompok.json` — metadata konfigurasi Kelompok 9
* `grafik1_deteksi.png` — matriks deteksi serangan
* `grafik2_waktu.png` — perbandingan waktu verifikasi penuh vs bukti Merkle

## Cara Menjalankan Notebook
1. Pastikan Python 3.10+ terpasang.
2. Install paket yang dibutuhkan:
   ```bash
   pip install cryptography pandas matplotlib
