# SI-BINKAR — Sistem Rekomendasi Pembinaan Karier Polri Berbasis AI

### Skema Desain & Usulan Mekanisme Baru | Studi Kasus: Seleksi Kasat & Kanit Polres

> **Posisi dokumen.** Ini adalah *decision-support system* — AI **merekomendasikan**, Dewan Pertimbangan Karier (Wanjak/DPKP) **memutuskan**. Sistem mengintegrasikan tiga lapis sinyal: (1) **13 Komponen** Perkap 99/2020 (objektif/administratif), (2) **hasil Assessment Center** (kompetensi), dan (3) **KIPP** — Kerangka Indikator Perilaku Polri (perilaku-integritas), yang diajukan sebagai mekanisme baru pelengkap. Nama “SI-BINKAR” bersifat placeholder.

-----

## 1. Prinsip Desain (dibaca dulu sebelum arsitektur)

Empat prinsip non-negosiasi, karena ini menyangkut karier dan keadilan:

1. **AI advisory, manusia memutuskan.** Output sistem adalah *shortlist berperingkat + alasan*, bukan keputusan otomatis. Keputusan final tetap di Wanjak.
1. **Eligibility itu deterministik, bukan ML.** Syarat jabatan (pangkat, Dikbang, Dikjur, clearance) diproses sebagai *rules engine* yang transparan dan dapat diaudit — bukan model statistik. Tidak boleh ada “kotak hitam” yang menggugurkan orang.
1. **Setiap rekomendasi wajib bisa dijelaskan.** Tiap peringkat disertai rincian faktor pendorong. Tanpa *explainability*, sistem tak akan tahan uji hukum maupun keberatan.
1. **Garbage in, garbage out — integritas data adalah syarat hidup.** Karena SMK eksisting diketahui rawan manipulasi & subjektivitas, sistem **wajib** punya lapis deteksi anomali data. Recommender yang akurat di atas data yang digame hanya melegitimasi bias.

-----

## 2. Arsitektur Berlapis

```
┌─────────────────────────────────────────────────────────────────┐
│  LAYER 0 — SUMBER DATA (aplikasi eksisting + baru)              │
│  SIPK/SMK · SIPP · Catpers/Litpers(SKHP) · Pusdokkes(kesehatan) │
│  Samjas(jasmani) · e-Psikologi · Binroh · e-Dikbang · Bahasa    │
│  Tanda jasa · [BARU] Assessment Center · [BARU] KIPP/360°       │
└───────────────────────────────┬─────────────────────────────────┘
                                 │  ETL + validasi integritas
┌───────────────────────────────▼─────────────────────────────────┐
│  LAYER 1 — ELIGIBILITY FILTER (rules engine, deterministik)     │
│  Knockout berbasis syarat jabatan + compliance 13 Komponen      │
│  → menghasilkan: DAFTAR MEMENUHI SYARAT (MS) / TMS + alasan      │
└───────────────────────────────┬─────────────────────────────────┘
                                 │  hanya kandidat MS lanjut
┌───────────────────────────────▼─────────────────────────────────┐
│  LAYER 2 — SCORING & RANKING (MCDM berbobot per profil jabatan) │
│  Kinerja · Kompetensi(AC) · KIPP(perilaku) · Komponen kuantitatif│
│  · Rekam jejak  → skor komposit + peringkat                     │
└───────────────────────────────┬─────────────────────────────────┘
                                 │
┌───────────────────────────────▼─────────────────────────────────┐
│  LAYER 3 — EXPLAINABILITY & HUMAN-IN-THE-LOOP                   │
│  Shortlist + "mengapa" + red flags → Wanjak/DPKP memutuskan     │
│  Audit Itwasum · uji bias · jejak keputusan                     │
└─────────────────────────────────────────────────────────────────┘

   MODUL PARALEL — COMPLIANCE & REMINDER BERKALA
   (memantau komponen periodik, menjaga data Layer 0 tetap valid)
```

-----

## 3. Layer 1 — Eligibility Filter: Syarat Jabatan

Mesin aturan menyaring kandidat per **lowongan spesifik**. Untuk tiap jabatan, sistem mencocokkan profil personel terhadap *hard requirements*. Contoh untuk jabatan di Polres:

