# Hasil Evaluasi & Benchmark

Halaman ini merangkum seluruh hasil pengujian *core model* `facelog-flash:1.0` serta perbandingan terhadap *baseline* riset sebelumnya.

---

## 1. Evaluasi *Open-Set* Core Model (`ONNX` vs `TFLite`)

Pengujian dilakukan pada **10 identitas *unseen* (*open-set*, 3.800 pasangan)** menggunakan *5-point alignment* (`det_500m.onnx`) dan `mobilefacenet`:

| Metrik Evaluasi | Nilai (`ONNX`) | Nilai (`TFLite`) |
| :--- | :---: | :---: |
| **AUC (*Area Under Curve*)** | **`0.9715`** | **`0.9715`** |
| **EER (*Equal Error Rate*)** | **`6.32%`** | **`6.32%`** |
| **Akurasi 10-Fold (mean ± std)** | **`95.79% ± 0.68%`** | **`95.79% ± 0.68%`** |
| **Akurasi @ Threshold `0.1755` (sim)** | `95.87%` | `95.87%` |
| **Precision / Recall / Specificity** | `99.32%` / `92.37%` / `99.37%` | `99.32%` / `92.37%` / `99.37%` |
| **FAR (*False Acceptance Rate*)** | **`0.63%`** | **`0.63%`** |
| **FRR (*False Rejection Rate*)** | `7.63%` | `7.63%` |
| **TAR @ FAR = 0.1 / 0.01 / 0.001** | `94.26%` / `92.63%` / `90.53%` | `94.26%` / `92.63%` / `90.53%` |
| **Identifikasi Top-1 / Top-5** | **`98.10%` / `99.52%`** | **`98.10%` / `99.52%`** |

> **Kesimpulan Paritas:** Konversi ke format **ONNX** dan **TFLite** menghasilkan metrik yang **100% identik** tanpa degradasi akurasi.

---

## 2. Benchmark Layanan Produksi `facelog-flash:1.0` (CPU)

Hasil verifikasi langsung pada layanan FastAPI + ONNX Runtime CPU:
- **Automated Test Suite (`pytest tests/ -v`):** **`10/10 PASSED`** (mencakup *smoke test* ONNX `512-D`, Web Console `/`, `/docs`, `/health`, `/embed`, `/verify`, validasi error `400/413/422`, dan CORS).
- **Latensi Embedder ONNX (*warm run*, 10× CPU):** rata-rata **`13.57 ms`**.
- **Latensi End-to-End (`det_500m.onnx` + *5-point alignment* + `mobilefacenet.onnx`) pada foto APTIVA:**
  - Foto presensi tunggal (`KI1SPm2h2T7B`): **`183.4 ms`** (`512-D`, `norm = 1.0000`) — jauh lebih cepat dari pipeline Haar sebelumnya (`487.3 ms`).
  - Foto non-wajah (`RiFpCgpFyrIn`, `azdqRTDnTcfL`): ditolak akurat sebagai `No face detected` (`~60.6–64.6 ms`).
  - Foto grup (`v1r3qrG4yPu3`): terdeteksi `7 faces` (`47.0 ms`) → ditolak sebagai `multiple_faces` sesuai kontrak Laravel.

---

## 3. Konteks Kalibrasi LFW & Simulasi `1:N` Pins (Baseline Riset)

Pada riset kalibrasi sebelumnya (`facelog-workspace`):
- **LFW `1:1` (`1.000` pasangan):** `ROC-AUC = 0.9964`, `EER = 0.90%`, `TAR @ FAR<=1% = 99.00%`.
- **Pins `1:N` *Open-Set* (`90` terdaftar + `15` unknown, `1.050` query):** pada threshold `cosine similarity = 0.38` (`cosine distance = 0.62`), menghasilkan **Rank-1 Accuracy `99.44%`**, **Open-Set FAR `0.00%`**, dan **Unknown Rejection `100.00%`**.
