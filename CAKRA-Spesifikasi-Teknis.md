# CAKRA — Spesifikasi Teknis Lengkap

### Ekosistem Manajemen Talenta & Pembinaan Karier–Integritas Polri | Dokumen Arsitektur Teknis

> **Prinsip pemandu:** AI bukan mesin sistem ini — ia satu lapis. Jalur keputusan (eligibility, scoring, EWS) memakai **rules deterministik + ML klasik yang terkalibrasi & teruji-bias**, bukan LLM. LLM dipakai untuk tugas *bahasa* (ekstraksi, RAG, penjelasan natural). Setiap keputusan harus *dapat dijelaskan, dapat diaudit, dan tetap di tangan manusia*.

-----

## 1. Lima Aturan Arsitektur Teknis

1. **Deterministik di jalur yang menggugurkan/memeringkat orang.** Eligibility = rules engine. Scoring = MCDM transparan. Tidak ada kotak hitam yang memutus karier.
1. **ML klasik untuk prediksi, bukan LLM.** EWS, matching, anomali → model tabular terkalibrasi (XGBoost/LightGBM/regresi), bukan generative.
1. **LLM hanya untuk bahasa.** Ekstraksi teks→terstruktur, RAG, draft penjelasan. Outputnya selalu divalidasi, tidak pernah jadi keputusan final.
1. **Explainability wajib di tiap lapis.** Rules → jejak aturan; ML → SHAP; LLM → grounding + sitasi sumber.
1. **Privacy & security by design.** On-premise, tersegmentasi, RBAC, audit append-only, enkripsi. Data ini target bernilai tinggi.

-----

## 2. Matriks Tugas → Metode → Model (inti dokumen)

Legenda metode: **[R]** Rules deterministik · **[ML]** Machine learning klasik · **[STAT]** Statistik · **[LLM]** Large language model · **[ETL]** Pipeline data · **[EMB]** Embedding/retrieval

