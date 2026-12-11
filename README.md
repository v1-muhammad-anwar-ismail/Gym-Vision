<div align="center">

# Gym-Vision

Platform analisis postur dan teknik latihan beban berbasis **Computer Vision (MediaPipe)** dan **Web Full-Stack** untuk mendeteksi sudut persendian, mengevaluasi form gerakan, serta mencatat riwayat latihan pengguna.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-3178C6?style=flat-square&logo=react&logoColor=white)](frontend)
[![Backend](https://img.shields.io/badge/Backend-Laravel%2013%20(PHP%208.3)-FF2D20?style=flat-square&logo=laravel&logoColor=white)](backend-php)
[![AI Server](https://img.shields.io/badge/AI%20Server-FastAPI%20%2B%20MediaPipe-009688?style=flat-square&logo=fastapi&logoColor=white)](ai-server)

</div>

---

## Arsitektur & Komponen

| Direktori | Stack | Peran Utama |
|---|---|---|
| [`frontend/`](frontend) | React 19, TypeScript, Vite, `@mediapipe/pose`, Recharts | Antarmuka web (`Landing`, `Auth`, `Dashboard`), deteksi pose sisi klien, dan visualisasi histori analisis |
| [`backend-php/`](backend-php) | Laravel 13 (PHP 8.3+), Sanctum, Socialite | REST API autentikasi OTP, manajemen akun & admin, konfigurasi AI (`ai_configs`), kategori latihan, dan riwayat analisis |
| [`ai-server/`](ai-server) | FastAPI, Uvicorn, MediaPipe (`pose_landmarker_lite`), OpenCV | Pemrosesan video latihan MP4, ekstraksi pose landmark, kalkulasi sudut sendi, dan evaluasi form (opsional integrasi OpenRouter) |
| [`lifting_scanner/`](lifting_scanner) | Python, MediaPipe, OpenCV | Skrip pemindai gerakan spesifik (`bicep_curl.py`, `lateral_raise.py`, `lateral.py`) |

## Fitur Utama
- **Analisis Video & Pose Estimation:** Ekstraksi koordinat persendian kunci (bahu, siku, panggul, lutut) dan perhitungan sudut gerakan (`calculate_angle`).
- **Autentikasi & Dashboard Terpadu:** Registrasi/verifikasi OTP email, manajemen profil, riwayat login, serta histori hasil analisis latihan.
- **Konfigurasi AI Dinamis:** Manajemen endpoint/provider AI dan skrip kategori latihan melalui panel admin backend.
- **Multi-Bahasa UI:** Dukungan terjemahan pada antarmuka `frontend` (`src/i18n`).

## Cara Menjalankan Secara Lokal

### 1. AI Server (`ai-server/`)
```bash
cd ai-server
python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
echo PORT=7002 > .env
uvicorn main:app --host 0.0.0.0 --port 7002
```
*(Detail alur kerja tersedia di [ai-server/README.md](ai-server/README.md).)*

### 2. Backend API (`backend-php/`)
```bash
cd backend-php
composer run setup
php artisan serve
```

### 3. Frontend (`frontend/`)
```bash
cd frontend
npm install
npm run dev
```

## Lisensi
Proyek ini dilisensikan di bawah **[MIT License](LICENSE)**.
