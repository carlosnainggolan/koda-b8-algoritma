#Algortima

## Luas dan keliling

Membuat algortima menghitung luas dan keliling lingkaran.

1. Mulai
2. Masukan Angka sebagai jari jari
3. Hitung luas phi dikalikan dengan jari jari kuadrat
4. Keliling 2 dikaliakan phi dikaliakan lagi dengan Jari Jari(r) itu merupakan hasil dari Keliling
5. Selesai

## FlowChart

```mermaid
flowchart TD
  a@{shape: circle, label: "start"}
  b@{shape: lean-r, label: r}
  c@{shape: diamond, label: "r % 7 == 0"}
  d@{shape: rect, label: "phi = 22/7"}
  e@{shape: rect, label: "phi = 3.14"}
  f@{shape: rect, label: luas = phi * r * r}
  g@{shape: rect, label: keliling = 2 * phi * r}
  h@{shape: lean-r, label: '"Luas Lingkaran = {luas}"'}
  i@{shape: lean-r, label: '"Keliling Lingkaran = {keliling}"'}
  z@{shape: dbl-circ, label: "end"}
  a-->b-->c
  c--Tidak-->e-->f
  c--Ya-->d-->f
  f-->g-->h-->i-->z

```