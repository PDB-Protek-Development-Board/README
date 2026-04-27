# 🌐 Web Organisasi Kampus

> Project kolaborasi tim untuk membangun website resmi organisasi kampus sebagai media informasi dan branding.

---

## 📌 Deskripsi Project

Website ini dibuat untuk:

* Landing page organisasi
* Media informasi (event, pengumuman, dll)
* Information board untuk anggota
* etc

---

## 👥 Tim Pengembang

### 🎨 Frontend

Tanggung jawab:

* Membangun tampilan (UI)
* Membuat website responsif
* Integrasi API dari backend

### ⚙️ Backend

Tanggung jawab:

* Membuat API / server
* Mengelola database 
* Mengatur logic aplikasi

---

## 🚀 Tech Stack

Teknologi yang digunakan menyesuaikan kebutuhan stakeholder.

Contoh:

* Frontend: Disesuaikan
* Backend: Disesuaikan
* Tools: Git & GitHub

---

## 🌿 Branching Strategy

### 🔹 Branch Utama

* `main` → Production (versi final)
* `develop` → Development (penggabungan fitur)

---

### 🔹 Branch Fitur

Setiap anggota wajib membuat branch sendiri:

```
feature/nama-fitur
```

Contoh:
```
feature/navbar
feature/homepage
feature/api-event
```

---

## 🔄 Workflow Kerja

1. Update dari branch `develop`
   ```bash
   git checkout develop
   git pull origin develop
   ```

2. Buat branch baru
   ```bash
   git checkout -b feature/nama-fitur
   ```

3. Kerjakan fitur masing-masing

4. Commit perubahan
   ```bash
   git add .
   git commit -m "feat: deskripsi perubahan"
   ```

5. Push ke GitHub
   ```bash
   git push origin feature/nama-fitur
   ```

6. Buat Pull Request ke `develop`

---

## ⚠️ Rules Tim

* ❌ Dilarang push langsung ke `main`
* ❌ Tidak mengerjakan branch orang lain tanpa izin
* ✅ Selalu pull sebelum mulai kerja
* ✅ Gunakan branch masing-masing
* ✅ Gunakan commit message yang jelas

---

## 📁 Struktur Folder (Rencana)

```
frontend/
backend/
docs/
```

---

## 📌 Pembagian Tugas (Contoh)

* Frontend 1 → Landing Page
* Frontend 2 → Halaman Event
* Backend 1 → API Event
* Backend 2 → Authentication / Data

---

## ✅ Progress Awal

* [ ] Setup repository
* [ ] Setup branching
* [ ] Landing page
* [ ] API dasar

---

## 🎯 Goal Project

Membangun website organisasi yang:

* Informatif
* Responsif
* User-friendly
* Fleksibel sesuai kebutuhan stakeholder

---
