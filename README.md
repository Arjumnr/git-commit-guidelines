# Git Commit Guidelines

Repository ini berisi panduan penulisan pesan commit Git menggunakan standar **Conventional Commits**. Standar ini membantu tim pengembang membuat riwayat proyek yang jelas dan mudah dibaca.

---

## 🎯 Tujuan

- **Standardisasi:** Menyamakan format commit antar developer.
- **Traceability:** Memudahkan pelacakan perubahan fitur atau perbaikan bug.
- **Automasi:** Memungkinkan pembuatan *changelog* otomatis.

---

## 📝 Format Commit

```
<type>: <pesan singkat>
```

---

## 🗂️ Jenis Commit Utama

| Type       | Penjelasan                          | Contoh                           |
|------------|-------------------------------------|----------------------------------|
| `feat`     | Menambah fitur baru                 | `feat: tambah halaman profil`    |
| `fix`      | Memperbaiki bug                     | `fix: error session null`        |
| `docs`     | Perubahan dokumentasi               | `docs: update README`            |
| `style`    | Format kode tanpa mengubah logika   | `style: rapikan indentasi`       |
| `refactor` | Perapihan struktur kode             | `refactor: rapikan helper image` |
| `chore`    | Pekerjaan maintenance               | `chore: update dependency`       |

---

## 💡 Tips

- Gunakan **huruf kecil** untuk type dan pesan.
- Gunakan **kalimat perintah**: tulis `"tambah"` bukan `"menambahkan"`.
- Jangan akhiri pesan dengan tanda titik (`.`).
- Buat pesan yang **singkat, jelas, dan konsisten**.

---

## 📄 Kontribusi

Panduan lengkap mengenai kontribusi silakan lihat: [CONTRIBUTING.md](./CONTRIBUTING.md)
