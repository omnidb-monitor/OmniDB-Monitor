# Security Policy

## Versi yang Didukung

Perbaikan keamanan hanya dirilis untuk versi mayor yang masih aktif.

| Versi | Didukung | Catatan |
|---|---|---|
| 2.0.x | Ya | Rilis produksi aktif. |
| 1.x | Tidak | Jalur V1 sudah tidak dipelihara. Migrasi ke V2. |

## Melaporkan Kerentanan

Jangan buka issue publik untuk kerentanan keamanan.

Gunakan GitHub Private Vulnerability Reporting pada repository:

    https://github.com/riski159/OmniDB-Monitoring-Dev/security/advisories/new

Sertakan informasi berikut:

| Field | Isi |
|---|---|
| Versi terdampak | Output `VersionProvider` dari `GET /health/ready`, atau tag rilis. |
| Komponen | Central API, Orchestrator, installer, atau frontend. |
| Deskripsi | Perilaku yang diamati dan dampak keamanannya. |
| Langkah reproduksi | Perintah atau permintaan HTTP minimum yang memicu masalah. |
| Bukti | Log, tangkapan layar, atau potongan kode. Redaksi semua kredensial. |

## SLA Respons

| Tahap | Target |
|---|---|
| Konfirmasi penerimaan laporan | 48 jam |
| Penilaian awal dan tingkat keparahan | 5 hari kerja |
| Perbaikan untuk temuan kritis | 30 hari |
| Perbaikan untuk temuan keparahan rendah | Rilis minor berikutnya |

## Cakupan

Termasuk dalam cakupan:

- Central API (`OmniDB.Central`) dan seluruh endpoint di bawah `/api/v2`.
- Orchestrator (`OmniDB.Collector`), termasuk jalur ingest HMAC.
- Penanganan kredensial target: AES-256 GCM, Windows DPAPI, dan penyimpanan secret.
- Installer dan skrip deployment di `installer/` dan `scripts/`.
- Frontend SPA, termasuk penanganan token dan sanitasi render.

Di luar cakupan:

- Kerentanan pada SQL Server, PostgreSQL, MySQL, atau VictoriaMetrics versi upstream. Laporkan ke vendor masing-masing.
- Deployment yang menjalankan `appsettings.json` berisi secret nyata. Konfigurasi seperti itu melanggar aturan proyek dan bukan temuan yang dapat diperbaiki di sisi kode.
- Rekayasa sosial dan pengujian fisik.

## Praktik Keamanan yang Sudah Diterapkan

- Secret tidak pernah ditulis ke `appsettings.json`. Resolusi mengikuti urutan: placeholder kosong, lalu DPAPI secret store, lalu environment variable. Aplikasi menolak start jika `Jwt:Secret` kosong.
- Kredensial target database disimpan terenkripsi di `mgmt.servers.conn_encrypted`.
- Jalur ingest Orchestrator ke Central API diamankan dengan signature HMAC-SHA256 dan validasi timestamp anti-replay.
- Akses dashboard dibatasi per role melalui RBAC dan pembatasan `allowedEngines`.

## Catatan untuk Operator

Rotasi secret membatalkan JWT yang beredar dan membuat baris `mgmt.servers.conn_encrypted` lama tidak dapat dibaca karena kunci AES berubah. Rencanakan rotasi sebagai jendela pemeliharaan dan siapkan ulang kredensial target setelahnya.