|#                       |Modul / Fungsi             |Tugas                                 |Metode     |Model/Teknik konkret                                                |
|------------------------|---------------------------|--------------------------------------|-----------|--------------------------------------------------------------------|
|**UKUR**                |                           |                                      |           |                                                                    |
|1                       |Ingest 13 Komponen         |Tarik data SIPK/SIPP/Pusdokkes dll    |[ETL]      |Connector + staging; **tanpa AI**                                   |
|2                       |KIPP 360° — pengumpulan    |Form mobile berkala + saat asesmen    |[R]        |Scheduler + form engine; **tanpa AI**                               |
|3                       |KIPP/Catpers — teks bebas  |Narasi → sinyal terstruktur           |[LLM]      |Ekstraksi, model **kecil 4–8B** (volume)                            |
|4                       |Assessment Center          |Ingest hasil asesor                   |[ETL]      |**Tanpa AI**                                                        |
|**PUTUSKAN**            |                           |                                      |           |                                                                    |
|5                       |Eligibility filter         |Gugur/lolos syarat jabatan            |**[R]**    |**Decision table / DMN** — deterministik, wajib                     |
|6                       |Scoring & ranking          |Skor komposit per profil jabatan      |**[STAT]** |**MCDM: AHP** (bobot) + **TOPSIS/weighted-sum** (peringkat)         |
|7                       |Job-fit matching (opsional)|Saran kandidat non-obvious            |[ML][EMB]  |Similarity embedding profil↔jabatan; **advisory, uji-bias**         |
|8                       |Penjelasan shortlist       |“Mengapa peringkat ini”               |[LLM]      |Draft natural dari skor deterministik, model **35B-A3B**            |
|**TEMPATKAN**           |                           |                                      |           |                                                                    |
|9                       |Deviation logging          |Catat penyimpangan Wanjak             |[R]        |Workflow + audit log; **tanpa AI**                                  |
|10                      |Anomali keputusan          |Deteksi pola janggal                  |[ML]       |Isolation Forest / statistik kontrol                                |
|**KEMBANGKAN**          |                           |                                      |           |                                                                    |
|11                      |Gap → pengembangan         |Cocokkan gap ke kursus/mentor         |[R][EMB]   |Rules + retrieval semantik                                          |
|12                      |Draft IDP                  |Susun rencana pengembangan            |[LLM]      |Generasi, model **35B-A3B**                                         |
|13                      |Tanya-jawab materi         |Asisten belajar                       |[LLM][EMB] |**RAG**                                                             |
|**LINDUNGI**            |                           |                                      |           |                                                                    |
|14                      |**EWS — prediksi risiko**  |Tandai personel berisiko dini         |**[ML]**   |**Gradient boosting / survival model**, terkalibrasi, uji-bias, SHAP|
|15                      |Penjelasan faktor risiko   |Akar masalah per individu             |[ML][LLM]  |SHAP → LLM merangkai narasi                                         |
|16                      |Wellbeing monitoring       |Sinyal stres/burnout                  |[STAT][LLM]|Tren + ambang; sentimen teks (hati-hati privasi)                    |
|17                      |Rekomendasi intervensi     |Intervensi sesuai profil risiko       |[R][LLM]   |Rules pemetaan + draft LLM                                          |
|**VALIDASI**            |                           |                                      |           |                                                                    |
|18                      |Pelacakan outcome          |Kinerja & pelanggaran pasca-penempatan|[ETL]      |**Tanpa AI**                                                        |
|19                      |Kalibrasi ulang model      |Tuning bobot KIPP/MCDM & EWS          |[ML][STAT] |Analisis faktor prediktif outcome; retraining                       |
|**OVERLAY & GOVERNANCE**|                           |                                      |           |                                                                    |
|20                      |Readiness suksesi          |Tingkat kesiapan talenta              |[STAT][ML] |MCDM + scoring potensi                                              |
|21                      |Kolam talenta              |Klaster talenta                       |[ML]       |Unsupervised clustering                                             |
|22                      |Uji ekuitas/bias           |Plafon karier struktural              |[STAT]     |Disparate impact ratio, equal opportunity                           |
|23                      |Portal keadilan prosedural |Personel lihat data/skor sendiri      |[R]        |**Tanpa AI**                                                        |
|24                      |Antarmuka percakapan       |Tanya korpus utk Wanjak/SDM           |[LLM][EMB] |**RAG**, model **35B-A3B**, eskalasi **~120B**                      |

**Ringkasan tegas:** dari 24 fungsi, hanya 8 menyentuh LLM, dan **tidak satu pun** LLM berada di jalur menggugurkan/memeringkat/memvonis. Inilah jawaban ke pimpinan: ini sistem *data-driven* yang disiplin, bukan “semua diserahkan ke AI”.

-----

## 3. Arsitektur Sistem

```
┌─ SUMBER (eksternal) ──────────────────────────────────────────────┐
│ SIPK · SIPP · Pusdokkes · Samjas · e-Psi · Binroh · e-Dikbang ·    │
│ Catpers · App-KIPP(mobile) · Assessment Center                    │
└───────────────┬───────────────────────────────────────────────────┘
                │ API/connector (read-only, terjadwal)
┌─ INTEGRASI ───▼───────────────────────────────────────────────────┐
│ ETL/CDC · message queue · staging · validasi integritas data      │
└───────────────┬───────────────────────────────────────────────────┘
┌─ PLATFORM DATA ▼──────────────────────────────────────────────────┐
│ Data warehouse · Feature store · Vector DB · Object store         │
└───────┬─────────────────┬──────────────────┬─────────────────────-┘
        │                 │                  │
┌─ LAYANAN AI/ML ─────────────────────────────────────────────────-─┐
│ Rules Engine(DMN) · MCDM Engine · ML Service(EWS/match/anomali)    │
│ Inference LLM (DGX Spark) · Embedding Service · Model Registry     │
└───────────────┬───────────────────────────────────────────────────┘
┌─ ORKESTRASI & API ▼───────────────────────────────────────────────┐
│ Workflow orchestrator · API gateway · business logic              │
└───────────────┬───────────────────────────────────────────────────┘
┌─ PRESENTASI ──▼───────────────────────────────────────────────────┐
│ Dashboard Wanjak/SDM · Mobile app(360°,reminder,self-service)     │
└───────────────────────────────────────────────────────────────────┘
   ╞═ CROSS-CUTTING: IAM/RBAC · Audit log · Monitoring · Security ═╡
```