|Jabatan                                                 |Pangkat indikatif              |Dikbang                               |Dikjur/Fungsi           |Pengalaman                                                  |Catatan                                         |
|--------------------------------------------------------|-------------------------------|--------------------------------------|------------------------|------------------------------------------------------------|------------------------------------------------|
|**Kasat Reskrim**                                       |AKP–Kompol (sesuai tipe Polres)|min. PTIK/PAG; PKA/Sespimma utk Kompol|Dik Reserse (PA Reskrim)|jam terbang fungsi reserse                                  |jabatan sorotan publik → bobot integritas tinggi|
|**Kasat Lantas / Intelkam / Binmas / Samapta / Narkoba**|AKP–Kompol                     |min. PTIK/PAG                         |Dikjur fungsi terkait   |pengalaman fungsi                                           |—                                               |
|**Kabag (Ops/Ren/SDM/Log)**                             |Kompol                         |PKA/Sespimma                          |—                       |pengalaman manajerial                                       |jabatan staf manajerial                         |
|**Kanit (di Polres)**                                   |Iptu–AKP                       |min. PAG/PTIK                         |Dikjur sesuai unit      |pengalaman lapangan (umumnya ≥5 th) + lulus seleksi internal|ujung tombak operasional                        |

**Filter knockout (semua wajib lulus agar berstatus *Memenuhi Syarat*):**

1. **Pangkat** sesuai jabatan & sisa masa dinas memadai.
1. **Dikbang** terpenuhi (lulus pendidikan pengembangan yang disyaratkan).
1. **Dikjur fungsi** sesuai (mis. reserse untuk Kasat/Kanit Reskrim).
1. **Compliance 13 Komponen** — seluruh komponen berkala **valid/tidak kedaluwarsa** (lihat Modul Reminder). Ini meniru fungsi 13 Komponen sebagai *gate verifikasi* sebelum seleksi.
1. **Clearance Litpers/SKHP bersih** — tidak ada catatan pelanggaran berat/KKEP aktif yang belum tuntas.
1. **Ambang minimum** jasmani, kesehatan, psikologi sesuai tuntutan jabatan.

> ⚠️ **Validasi:** ambang & syarat persis harus ditarik dari Perpol tentang Pembinaan Karier dan Perpol SOTK Polres yang berlaku. Tabel di atas indikatif berdasar praktik umum — bukan kutipan regulasi. Mesin aturan harus *configurable* agar mengikuti perubahan regulasi tanpa ubah kode.

Output Layer 1: dua daftar (MS / TMS), masing-masing dengan **alasan eksplisit** (“TMS: Dikjur reserse belum dimiliki” / “TMS: tes jasmani kedaluwarsa 3 bulan”). Transparansi ini sekaligus menjadi umpan balik pengembangan bagi yang belum lolos.

-----

## 4. Layer 2 — Scoring & Ranking

Hanya kandidat MS yang dinilai. Skor komposit dihitung dengan **Multi-Criteria Decision Making** berbobot (mis. weighted scoring / AHP untuk bobot + TOPSIS untuk peringkat) — transparan dan dapat dipertanggungjawabkan, bukan model buram.

**Kriteria & sumber:**

|Kriteria                        |Sumber data                                                |Sifat           |
|--------------------------------|-----------------------------------------------------------|----------------|
|Kinerja                         |SIPK/SMK (capaian “APA”)                                   |kuantitatif     |
|Kompetensi manajerial/teknis    |Assessment Center                                          |hasil asesmen   |
|**Perilaku & integritas (KIPP)**|Penilaian KIPP + 360° (Nilai + Kompetensi per level)       |**lapis baru**  |
|Komponen kuantitatif            |Jasmani, kesehatan, psikologi, akademik, bahasa, tanda jasa|dari 13 Komponen|
|Rekam jejak                     |Penghargaan vs hukuman (Catpers)                           |historis        |

**Bobot per profil jabatan (configurable).** Tiap jabatan punya “profil bobot” berbeda — meniru prinsip CVF bahwa bobot kompetensi menyesuaikan profil peran. Ilustrasi:

|Kriteria                            |Kasat Reskrim    |Kabag SDM|Kanit Lantas|
|------------------------------------|-----------------|---------|------------|
|Kinerja                             |sedang           |sedang   |tinggi      |
|Kompetensi teknis fungsi            |tinggi           |sedang   |tinggi      |
|**KIPP — integritas (Nilai 2)**     |**sangat tinggi**|tinggi   |tinggi      |
|KIPP — kepemimpinan/Waskat (Komp. E)|tinggi           |tinggi   |sedang      |
|Rekam jejak                         |tinggi           |sedang   |sedang      |

(Angka bobot final ditetapkan lewat konsultasi pemangku kepentingan & kalibrasi, bukan ditetapkan sepihak.)

