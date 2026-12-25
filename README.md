# Shark Bot

Bot untuk membuat perubahan otomatis dan mengelola pull request pada satu repositori GitHub. Backend FastAPI menjalankan bot dan API; dashboard Flask menyediakan antarmuka kontrol. Bot berjalan dengan batas harian, batas per jam, jeda minimum, dan jendela waktu.

> **Penting:** `BOT_DRY_RUN=true` adalah mode yang disarankan untuk pengujian. Loop bot mulai otomatis saat aplikasi berjalan. Jika dry-run dinonaktifkan, bot dapat membuat perubahan, membuka pull request, dan mencoba me-merge-nya tanpa menunggu tombol `run`. Periksa konfigurasi dan izin token sebelum mengaktifkan mode live.

## Persyaratan

- Docker Desktop dengan Docker Compose v2, untuk menjalankan secara lokal.
- Personal access token GitHub dengan akses ke repositori tujuan.
- Python 3.12, jika menjalankan test di luar Docker.

## Konfigurasi

Buat `.env` dari contoh jika belum ada:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Edit `.env` dan ganti nilai contoh dengan nilai yang benar. Jangan commit `.env` atau membagikan token.

| Variabel | Kegunaan |
| --- | --- |
| `BOT_GH_TOKEN` | Token GitHub untuk akses API. |
| `BOT_OWNER` | Pemilik akun atau organisasi repositori. |
| `BOT_REPO` | Nama repositori tujuan. |
| `BOT_API_TOKEN` | Secret untuk dashboard dan endpoint API; minimal 32 karakter. |
| `BOT_BASE_BRANCH` | Branch dasar pull request, biasanya `main`. |
| `BOT_TARGET_PRS` | Target total PR, default contoh `1024`. |
| `BOT_TARGET_DATE` | Tenggat opsional. Kosong berarti target harian mengikuti batas harian. |
| `BOT_DAILY_CAP` | Batas PR harian; contoh `50`. |
| `BOT_HARD_MAX` | Batas atas tambahan untuk batas harian; contoh `60`. |
| `BOT_MAX_PR_PER_HOUR` | Batas PR dalam satu jam; contoh `20`. |
| `BOT_MIN_GAP_S` | Jeda minimum antar percobaan dalam detik; `900` berarti 15 menit. |
| `BOT_CONTENT_BUDGET_PER_HOUR` | Batas permintaan API pembuat konten per jam. |
| `BOT_MAX_FAIL_STREAK` | Jumlah kegagalan berturut-turut sebelum bot berhenti sementara. |
| `BOT_WINDOW_START_HOUR` / `BOT_WINDOW_END_HOUR` | Jam operasional, format 24 jam. |
| `BOT_TZ` | Zona waktu jadwal, contoh `Asia/Jakarta`. |
| `BOT_DRY_RUN` | `true` untuk simulasi; `false` mengizinkan operasi GitHub live. |

Nilai contoh saat ini membatasi bot hingga 50 PR per hari dengan jeda minimum 15 menit, pada pukul 09.00-23.00 WIB. Batas harian adalah batas maksimum, bukan jaminan jumlah PR.

### GitHub token

Fine-grained personal access token yang dibatasi ke repositori tujuan lebih disarankan daripada classic token. Bot memerlukan akses baca/tulis `Contents`, `Pull requests`, dan `Issues` untuk alur yang membuat branch, mengubah file, membuat PR, menambah label, dan mencoba merge. Izin akhir juga bergantung pada aturan repositori dan organisasi.

Buat API token lokal dengan:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Salin hasilnya ke `BOT_API_TOKEN` di `.env`, menggantikan placeholder contoh. Jangan masukkan token tersebut ke chat atau commit ke Git.

## Menjalankan secara lokal dengan Docker Compose

Pastikan nilai `BOT_GH_TOKEN`, `BOT_OWNER`, `BOT_REPO`, dan `BOT_API_TOKEN` sudah diisi. Biarkan `BOT_DRY_RUN=true` saat pertama kali mencoba.

