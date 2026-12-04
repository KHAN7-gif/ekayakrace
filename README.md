# MDE eKAYAK RACE

Permainan kayak 3D di pesisir Tanjung Purun, Labuan. Menyokong tujuh pemain, lobi jemputan QR, mod kejohanan, Standings dan pautan multicam baca sahaja.

## Jalankan secara tempatan

Perlu Node.js 24. Tiada pemasangan pakej diperlukan untuk binaan.

```sh
npm run dev
```

Buka http://127.0.0.1:3000. Pratonton menggunakan pangkalan data dalam memori dan tidak menyambung ke beta rasmi.

## Ujian

```sh
node scripts/build.mjs
node scripts/test.mjs
```

## Hos

Ini aplikasi Worker, bukan laman statik GitHub Pages. Binaan pelayan ialah `dist/server/index.js`. Untuk penerbitan berasingan, konfigurasikan D1 sebagai `DB`, guna migrasi di `drizzle/` dan tetapkan `ADMIN_KEY` sebagai rahsia persekitaran hos. Jangan masukkan kunci sebenar ke dalam repo. Fail konfigurasi tidak dipautkan kepada pangkalan data atau projek beta rasmi.

Asal kod: snapshot beta v37. Atribusi aset kekal disertakan, termasuk Three.js, peta dan data OpenStreetMap, bendera serta penjana QR.
