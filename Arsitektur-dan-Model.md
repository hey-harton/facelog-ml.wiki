# Arsitektur & Model (`facelog-flash:1.0`)

Pipeline inferensi `facelog-flash` terdiri dari dua tahap ONNX berurutan yang berjalan sepenuhnya di CPU (`onnxruntime` `CPUExecutionProvider`) tanpa ketergantungan PyTorch maupun TensorFlow.

---

## 1. Tahap Deteksi & Alignment: `SCRFD det_500m.onnx`

Implementasi di `src/detector.py`:
- **Model Detektor:** `artifacts/det_500m.onnx` (`2.41 MB`, dari paket `buffalo_s`).
- **Pre-processing Detektor:**
  - *Letterbox resize* dengan mempertahankan aspek rasio ke kanvas `640 × 640` (`det_size = 640`).
  - Normalisasi RGB: `(pixel - 127.5) / 128.0`.
  - Multi-scale anchor strides `[8, 16, 32]`, `num_anchors = 2`, *confidence threshold* `0.5`, dan NMS `0.4`.
- **Kontrak Wajah Tunggal (APTIVA):**
  - `0` wajah terdeteksi → HTTP `422` (`no_face`).
  - `> 1` wajah terdeteksi → HTTP `422` (`multiple_faces`).
- **5-Point Landmark Affine Alignment:**
  - Menggunakan 5 titik kunci wajah (*mata kiri, mata kanan, hidung, sudut mulut kiri, sudut mulut kanan*) untuk transformasi affine (`cv2.estimateAffinePartial2D` + `cv2.warpAffine`) ke template kanonik **ArcFace `112 × 112` RGB** (`ARCFACE_DST`).
  - Menghilangkan *false positive* latar belakang dan menjaga orientasi wajah tetap konsisten meski posisi kepala miring.

---

## 2. Tahap Ekstraksi Fitur: `MobileFaceNet ArcFace (w600k_mbf)`

Implementasi di `src/embedder.py`:
- **Model Embedder:** `artifacts/face_embedder.onnx` (`13.00 MB`, salinan `mobilefacenet.onnx` *pretrained* `w600k_mbf` pada WebFace600K).
- **Spesifikasi Tensor:**
  - Input: `input` — shape `[batch, 3, 112, 112]` (`float32`), RGB, normalisasi `[-1, 1]` (`mean=[0.5, 0.5, 0.5]`, `std=[0.5, 0.5, 0.5]`).
  - Output: `embedding` — shape `[batch, 512]` (`float32`), lalu di-normalisasi $L_2$ menjadi *unit vector* ($\|\mathbf{v}\|_2 = 1.0$).

---

## 3. Metrik Kemiripan & Kalibrasi Threshold

Seluruh perbandingan dilakukan menggunakan **Cosine Distance**:

$$\text{Cosine Distance}(\mathbf{a}, \mathbf{b}) = 1 - \frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\|_2 \|\mathbf{b}\|_2} \in [0.0, 2.0]$$

Jika pegawai memiliki 1–5 foto pendaftaran di database, verifikasi mengambil **jarak minimum** (*best match*) terhadap seluruh vektor referensi.

### Pilihan Threshold (`FACE_THRESHOLD`)

| Profil | Cosine Distance ($\le$) | Setara Cosine Similarity ($>$) | Catatan Penggunaan |
| :--- | :---: | :---: | :--- |
| **Default Produksi (`balanced`)** | **`0.62`** | `0.38` | *Default* `config/api_config.json` & `docker-compose.yml` |
| **Ketat (`FAR = 0.1%`)** | `0.7882` | `0.2118` | Referensi *strict* dari evaluasi *open-set* (`model_config.json`) |
| **FAR `1%`** | `0.8354` | `0.1646` | Referensi `FAR = 1e-2` |
| **Akurasi Terbaik (`open-set`)** | `0.8245` | `0.1755` | Titik akurasi puncak (`95.87%`) pada dataset uji 10 identitas |

---

## 4. Perbandingan dengan `v0.1` (*From Scratch*)

- **`v0.1-scratch` (`4.58 MB`):** dilatih dari nol pada VGGFace2 (200 kelas, `val_acc = 29.40%`), cocok sebagai pembanding riset alur pelatihan end-to-end.
- **`facelog-flash:1.0` (`13.00 MB` + `2.41 MB` detektor):** menggunakan bobot *pretrained* WebFace600K + *5-point alignment* SCRFD sehingga akurasi verifikasi dan ketahanan kamera nyata jauh lebih tinggi, namun tetap ringan tanpa TensorFlow.