-----

## 4. Spesifikasi Komponen Inti

### 4.1 Eligibility Rules Engine `[R]`

- **Format:** decision table / DMN — aturan dapat dibaca non-programmer (pejabat SDM), versioned, *configurable tanpa ubah kode*.
- **Logika:** knockout boolean (pangkat, Dikbang, Dikjur, clearance, compliance berkala, ambang minimum).
- **Output:** status MS/TMS + **alasan eksplisit per aturan** (umpan balik pengembangan).
- **Tech:** Drools / Camunda DMN / OpenL Tablets, atau implementasi Python (mis. `business-rules`/`durable-rules`) bila ingin ringan & on-prem penuh.

### 4.2 MCDM Scoring Engine `[STAT]`

- **Bobot:** **AHP** (Analytic Hierarchy Process) — pairwise dari pakar/pemangku kepentingan, dengan uji konsistensi (CR < 0.1). Bobot disimpan per **profil jabatan**.
- **Peringkat:** **TOPSIS** (jarak ke solusi ideal) atau weighted-sum ternormalisasi. Transparan & reproducible.
- **Output:** skor komposit + kontribusi tiap kriteria (untuk penjelasan).
- **Tech:** Python (`numpy`/`scikit-criteria`).

### 4.3 EWS — Early Warning System `[ML]` *(komponen paling sensitif)*

- **Tipe:** klasifikasi/survival pada fitur tabular (bukan LLM).
- **Fitur:** agregasi rekam jejak (keluhan, hukuman), sinyal 360° (tren turun, flag integritas), beban tugas/lembur, riwayat mutasi, sinyal wellbeing — *multi-indikator* (lebih akurat dari ambang tunggal).
- **Label:** outcome historis (KKEP, keluhan tervalidasi). **⚠️ Risiko label-bias:** outcome masa lalu bisa mencerminkan bias penindakan, bukan perilaku murni → wajib dimitigasi (lihat §6 fairness).
- **Algoritma:** **XGBoost/LightGBM** (akurat + SHAP-friendly) atau survival (time-to-event).
- **Kalibrasi wajib:** Platt/isotonic → skor risiko = probabilitas bermakna, bukan angka mentah.
- **Validasi:** ROC-AUC, PR-AUC, kurva kalibrasi; backtesting temporal.
- **Explainability:** **SHAP** per individu → faktor pendorong → intervensi tertarget.
- **Output:** tier risiko (advisory) + faktor + saran intervensi non-punitif. **Tidak pernah otomatis menghukum.**

### 4.4 NLP Extraction & LLM `[LLM]`

- **Tugas:** narasi rekam jejak / teks 360° / dokumen → JSON terstruktur (skema ketat).
- **Pola:** *structured output* (JSON schema / function calling), suhu rendah, **grounding wajib** + validasi skema; sampling untuk human-review.
- **Tiering model:** lihat §5.

### 4.5 RAG `[LLM][EMB]`

- **Embedding:** model multilingual (mis. `bge-m3` / Qwen-embedding) untuk Bahasa Indonesia.
- **Vector DB:** **Qdrant** atau `pgvector` (on-prem).
- **Pola:** hybrid search (BM25 + vektor) + reranker → konteks → LLM dengan **sitasi sumber**. Anti-halusinasi: jawab hanya dari konteks; “tidak tahu” bila tak ada bukti.

### 4.6 Reminder & Compliance Engine `[R]`

- **Status per komponen berkala:** 🟢 valid / 🟡 jatuh tempo (≤30 hari) / 🔴 kedaluwarsa.
- **Scheduler:** cron/job-queue hitung selisih `tanggal_terakhir + masa_berlaku - now`.
- **Eskalasi:** H-30 personel → H-7 + atasan → lewat tenggat: Bag SDM + 🔴 (gugurkan eligibility).
- **Tech:** Temporal/Celery beat + push (FCM) + dashboard.

