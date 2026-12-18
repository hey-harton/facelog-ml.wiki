# Panduan Integrasi APTIVA (Tim Informatika)

Dokumen ini menjadi panduan serah-terima resmi antara tim **Sains Data (`facelog-flash:1.0`)** dan tim **Informatika (`APTIVA`)**.

> **Kabar Penting:** Tim Informatika **tidak perlu mengubah 1 baris kode pun** di `FaceVerifier.php` (Laravel) maupun di aplikasi Flutter `pegawai` — kontrak endpoint `facelog-flash` 100% *drop-in compatible*.

---

## 1. Pilihan Menjalankan `facelog-flash`

1. **Pakai Docker Image Siap Pakai (GHCR):**
   ```bash
   docker run -d --name facelog-flash -p 8001:8001 -e FACE_THRESHOLD=0.62 ghcr.io/hey-harton/facelog-flash:latest
   ```
2. **Atau Build dari Branch `main` (`hey-harton/facelog-ml`):**
   ```bash
   git clone https://github.com/hey-harton/facelog-ml.git
   cd facelog-ml
   docker compose up --build -d
   ```
3. **Atau Integrasi Langsung ke `aptiva-web/docker-compose.yml`:**
   - Ganti isi folder `face-app/` (atau `APTIVA/backend/app/face_service/`) dengan isi branch `main` `facelog-ml`, matikan script DeepFace lama, dan biarkan service berjalan di port `8001`.

---

## 2. Konfigurasi Laravel (`backend/.env`)

```env
FACE_SERVICE_URL=http://127.0.0.1:8001
FACE_REQUIRED=true
```
- Jika dijalankan di dalam satu jaringan Docker/Podman Compose (`aptiva-net`), gunakan nama service-nya (misal `http://face-app:8001` atau `http://facelog-flash:8001`).
- Jika di-deploy ke Render/VPS terpisah, arahkan ke URL HTTPS-nya.

---

## 3. Alur Komunikasi End-to-End

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin Web (React)
    participant Mobile as Pegawai App (Flutter)
    participant Laravel as Backend Laravel (:8000)
    participant DB as Database (MariaDB/SQLite)
    participant Face as facelog-flash (:8001)

    Note over Admin,Face: 1. Pendaftaran Wajah Pegawai (Admin)
    Admin->>Laravel: POST /api/employees/{id}/face (photos[1..5])
    loop Untuk setiap foto
        Laravel->>Face: POST /embed (photo)
        Face-->>Laravel: 200 OK {embedding: [512-D]}
    end
    Laravel->>DB: Simpan ke employees.face_embedding, face_photo, face_registered_at
    Laravel-->>Admin: 200 OK

    Note over Mobile,Face: 2. Presensi Kamera (Flutter Pegawai)
    Mobile->>Laravel: POST /api/attendances/check-in (photo, latitude, longitude)
    Laravel->>Laravel: Validasi GPS & radius kantor
    Laravel->>DB: Ambil employees.face_embedding
    Laravel->>Face: POST /verify (photo, embeddings)
    Face-->>Laravel: 200 OK {match, distance, threshold}
    alt match == true (distance <= 0.62)
        Laravel->>DB: Simpan ke attendances (beserta face_score)
        Laravel-->>Mobile: 201 Created (Presensi dicatat)
    else match == false / 422
        Laravel->>DB: Catat log gagal ke face_attempts
        Laravel-->>Mobile: 403 / 422 (Presensi ditolak)
    end
```

---

## 4. Contoh Kode Frontend `admin-web` (Daftar Wajah Pegawai)

Di `admin-app` / `admin-web`, tombol **"Daftar Wajah"** memanggil endpoint Laravel `POST /api/employees/{id}/face` (bukan memanggil `facelog-flash` langsung):

```javascript
async function enrollEmployeeFace({ apiBaseUrl, token, employeeId, files }) {
  const formData = new FormData();
  Array.from(files).slice(0, 5).forEach((file) => {
    formData.append('photos[]', file);
  });

  const res = await fetch(`${apiBaseUrl}/employees/${employeeId}/face`, {
    method: 'POST',
    headers: {
      Accept: 'application/json',
      Authorization: `Bearer ${token}`,
    },
    body: formData,
  });

  const payload = await res.json().catch(() => ({}));
  if (res.ok) return payload;

  throw new Error(payload.message || `Gagal mendaftarkan wajah (HTTP ${res.status}).`);
}
```

### Tabel Penanganan Error HTTP di Klien (`admin-web` & `pegawai`)

| HTTP Status | Penyebab | Penanganan di Frontend |
| :---: | :--- | :--- |
| **`200` / `201`** | *Enrollment* atau presensi berhasil | Tampilkan pesan sukses & perbarui status |
| **`403`** | Wajah tidak cocok dengan embedding tersimpan | Tampilkan pesan penolakan & minta foto ulang |
| **`422`** | `no_face`, `multiple_faces`, `invalid_image`, wajah belum daftar, atau di luar radius GPS | Tampilkan langsung `payload.message` dari Laravel |
| **`503`** | Layanan `facelog-flash` sedang mati / tidak terjangkau | Tampilkan info layanan verifikasi wajah sedang tidak tersedia |

---

## 5. Catatan `pegawai` (Flutter) & Verifikasi `curl`

- Aplikasi Flutter sudah terintegrasi otomatis lewat `/api/attendances/check-in` dan `/check-out`. Cukup arahkan `API_URL` ke server Laravel:
  ```bash
  flutter run --dart-define=API_URL=http://10.0.2.2:8000/api   # Emulator Android
  ```
- **Penting saat ganti model:** Jika ada pegawai yang sebelumnya pernah mendaftarkan wajah dengan model lama (`Facenet512` atau `v0.1`), **daftarkan ulang wajahnya 1 kali** agar vektor `512-D` di database cocok dengan ruang vektor `facelog-flash:1.0`.

### Verifikasi Cepat (`curl`)
```bash
# 1. Cek model aktif
curl -sS http://127.0.0.1:8001/health

# 2. Login admin Laravel
curl -sS -X POST http://127.0.0.1:8000/api/login \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"email":"dev@aptiva.test","password":"admin123"}'

# 3. Enrollment wajah pegawai via Laravel
curl -sS -X POST http://127.0.0.1:8000/api/employees/1/face \
  -H "Accept: application/json" -H "Authorization: Bearer <TOKEN_ADMIN>" \
  -F "photos[]=@foto1.jpg"
```