```powershell
docker compose up --build
```

Buka [http://localhost:5000](http://localhost:5000), masukkan `BOT_API_TOKEN` di dashboard Flask, lalu periksa status dan nilai `dry_run`. Dashboard memanggil backend melalui proxy Flask; token API tidak dimasukkan ke URL. Port dashboard dan API Compose hanya dipublikasikan ke localhost.

Untuk melihat log:

```powershell
docker compose logs -f bot frontend
```

Hentikan dengan `Ctrl+C`. Database lokal disimpan di `./data/bot.db` dan tetap ada setelah container dihentikan.

## API

Dashboard Flask `/` dapat dibuka tanpa token, tetapi memerlukan `BOT_API_TOKEN` untuk membaca status atau menjalankan kontrol. Flask meneruskan header bearer ke API FastAPI:

```text
Authorization: Bearer <BOT_API_TOKEN>
```

| API FastAPI | Fungsi |
| --- | --- |
| `GET /status` | Status bot, kuota, dan mode simulasi. |
| `GET /runs` | Riwayat percobaan. |
| `POST /run` | Meminta satu percobaan; tetap simulasi jika `BOT_DRY_RUN=true`. |
| `POST /pause` | Menghentikan loop sementara. |
| `POST /resume` | Melanjutkan loop dan mengosongkan penghitung kegagalan. |
| `GET /health` | Health check tanpa autentikasi untuk platform deployment. |

Browser menyimpan token di `sessionStorage` untuk tab saat ini saja. Flask hanya mem-proxy rute API yang diizinkan dan tidak menyediakan proxy URL arbitrer. Jika `BOT_API_TOKEN` kosong, API menolak akses. Saat startup menemukan run lama yang belum selesai, bot tidak menutup PR atau menghapus branch secara otomatis; bot berhenti sementara dan mencatat `recovery_required` agar repositori dapat diperiksa manual.

## Deploy ke Railway

Deploy sebagai **dua service terpisah** dari repo yang sama:

1. **Bot API:** gunakan Dockerfile root. Tambahkan Volume dengan mount path **`/app/data`**, karena SQLite berada di `/app/data/bot.db`. Jangan buat domain publik untuk service ini; gunakan private networking.
2. **Dashboard:** tambahkan service kedua dari repo yang sama dan set Dockerfile path ke **`frontend/Dockerfile`**. Generate domain publik hanya untuk service dashboard.
3. Isi variabel di tab **Variables** masing-masing service. Jangan mengandalkan `.env` lokal, karena `.env` diabaikan Git:
   - Service bot memerlukan `BOT_GH_TOKEN`, `BOT_OWNER`, `BOT_REPO`, `BOT_API_TOKEN`, `BOT_DRY_RUN`, serta batas/jadwal yang diinginkan.
   - Service dashboard memerlukan nilai `BOT_API_TOKEN` yang sama dan `BOT_API_URL` yang menunjuk ke alamat private service bot, misalnya `http://<nama-private-service-bot>:8000`.
4. Biarkan `BOT_DRY_RUN=true` selama verifikasi. Bot memerlukan branch dasar yang sudah ada di GitHub.
5. Untuk health check, gunakan `/health` pada service bot dan `/` pada dashboard. Kedua Dockerfile bind ke `0.0.0.0` dan menggunakan `PORT` yang diberikan Railway.

`docker-compose.yml` ditujukan untuk lokal; kedua port hanya dipublikasikan pada localhost. Jangan membuat service bot publik. Mengubah `BOT_DRY_RUN=false` mengizinkan loop otomatis dan kontrol manual untuk melakukan operasi GitHub serta mencoba merge otomatis.

## Menjalankan test

Dengan dependensi aplikasi dan frontend tersedia:

```powershell
python -m pip install -r requirements.txt -r frontend/requirements.txt
python -m unittest discover -s tests -v
```