-----

## 5. Infrastruktur Model & Serving (DGX Spark)

**Realita hardware:** 128GB unified memory, GB10, bandwidth ~273 GB/s = pembatas. Sweet spot 8–20B dense; **MoE active-params kecil** menang.

|Tier                |Model                                                        |Peran                                                 |Footprint approx |
|--------------------|-------------------------------------------------------------|------------------------------------------------------|-----------------|
|**Kecil**           |Qwen3.6-4B / 8B                                              |Ekstraksi massal, klasifikasi (batchable)             |~3–9 GB          |
|**Workhorse**       |**Qwen3.6-35B-A3B**                                          |Default agent, RAG, draft penjelasan/IDP              |~17–35 GB        |
|**Berat (opsional)**|MoE ~120B-A~12B (Qwen 122B / GPT-OSS 120B / Nemotron-3-Super)|Reasoning sulit, sintesis EWS                         |~60–70 GB (NVFP4)|
|**Embedding**       |bge-m3 / Qwen-embedding                                      |RAG                                                   |kecil            |
|**(Uji)**           |Sahabat-AI / SEA-LION v3                                     |Benchmark Indonesia legal — *uji dulu, jangan default*|~6–9 GB          |

- **Serving:** Ollama (dev cepat) → **vLLM / TensorRT-LLM / NVIDIA NIM** (produksi: OpenAI-compatible, batching, KV-cache). Format native **NVFP4**.
- **Multi-model paralel:** kecil + workhorse jalan bareng dalam budget (<~60GB nyaman). Cocok pola multi-agent (IRIS).
- **Catatan kuantisasi:** untuk ekstraksi sensitif, **uji FP8 vs FP4** — pastikan kuantisasi agresif tak menurunkan kualitas ekstraksi Bahasa Indonesia.

-----

## 6. Keamanan & Tata Kelola Data

Data perilaku + wellbeing + EWS = klasifikasi sensitif tertinggi. Pendekatan *zero-trust, on-prem*.

**Keamanan infrastruktur:**

- **Segmentasi jaringan:** server inferensi & DB di subnet terisolasi; **tidak ada layanan terekspos ke publik** (pelajaran insiden: Redis tanpa auth & open-webui terbuka = vektor serangan). Default-deny firewall (ufw/nftables).
- **Tidak ada port manajemen terbuka;** akses via bastion/VPN + MFA.
- **Hardening container** (Docker compose ter-hardening, non-root, read-only FS, no privileged).
- **Secrets management:** Vault; tidak ada kredensial hardcoded.

**Tata kelola data:**

- **RBAC granular** (Keycloak) — siapa lihat data siapa; pejabat hanya ranah kewenangannya.
- **Enkripsi:** at-rest (LUKS/TDE) + in-transit (mTLS).
- **PII handling:** minimisasi, pseudonimisasi untuk training EWS bila memungkinkan.
- **Audit log append-only** (tamper-evident) untuk setiap akses & keputusan.
- **Retensi & hak personel:** kebijakan retensi jelas; portal self-service (keadilan prosedural).

**Fairness & anti-bias (wajib sebelum operasional EWS/matching):**

- Uji **disparate impact ratio** & **equal opportunity** lintas jalur masuk (Akpol/SIPSS/Bintara), gender, kewilayahan.
- Mitigasi label-bias: reweighting, audit threshold per kelompok, *human-in-the-loop* untuk semua flag tinggi.
- **Reject option** & jalur banding terdokumentasi.

-----

## 7. MLOps & Loop Validasi

- **Model registry & versioning:** MLflow — lacak data, fitur, metrik, versi.
- **Pipeline training:** terjadwal/triggered; data lineage tercatat.
- **Monitoring produksi:** drift fitur & performa (Evidently/Prometheus); alarm bila kalibrasi meleset.
- **Loop validasi outcome (Tahap 6):** outcome pasca-penempatan → evaluasi apakah rekomendasi/EWS akurat → **retraining & re-tuning bobot** terjadwal. Inilah yang membuat sistem makin pintar, bukan statis.
- **Human-in-the-loop labeling:** review berkala untuk koreksi & melawan feedback-loop bias.
- **Governance gate:** model baru tak naik produksi sebelum lolos uji performa + uji fairness.

