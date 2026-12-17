# Analisis Kasus: Tim dengan 15 Developer

## 1. Identifikasi Masalah

Skenario:

- 15 developer melakukan commit langsung ke branch `main`
- Tidak ada pipeline CI/CD
- Test coverage baru 25%
- Bug production muncul setiap minggu

### Masalah Utama

| No  | Masalah                    | Dampak                                                     |
| --- | -------------------------- | ---------------------------------------------------------- |
| 1   | Tidak ada branch strategy  | Konflik merge sering terjadi dan branch `main` mudah rusak |
| 2   | Tidak ada code review      | Kode berkualitas rendah langsung masuk ke `main`           |
| 3   | Tidak ada CI/CD            | Bug dan error build tidak terdeteksi sebelum rilis         |
| 4   | Test coverage rendah (25%) | Regresi pada fitur lama tidak terdeteksi                   |
| 5   | Tidak ada quality gate     | Tidak ada standar minimum sebelum kode digabungkan         |

**Akar Masalah:** Kurangnya standarisasi proses integrasi kode — seluruh developer bekerja tanpa kontrak kerja dan otomasi validasi sebelum kode masuk ke `main`.

## 2. Prioritas Standar yang Diterapkan

1. **Prioritas 1 (Minggu 1–2): Branch Protection + Code Review** — Menghentikan kerusakan langsung di `main` dengan mewajibkan Pull Request dan minimal 1 reviewer.
2. **Prioritas 2 (Minggu 3–4): CI Sederhana** — Menjalankan linter dan unit test otomatis pada setiap PR lewat GitHub Actions.
3. **Prioritas 3 (Minggu 5–8): Naikkan Coverage Bertahap** — Menargetkan kenaikan +10% setiap 2 minggu dari 25% menuju 70–80%.
4. **Prioritas 4 (Minggu 9–12): Quality Gate + CD** — Mengaktifkan coverage threshold di CI dan auto-deploy ke staging.

## 3. Roadmap Perbaikan 3 Bulan

- **Bulan 1 (Fondasi):** Aktifkan branch protection, terapkan Conventional Commits, wajib PR + 1 reviewer, setup CI dasar (lint + test).
- **Bulan 2 (Peningkatan):** Naikkan coverage ke 50%, wajib unit test untuk fitur baru, terapkan code review checklist, refactor 5 modul kritis.
- **Bulan 3 (Otomasi Penuh):** Naikkan coverage ke ≥ 70%, aktifkan quality gate di CI, otomasi deploy ke staging, evaluasi tren bug production.

## 4. Metrik Keberhasilan

| Metrik                | Baseline      | Target 3 Bulan |
| --------------------- | ------------- | -------------- |
| Test coverage         | 25%           | ≥ 70%          |
| Bug production/minggu | ~5            | ≤ 1            |
| Broken `main`/bulan   | Sering        | 0              |
| Waktu review PR       | Tidak terukur | < 4 jam        |
