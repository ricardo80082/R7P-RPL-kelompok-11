---
trigger: always_on
---

# Aturan Git Otomatis

Setiap kali selesai membuat atau mengubah kode pada proyek ini, agent wajib otomatis menjalankan langkah berikut secara berurutan:

1. `git add .` — Menambahkan seluruh perubahan ke staging area.
2. `git commit -m "<pesan commit yang jelas>"` — Melakukan commit dengan pesan yang ringkas, jelas, dan deskriptif sesuai perubahan yang dibuat.
3. `git push origin main` — Mengirimkan hasil commit ke branch `main` pada remote `origin`.