-----

## 5. Di Mana AI Benar-Benar Menambah Nilai

Penting memisahkan “berbasis AI” yang substantif dari yang sekadar label. Eligibility & scoring inti sebaiknya **deterministik/transparan**. AI dipakai pada lapis yang memang membutuhkannya:

|Fungsi AI                                                                                                              |Manfaat                                            |Catatan risiko                                                                                  |
|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|------------------------------------------------------------------------------------------------|
|**NLP ekstraksi** atas data tak terstruktur (narasi rekam jejak, laporan asesmen, teks bebas 360°) → sinyal terstruktur|mengubah dokumen jadi fitur yang dapat dinilai     |jaga akurasi ekstraksi; *human review*                                                          |
|**Deteksi anomali** pola penilaian (mis. semua sempurna, lonjakan tak wajar)                                           |menjaga integritas data, dukung audit anti-*gaming*|hanya flag untuk diperiksa manusia                                                              |
|**Job-fit matching** (embedding profil kandidat ↔ profil jabatan, belajar dari pejabat sukses terdahulu)               |menyarankan kandidat non-obvious                   |**risiko bias**: jangan melanggengkan pola masa lalu; uji *fairness*                            |
|**Prediksi risiko** (potensi penyimpangan dari pola)                                                                   |peringatan dini                                    |**paling sensitif** — advisory only, jangan jadi vonis; hindari logika *pre-crime* yang tak adil|
|**Reminder cerdas** (penjadwalan & prioritas)                                                                          |efisiensi modul berkala                            |aman                                                                                            |
|**Antarmuka percakapan (RAG)** atas korpus personel                                                                    |tanya-jawab natural utk Wanjak                     |kontrol akses ketat                                                                             |

**Catatan deployment (relevan dgn stack lokal):** komponen NLP, RAG, dan deteksi anomali dapat dijalankan **on-premise** (mis. Qwen via Ollama) tanpa mengirim data personel sensitif ke cloud — selaras kebutuhan privasi & keamanan data HR.

-----

## 6. Modul Compliance & Reminder Berkala

Menjawab kebutuhan: mengingatkan personel yang belum melakukan pemeriksaan berkala. Modul ini juga **menjaga validitas data Layer 0**, sehingga eligibility selalu akurat.

**Komponen yang dipantau (berbasis siklus):**

|Komponen         |Kadens                    |Sumber/aplikasi   |
|-----------------|--------------------------|------------------|
|Jasmani (Samjas) |tiap **6 bulan**          |aplikasi Samjas   |
|Kesehatan berkala|per periode (mis. tahunan)|aplikasi Pusdokkes|
|Psikologi        |berkala/periodik          |e-Psikologi       |
|Rohani           |berkala/periodik          |Binroh            |
|Kinerja (SMK)    |tiap **semester**         |SIPK              |

*(Komponen lain — akademik, pendidikan, kepangkatan, jabatan, tanda jasa, data pribadi, bahasa, Litpers — bersifat event-driven/statis: diperbarui saat ada perubahan, tidak butuh reminder siklus.)*

**Logika status (per personel, per komponen):**

- 🟢 **Valid** — dalam masa berlaku.
- 🟡 **Jatuh tempo** — mendekati kedaluwarsa (mis. ≤30 hari).
- 🔴 **Kedaluwarsa** — lewat tenggat → **otomatis menggugurkan eligibility** sampai diperbarui.

**Eskalasi pengingat berjenjang:**

1. **H-30** → notifikasi ke personel (aplikasi/SMS/email).
1. **H-7** → pengingat kedua + tembusan atasan langsung.
1. **Lewat tenggat** → eskalasi ke **Bag SDM** + status 🔴; muncul di dashboard kepatuhan satuan.

**Dashboard Bag SDM:** rasio kepatuhan per satuan/unit, daftar personel jatuh tempo & kedaluwarsa, tren kepatuhan. Mengubah pengisian berkala dari “ritual saat dibutuhkan” menjadi pemantauan kontinu.

**Insentif terintegrasi:** karena 🔴 menggugurkan eligibility jabatan/Dikbang, ada dorongan struktural untuk patuh — bukan sekadar himbauan.

-----

## 7. Tata Kelola & Anti-Capture

Mengingat masalah klasik (penilaian subjektif/dimanipulasi), sistem dilindungi berlapis:

- **Multi-sumber, bukan penilai tunggal** — KIPP memakai atasan + rekan + bawahan (360°), bukan hanya atasan langsung.
- **Kalibrasi/moderasi** oleh Atasan Pejabat Penilai (APP) untuk menekan efek halo & solidaritas korps.
- **Audit Itwasum/Itwasda** atas *proses* dan *pola* skor (memanfaatkan deteksi anomali AI).
- **Pemisahan dari jalur disipliner** — KIPP/SI-BINKAR (pembinaan) terpisah dari KEPP/KKEP (penghukuman).
- **Jejak keputusan (audit trail)** — setiap rekomendasi & keputusan Wanjak terekam: siapa, kapan, atas dasar apa, termasuk bila Wanjak menyimpang dari rekomendasi (beserta alasannya).
- **Hak keberatan** personel atas penilaian (lewat APP).
- **Uji bias berkala** atas model matching/prediksi (lintas gender, asal pendidikan, kewilayahan).

**Batas yang diakui jujur:** tidak ada desain teknis yang kebal *quis custodiet ipsos custodes*. Bila kulturnya bermasalah, data & penilai pun produk kultur yang sama. Sistem ini mengurangi ruang manipulasi dan menambah transparansi — bukan menjaminnya tuntas.

-----

## 8. Peran KIPP dalam Sistem Ini (mekanisme baru yang diajukan)

KIPP (dokumen terpisah) adalah **lapis perilaku-integritas** dalam Layer 2 — mengisi celah yang tidak ditangkap 13 Komponen maupun Assessment Center teknis:

- **13 Komponen** menjawab: *apakah personel ini lengkap & mampu?* (kapasitas/administratif)
- **Assessment Center** menjawab: *apakah kompeten secara teknis/manajerial?*
- **KIPP** menjawab: *apakah berperilaku etis & berintegritas, dan layak memimpin?* (yang paling menentukan kepercayaan publik, dan paling sering jadi sumber masalah viral)

Tanpa KIPP, recommender berisiko mengunggulkan kandidat yang “bagus di atas kertas” tapi lemah integritas. Dengan KIPP, dimensi “BAGAIMANA” masuk ke keputusan karier secara terstruktur.

-----

## 9. Peta Jalan Implementasi (ringkas)

1. **Fase 0 — Fondasi data:** integrasi API ke SIPK/SIPP/Pusdokkes dll; bangun lapis validasi integritas.
1. **Fase 1 — Rules engine eligibility + Modul Reminder berkala:** quick win, manfaat langsung, risiko rendah.
1. **Fase 2 — Scoring MCDM** dengan profil bobot per jabatan; pilot di 1 Polres/Polda.
1. **Fase 3 — KIPP** sebagai lapis perilaku (paralel dengan uji coba KIPP).
1. **Fase 4 — Lapis AI** (NLP, anomali, matching) di atas fondasi yang sudah stabil & teraudit.
1. **Fase 5 — Evaluasi dampak:** kualitas penempatan, tren pelanggaran, persepsi keadilan personel.

-----

## 10. Sumber & Dasar

- **Perkap No. 99 Tahun 2020** — Sistem, Manajemen, dan Standar Keberhasilan Pembinaan SDM Polri (13 Komponen Penilaian; basis “Budaya Unggul/Indeks Profesionalitas”).
- **Mekanisme aplikatif 13 Komponen** — SIPK (generasi kedua SMK-Online) terintegrasi SIPP; aplikasi Pusdokkes untuk kesehatan berkala; tes Kesamaptaan Jasmani (Samjas) periode 6 bulan; verifikasi 13 Komponen sebagai gate sebelum seleksi (mis. PAG).
- **Struktur pangkat–jabatan Polres** — Kompol mengisi Kabag & Kasat; AKP mengisi Wakasat/Kasi/Kasubbag; Kanit dari golongan Pama; Kasat di Polres dapat AKP/Kompol sesuai tipe.
- **Perpol Pembinaan Karier & Perpol SOTK Polres** *(perlu ditarik versi berlaku untuk ambang & syarat persis)*.
- **KIPP** — Kerangka Indikator Perilaku Polri (dokumen pendamping), mengadaptasi metodologi CVF College of Policing (2024).
- **CVF College of Policing (2024)** — basis prinsip *job-fit profile* berbobot & penilaian multi-sumber.

-----

*Dokumen skema untuk diajukan sebagai usulan mekanisme baru pembinaan karier. Angka bobot, ambang, dan syarat bersifat indikatif dan wajib divalidasi terhadap regulasi Polri yang berlaku serta dikalibrasi melalui konsultasi pemangku kepentingan.*