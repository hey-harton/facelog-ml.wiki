# Facelog ML — Dokumentasi Resmi (`facelog-flash:1.0`)

**Facelog ML** (`hey-harton/facelog-ml`) adalah layanan inferensi pengenalan wajah (*face recognition*) *stateless* berbasis **FastAPI + ONNX Runtime (CPU)** untuk ekosistem presensi pintar **APTIVA**.

Rilis produksi aktif pada branch **`main`** saat ini adalah **`facelog-flash:1.0`** — hasil *merger* antara **core model & evaluasi *open-set*** (`SCRFD det_500m.onnx` + `MobileFaceNet w600k_mbf.onnx`) dengan **sistem serving, Web Testing Console, Docker/CI-CD, dan integrasi APTIVA**.

---

## Perbandingan Versi Model

| Versi / Branch | Detektor & Alignment | Embedder | Runtime & Ukuran | Peran |
| :--- | :--- | :--- | :--- | :--- |
| **`facelog-v0.0`** | OpenCV Haar (`DeepFace`) | `Facenet512` (TensorFlow + `tf-keras`) | Berat (Docker >1,5 GB) | Baseline awal bawaan APTIVA |
| **`v0.1-scratch`** | OpenCV Haar Cascade | `MobileFaceNet` *from scratch* (VGGFace2 200 kelas) | ONNX CPU (`4.58 MB`) | Eksperimen pelatihan mandiri |
| **`v0.2-pretrained`** | OpenCV Haar Cascade | `MobileFaceNet w600k_mbf` (*pretrained*) | ONNX CPU (`12.99 MB`) | Upgrade bobot pretrained |
| **`main` (`facelog-flash:1.0`)** | **SCRFD `det_500m.onnx` + 5-Point Alignment** | **`MobileFaceNet w600k_mbf` (*pretrained*)** | **ONNX CPU (`15.41 MB` total)** | **Versi produksi aktif & final** |

---

## Arsitektur End-to-End

```mermaid
flowchart LR
    A["Kamera Web / Flutter Mobile"] --> B["Laravel API (:8000)\nFaceVerifier.php"]
    B --> C["facelog-flash (:8001)\nFastAPI + ONNX Runtime CPU"]
    C --> D["SCRFD det_500m.onnx\n5-Point Alignment 112x112"]
    D --> E["MobileFaceNet w600k_mbf\nEmbedding 512-D L2-Norm"]
    E --> F["Cosine Distance <= 0.62\n& MariaDB (face_embedding)"]
```

---

## Peta Branch GitHub (`hey-harton/facelog-ml`)

- **`main`** — `facelog-flash:1.0` (versi produksi aktif, otomatis ter-build ke GHCR & GitHub Releases).
- **`v0.2-pretrained`** — arsip versi pretrained dengan detektor Haar Cascade.
- **`v0.1-scratch`** — arsip versi *train from scratch* (`4.58 MB` ONNX).

---

## Daftar Halaman Wiki

1. **[Arsitektur & Model](Arsitektur-dan-Model)** — Pipeline deteksi SCRFD `det_500m.onnx`, *5-point affine alignment* (`112×112`), ekstraksi vektor `MobileFaceNet 512-D`, dan pengaturan *threshold* `Cosine Distance`.
2. **[Hasil Evaluasi & Benchmark](Hasil-Evaluasi-dan-Benchmark)** — Hasil uji *open-set* (`AUC 0.9715`, `Top-1 98.10%`), kalibrasi LFW/Pins, serta benchmark latensi CPU aktual (`183.4 ms` *end-to-end*, `10/10` pytest lulus).
3. **[Kontrak API & Deployment](Kontrak-API-dan-Deployment)** — Spesifikasi `/health`, `/embed`, `/verify`, kode error HTTP, Docker Compose, GHCR (`ghcr.io/hey-harton/facelog-flash:latest`), dan GitHub Releases.
4. **[Integrasi APTIVA](Integrasi-APTIVA)** — Panduan lengkap tim Informatika: topologi `docker-compose.yml`, *sequence diagram* enrollment & presensi, contoh kode React `admin-web`, `mobile-app` Flutter, dan verifikasi `curl`.
