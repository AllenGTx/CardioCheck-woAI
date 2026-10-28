# CardioCheck (Version Without External AI)

CardioCheck adalah aplikasi web berbasis Machine Learning (Logistic Regression) untuk melakukan penaksiran dan deteksi dini risiko penyakit kardiovaskular / jantung berdasarkan data profil kesehatan pengguna.

Aplikasi ini berjalan mandiri secara lokal/serverless tanpa bergantung pada API LLM/AI eksternal (seperti Gemini/OpenAI), sehingga lebih cepat, hemat sumber daya, dan bebas limit kuota API.

---

## 🌐 Demo & Deployment Vercel

Aplikasi ini telah dikonfigurasi agar dapat langsung di-deploy ke Vercel:
- **Link Demo Vercel**: `https://cardio-check-wo-ai.vercel.app` *(atau sesuaikan dengan domain yang diberikan oleh Vercel saat Anda mengimpor repositori)*

---

## ✨ Fitur Utama

- **Prediksi Risiko Jantung Machine Learning**: Menggunakan model Logistic Regression terlatih dengan input 11 indikator klinis (BMI, Usia, Status Merokok, Riwayat Stroke, Diabetes, dsb).
- **Analisis Kategori Risiko Cepat**:
  - 🟢 **Risiko Rendah** (< 20%): Kondisi relatif aman dengan saran pemeliharaan gaya hidup sehat.
  - 🟡 **Waspada** (20% - 49%): Terdapat beberapa faktor risiko yang perlu diperhatikan dan dievaluasi.
  - 🔴 **Risiko Tinggi** (≥ 50%): Indikasi probabilitas tinggi dan dianjurkan berkonsultasi ke dokter spesialis.
- **Kalkulator BMI Terintegrasi**: Memudahkan pengguna menghitung BMI secara otomatis dari tinggi dan berat badan.
- **Serverless Ready**: Dikonfigurasi dengan `vercel.json` dan handler Python di `api/index.py`.

---

## 💻 Cara Menjalankan di Lokal

### 1. Clone Repositori
```bash
git clone https://github.com/AllenGTx/CardioCheck-woAI.git
cd CardioCheck-woAI
```

### 2. Buat & Aktifkan Virtual Environment (Opsional tapi Direkomendasikan)
**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Jalankan Aplikasi
Anda dapat menjalankan server Flask lokal menggunakan salah satu perintah berikut:

**Opsi A (Menjalankan file lokal):**
```bash
python secapp.py
```

**Opsi B (Menjalankan via handler serverless):**
```bash
python api/index.py
```

Setelah server aktif, buka browser dan akses:
```
http://127.0.0.1:5000
```

---

## 📁 Struktur Direktori
```text
├── api/
│   └── index.py             # Entrypoint serverless function untuk Vercel
├── models/
│   ├── heart_attack_model.pkl   # Model Logistic Regression terlatih
│   └── heart_attack_scaler.pkl  # Scaler untuk normalisasi fitur
├── templates/
│   └── index.html           # Tampilan antarmuka pengguna (Tailwind CSS)
├── Asset/                   # File aset gambar statis
├── requirements.txt         # Daftar pustaka Python yang dibutuhkan
├── secapp.py                # Server Flask untuk pengujian lokal
├── vercel.json              # Konfigurasi deployment Vercel
└── README.md                # Dokumentasi proyek
```

---

## ⚠️ Disclaimer
Sistem ini dibuat untuk tujuan edukasi dan skrining awal, **bukan** sebagai pengganti diagnosa medis klinis profesional oleh dokter spesialis jantung.
