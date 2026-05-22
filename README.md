# Algortima

## Konversi Suhu Celsius

# Deskriptif

1. Mulai
2. Masukan Suhu Sebagai celsius
3. Masukan Type Sebagai tipe
4. Jika tipe sama dengan 'f' maka akan mengekonversi farenheit, celsius dikali 9 / 5 di tambah 32 dan akan di simpan di hasil
5. Jika tipe sama dengan 'k' maka suhu mengkonversi Kelvin,celsius ditambah 273,15 dan disimpan sebagai hasil
6. Outputkan hasil
7. Selesai

# FlowChart

```mermaid
flowchart TD
  a@{shape: circle, label: "start"}
  b@{shape: lean-r, label: "celsius"}
  c@{shape: lean-r, label: "tipe"}
  d@{shape: diamond, label: "tipe == 'f'"}
  e@{shape: rect, label: "hasil = celsius * 9 / 5 + 32"}
  f@{shape: diamond, label: "tipe == 'k'"}
  g@{shape: rect, label: "hasil = celsius + 273,15"}
  y@{shape: lean-r, label: "Hasil Konversi = {hasil}"}

  z@{shape: dbl-circ, label: "end"}

  a-->b-->c-->d--true-->e
  d--false-->f
  f--false-->z
  f--true-->g
  g-->y

  e-->y
  y-->z
```

# Pseudocode

```pseudo
DECLARE celsius: INTEGER
DECLARE hasil: DOUBLE
DECLARE tipe: CHAR
INPUT celsius
INPUT tipe

IF tipe == 'f' THEN
  hasil <- celsius * 9 / 5 + 32
ELSEIF tipe == 'k' THEN
  hasil <- celsius + 273,15
ENDIF

OUTPUT "Hasil Konversi = ", hasil
```