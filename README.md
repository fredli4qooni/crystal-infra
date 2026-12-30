# CRYSTAL.AI (Credit Risk Analysis & Scoring Technology)

Platform operasional penilaian risiko kredit *end-to-end* berbasis arsitektur **polyglot microservices** dengan pola **polyrepo** (5 repositori independen), dibangun sebagai proyek portofolio **Master Class + Sertifikasi BNSP: AI Engineer (Okupasi Level 7)**.

Seluruh keputusan kredit dilengkapi penjelasan **SHAP berbahasa Indonesia**, mekanisme keberatan manusia sesuai **Pasal 10 UU No. 27 Tahun 2022 (UU PDP)**, penyamaran PII di gateway, audit keadilan (*Equal Opportunity*) dan variabel proksi, pemantauan *drift* PSI, serta kendali rilis **Canary**, **Fairness Gate**, dan **1-Click Rollback**.

---

## Arsitektur Sistem

```text
+-------------------------------------------------------------------------+
|               crystal-frontend (React 19 + Vite + Tailwind)             |
|   Login | Ringkasan | Scoring+SHAP+Batch | Appeals | MLOps | Fairness   |
+------------------------------------+------------------------------------+
                                     | REST JSON + JWT (/api/v1/*)
                                     v
+-------------------------------------------------------------------------+
|                crystal-gateway (Go 1.26, Chi + gRPC Client)             |
|  [JWT & RBAC] -> [Redis Rate Limit] -> [PII Masker] -> [Redis Cache]    |
|                                                             |           |
|  [Async Buffered Audit Pool] -----> PostgreSQL              | miss      |
|  (goroutine channel, non-blocking)                          v           |
|                                                  [Canary Router 0-100%] |
+---------------------------------------------+---------------+-----------+
                                              | gRPC Protobuf (crystal-proto)
                                              v
+-------------------------------------------------------------------------+
|          crystal-ml-engine (Python 3.12, gRPC + ONNX Runtime)           |
|  [Champion ONNX Session]   [Challenger ONNX Session]   [SHAP Explainer] |
|  [PSI & Drift Analyzer]    [Fairness Audit Engine]     [Retrain Worker] |
+-------------------------------------------------------------------------+
```

---

## Ekosistem 5 Repositori (Polyrepo)

Tempatkan kelima repositori sejajar di dalam satu direktori induk (`portfolio-crystal-ai/`) agar `docker-compose.yml` dapat membangun seluruh layanan secara langsung:

| Repositori | Peran Utama | Teknologi |
| :--- | :--- | :--- |
| [crystal-proto](https://github.com/fredli4qooni/crystal-proto) | Kontrak tunggal gRPC (`proto/credit_risk.proto`, 10 RPC) & skrip generasi stub | Protobuf, `grpc_tools.protoc` |
| [crystal-ml-engine](https://github.com/fredli4qooni/crystal-ml-engine) | Pipeline UCI 30.000 baris, 3 model ONNX, SHAP ID, audit Fairness, drift PSI, *retraining* | Python 3.12, `uv`, ONNX Runtime, LightGBM, PyTorch |
| [crystal-gateway](https://github.com/fredli4qooni/crystal-gateway) | API Gateway, PostgreSQL, Redis, JWT/RBAC, PII masking, Circuit Breaker, Canary, async audit | Go 1.26, Chi, `pgx/v5`, `go-redis/v9` |
| [crystal-frontend](https://github.com/fredli4qooni/crystal-frontend) | Web App operasional Bahasa Indonesia, Light/Dark Mode WCAG AA, tanpa *quick login* | React 19, TypeScript, Vite, Tailwind CSS v4 |
| [crystal-infra](https://github.com/fredli4qooni/crystal-infra) | Docker Compose, manifest Kubernetes (`k8s/`), CI validasi, dan `DESIGN.md` | Docker Compose, Kubernetes, GitHub Actions |

Catatan: folder `docs/` (berisi dokumen perencanaan sprint dan paket 5 dokumen BNSP Level 7) disimpan lokal dan dikecualikan oleh `.gitignore`.

---

## Menjalankan Aplikasi

### Opsi 1: Docker Compose Full Stack (Direkomendasikan)

Pastikan Docker Desktop aktif dan kelima folder repositori sejajar di `portfolio-crystal-ai/`.

```powershell
cd crystal-infra
Copy-Item .env.example .env
docker compose up --build -d
```

Akses layanan setelah seluruh *healthcheck* berstatus sehat:
- **Web App (`crystal-frontend`):** `http://localhost:5173`
- **API Gateway (`crystal-gateway`):** `http://localhost:8080` (`GET /healthz`, `GET /readyz`, `GET /metrics`)

### Opsi 2: Pengembangan Lokal (Tanpa Docker)

Jalankan tiga terminal terpisah:

```powershell
# Terminal 1: Python ML Engine (port 50051)
cd crystal-ml-engine
uv run python -m crystal_ml.server.grpc_server

# Terminal 2: Go API Gateway mode in-memory (port 8080)
cd crystal-gateway
$env:STORAGE_MODE = "memory"; $env:CACHE_MODE = "memory"
go run ./cmd/server

# Terminal 3: React Frontend (port 5173, proxy /api -> localhost:8080)
cd crystal-frontend
npm install
npm run dev
```

### Opsi 3: Kubernetes (`k8s/`)

Salin `k8s/02-secret.example.yaml` menjadi `k8s/02-secret.yaml`, isi rahasia produksi (berkas `*secret*.yaml` diabaikan Git), bangun ketiga image lokal/registri, lalu terapkan manifest:

```powershell
kubectl apply -f k8s/
kubectl -n crystal-ai get pods,svc,hpa
```

---

## Kredensial Akun Pengujian RBAC (Seeded Dev)

Antarmuka login sengaja **tidak** menyediakan tombol *quick login* maupun pengisian otomatis kata sandi. Gunakan akun berikut untuk pengujian lokal:

| Peran | Email | Kata Sandi Default Dev | Hak Akses Utama |
| :--- | :--- | :--- | :--- |
| `frontliner` | `frontliner@crystal.ai` | `CrystalFront!2026` | Ringkasan, Penilaian Kredit & Batch, ajukan & pantau keberatan milik sendiri, Audit Fairness/Model Card |
| `reviewer` | `reviewer@crystal.ai` | `CrystalReview!2026` | Seluruh hak baca operasional, putuskan keberatan manusia (`APPROVED`/`REJECTED`), lihat drift PSI & audit (baca saja) |
| `admin` | `admin@crystal.ai` | `CrystalAdmin!2026` | Akses penuh termasuk simulasi *drift*, *retraining*, kontrol *Canary*, promosi model (*Fairness Gate*), dan *rollback* |

---

## Hasil Evaluasi & Benchmark Aktual

Dataset: **UCI Default of Credit Card Clients** (OpenML ID `42477`, `30.000` baris, *stratified split* `21.000 / 4.500 / 4.500`, *positive rate* `0.2212`). Angka diambil langsung dari `crystal-ml-engine/artifacts/reports/evaluation_summary.json` (CPU `CPUExecutionProvider`):

| Model | Peran | Recall | Precision | F1 | ROC-AUC | PR-AUC | Paritas ONNX | ONNX p95 | Speedup p95 | Batch-500 ONNX |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `lr-v1.0.0` (Logistic Regression) | `baseline` | `0.7510` | `0.3504` | `0.4778` | `0.7527` | `0.4958` | `1.19e-07` | `0.0191 ms` | `13.69x` | `0.0198 ms` |
| `lgbm-v1.0.0` (LightGBM) | `challenger` | `0.7239` | `0.3825` | `0.5005` | `0.7792` | `0.5618` | `1.53e-07` | `0.0827 ms` | `16.05x` | `12.3638 ms` |
| **`mlp-v1.0.0` (PyTorch MLP)** | **`champion`** | **`0.7179`** | **`0.3935`** | **`0.5084`** | **`0.7757`** | **`0.5537`** | **`1.19e-07`** | **`0.0579 ms`** | **`5.09x`** | **`0.8262 ms`** |

Ringkasan Audit Fairness `mlp-v1.0.0`: `overall_recall=0.7179`, `max_equal_opportunity_gap=0.1230` (batas `0.15`), `max_subgroup_recall_drop=0.0305` (batas `0.05`), status **LULUS**.
Smoke test live melalui Vite proxy: `POST /api/v1/score/batch` (`50` item) selesai dalam `9.04 ms` (`5,531 req/s`), dan panggilan ulang fitur identik menghasilkan `cache_hit=True` (`0 ms`).
