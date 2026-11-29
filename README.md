<div align="center">

# 🐱 Pixel Desktop — Interactive Wallpaper

**Wallpaper desktop hidup bergaya pixel-art — kamar kecilmu di layar, lengkap dengan kucing yang jalan-jalan.**

`index.html` saja. Tanpa framework. Tanpa build. Tanpa install.

![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black)
![Vanilla](https://img.shields.io/badge/100%25-Vanilla-orange?style=for-the-badge)

</div>

---

![Preview Pixel Desktop](assets/Preview.png)

✨ **Fitur**

| | |
|---|---|
| 🏠 | **Kamar pixel-art** — digambar manual per piksel di `<canvas>`, berubah mengikuti fase hari: pagi, siang, sore, malam |
| 🌦️ | **Cuaca live** — cerah, berawan, kabut, hujan sampai badai dengan kilat. Data real-time dari [Open-Meteo](https://open-meteo.com) |
| 🕐 | **Jam & kalender** — hari libur nasional, cuti bersama, dan hari penting (klik tanggalnya!) |
| ✅ | **To-do list** — alur *belum → sedang → selesai* |
| 🐈 | **Moka si kucing** — jalan-jalan, tidur, meong, dan menyapa |

---

🚀 **Cara Memasang di Windows**

**Cara termudah — [Lively Wallpaper](https://www.rocksdanister.com/lively/) (gratis)**

1. Install dari [Microsoft Store](https://apps.microsoft.com/detail/9ntm2nv7ncsm)
2. Buka Lively → **+ Add Wallpaper**
3. Pilih `index.html` — selesai 🎉

**Alternatif lain**

- 🌐 **Browser langsung** — klik dua kali `index.html`
- 🎨 **Wallpaper Engine (Steam)** — *Create Wallpaper* → pilih `index.html`

---

⚙️ **Konfigurasi**

Ubah di dalam `index.html` (bagian atas script):

```js
const PD_CONFIG = {
  name: 'Yudhistira',    // 👈 nama pengguna (tampil di jam & salam)
  location: 'Jakarta',   // 👈 lokasi cuaca
  countryCode: 'ID',
  ...
};
```

🐱 **Ganti nama kucing** — cari (Ctrl+F) string `Moka` di `index.html` dan ganti dengan nama favoritmu, misalnya di:

```js
setTimeout(()=>say('Halo! Aku Moka.',3000),1200);
say([... 'Moka sayang kamu'] ...);
```

💾 Semua data (tugas, pengaturan) tersimpan lokal di `localStorage` + cadangan otomatis di `IndexedDB`. Tidak ada data yang dikirim ke mana pun — selain membaca cuaca.

---

<div align="center">

Dibuat dengan ❤️ dan terlalu banyak piksel.

</div>

