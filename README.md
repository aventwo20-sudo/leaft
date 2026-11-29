# Lintasan dan Sirkuit Hamilton: 20 Kota di Jawa

Jalankan: `python -m http.server 8000`, lalu buka http://localhost:8000

- Simpul: 20 kota. Sisi: 35 jalur dari `data/data_jarak_20_kota.csv`.
- Bobot: kolom "jarak dipakai (km)".
- Algoritma: backtracking (DFS) di `js/hamilton.js`.
- Garis jalan: OSRM (hanya tampilan, tidak mengubah bobot).
