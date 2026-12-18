# Kontrak API & Deployment (`facelog-flash:1.0`)

## 1. Endpoint API

### `GET /` dan `GET /docs`
Menyediakan **Web Testing Console** (Bootstrap 5 + webcam interaktif + simpan multi-karyawan di `localStorage` + log skor `/100`).

### `GET /health`
```json
{
  "status": "ok",
  "model": "facelog-flash:1.0",
  "embedding_dim": 512,
  "threshold": 0.62
}
```

### `POST /embed`
Mengekstrak satu vektor embedding `512-D` dari satu foto wajah.
- **Request:** `multipart/form-data` dengan field `photo` (`jpg`/`jpeg`/`png`/`webp`, maks `5 MB`).
- **Response `200 OK`:**
  ```json
  {
    "embedding": [0.0123, -0.0456, "... (512 float)"]
  }
  ```

### `POST /verify`
Membandingkan satu foto selfie dengan daftar vektor embedding tersimpan milik pegawai.
- **Request (`multipart/form-data`):**
  - `photo`: file gambar selfie
  - `embeddings`: JSON string array berisi 1–5 vektor `512-D` (`[[...], [...]]`)
- **Response `200 OK`:**
  ```json
  {
    "match": true,
    "distance": 0.3124,
    "threshold": 0.62
  }
  ```

### Kode Error Standar (Kompatibel `FaceVerifier.php`)

| HTTP Status | `detail` | Makna |
| :---: | :--- | :--- |
| `400` | `invalid_image` | File kosong, rusak, atau bukan gambar valid |
| `413` | `file_too_large` | Ukuran file melebihi batas (`5 MB`) |
| `422` | `no_face` | Tidak ada wajah terdeteksi oleh SCRFD `det_500m.onnx` |
| `422` | `multiple_faces` | Terdeteksi lebih dari satu wajah dalam foto |
| `422` | `spoof` | Indikasi *spoof* (bila diaktifkan) |

---

## 2. Deployment Docker / Podman

### Menjalankan dengan Docker Compose
```bash
docker compose up --build -d
```
Konfigurasi default di `docker-compose.yml`:
- **Image / Container:** `facelog-flash:1.0` (`container_name: facelog-flash`)
- **Port:** `8001:8001`
- **Env:** `WEB_CONCURRENCY=1`, `OMP_NUM_THREADS=2`, `FACE_THRESHOLD=0.62`
- **Healthcheck:** `curl -fsS http://127.0.0.1:8001/health`

### Pull Image Siap Pakai dari GHCR
Setiap *push* ke branch `main`, workflow `.github/workflows/deploy.yml` otomatis menjalankan `tests/test_inference.py` + `pytest tests/ -v`, membangun Docker image, dan mempublikasikan:
- **Container Image:** `ghcr.io/hey-harton/facelog-flash:latest` (dan tag versi `v1.0.x`)
- **GitHub Release Assets:** `face_embedder.onnx`, `det_500m.onnx`, dan `model_metadata.json`

### Deploy ke Render (Docker)
1. Buat **New Web Service** dari repositori `hey-harton/facelog-ml` (branch `main`, **Runtime: Docker**).
2. Set **Health Check Path** ke `/health`.
3. Tambahkan Environment Variables:
   - `WEB_CONCURRENCY=1` *(aman untuk Free Tier `512 MB` RAM)*
   - `FACE_THRESHOLD=0.62`
   - `CORS_ORIGINS=https://<url-service-kamu>.onrender.com`
