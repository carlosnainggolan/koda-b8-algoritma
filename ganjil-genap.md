# Algortima

## Ganjil Genap

Algortima yang ditulis merupakan algortima untuk menentukan bilangan ganjil dan genap

## Deskriptif

1. Mulai
2. Masukan angka bilangan
3. Jika bilangan di modulus dengan 2 dan hasilnya adalah 0 maka angka tersebut adalah genap
4. Dan jika tidak maka angka tersebut adalah ganjil
5. Selesai

## FlowChart

```mermaid
flowchart TD
  a@{shape: circle, label: "start"}
  b@{shape: lean-r, label: bilangan}
  c@{shape: diamond, label: bilangan % 2 == 0}
  d@{shape: lean-r, label:  '"genap"'}
  f@{shape: lean-r, label:  '"ganjil"'}
  e@{shape: dbl-circ, label: "end"}

  a-->b-->c--true-->d-->e
  c--false-->f-->e

```

## Pseudocode

```pseudo
DECLARE bilangan: INTEGER
INPUT bilangan

IF bilangan % 2 == 0 THEN
  OUTPUT "genap"
ELSE
  OUTPUT "ganjil"
ENDIF
```