-----

## 8. Tech Stack Ringkas (rekomendasi, on-prem)

|Lapis          |Pilihan                                              |
|---------------|-----------------------------------------------------|
|Bahasa & API   |Python, **FastAPI**                                  |
|Orkestrasi alur|**Temporal** / Prefect / Airflow                     |
|Rules engine   |DMN (Camunda/Drools) atau `durable-rules` (Python)   |
|MCDM           |`numpy` / `scikit-criteria`                          |
|ML (EWS/match) |**XGBoost/LightGBM**, scikit-learn; **SHAP**         |
|LLM serving    |**vLLM / TensorRT-LLM / NIM** + Ollama (dev)         |
|Embedding/RAG  |bge-m3 · **Qdrant**/pgvector · reranker              |
|Data warehouse |PostgreSQL / DuckDB / ClickHouse                     |
|Feature store  |Feast (opsional)                                     |
|Model registry |**MLflow**                                           |
|Monitoring     |Prometheus + Grafana + Evidently                     |
|IAM/RBAC       |**Keycloak**                                         |
|Secrets        |HashiCorp Vault                                      |
|Mobile/Web     |Flutter/React Native (app 360°) · React (dashboard)  |
|Compute        |**NVIDIA DGX Spark** (DGX OS / Ubuntu 24.04, CUDA 13)|

-----

## 9. Peta Jalan Teknis Berfase

|Fase                           |Bangun                                                                                |Dependensi                 |Risiko                 |
|-------------------------------|--------------------------------------------------------------------------------------|---------------------------|-----------------------|
|**0 — Fondasi**                |Integrasi data + pustaka profil jabatan + validasi integritas + RBAC/security baseline|akses API sistem eksisting |tinggi (data quality)  |
|**1 — Quick win**              |Rules engine eligibility + Reminder berkala                                           |Fase 0                     |rendah                 |
|**2 — Keputusan**              |MCDM scoring + dashboard Wanjak + deviation logging                                   |profil bobot (AHP)         |sedang                 |
|**3 — Bahasa**                 |LLM extraction + RAG + antarmuka percakapan                                           |inferensi DGX siap         |sedang                 |
|**4 — Pengembangan & keadilan**|IDP/learning matching + portal self-service                                           |Fase 2                     |rendah                 |
|**5 — Integritas**             |**EWS** + wellbeing; uji fairness ketat                                               |data outcome historis cukup|**tinggi (etika/bias)**|
|**6 — Pematangan**             |Loop validasi outcome + suksesi/pipeline + retraining otomatis                        |semua di atas              |sedang                 |

**Urutan sengaja:** nilai cepat & risiko rendah dulu (rules + reminder), bangun kepercayaan, baru komponen ML berisiko-tinggi (EWS) setelah fondasi data & fairness matang.

-----

## 10. Catatan Penutup untuk Pengajuan

- **Bukan “AI menggantikan Wanjak”.** Ini *decision-support* disiplin: rules + ML klasik di jalur keputusan, LLM di tugas bahasa, manusia tetap memutuskan.
- **Kedaulatan data terjaga:** seluruh inferensi on-prem (DGX Spark) — data personel tak keluar dari kendali Polri.
- **Bertahap & teruji:** tiap modul punya gerbang fairness/keamanan sebelum operasional.
- **Validasi regulasi:** seluruh ambang/syarat/bobot wajib dikalibrasi terhadap Perpol Binkar, SOTK Polres, Perkap 99/2020, dan Perpol 7/2022 yang berlaku.

-----

*Spesifikasi teknis untuk diajukan bersama Blueprint CAKRA, KIPP, dan SI-BINKAR. Pilihan teknologi bersifat rekomendasi dan dapat disesuaikan dengan standar TIK serta kebijakan keamanan Divtik/Pusinafis Polri.*