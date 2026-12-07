# 2warm

## Category
General Skills
## Problem Statement
>Can you convert the number 42 (base 10) to binary (base 2)?
## Nerde takıldık?
>ilk olarak cyberchefte binaryi base (radix=2) ile eşdeğer görüp to binary operatörü ile sonuca ulaşmayı denedik ama ulaştığımız flag yanlıştı.
><img width="855" height="557" alt="image" src="https://github.com/user-attachments/assets/399bf3fb-2e2a-44d5-96c5-f16c1151dfdb" />
## Ne öğrendik?
CyberChef'teki To Base (Radix 2) işlemi girdiyi matematiksel bir sayı olarak ele alırken, To Binary işlemi girdiyi bir metin (ASCII karakter dizisi) olarak yorumlar.

To Base (Radix 2): Girdideki 42 değerini onluk (decimal) tabanda tek bir sayı kabul eder ve doğrudan ikilik (binary) tabandaki matematiksel karşılığına (32 + 8 + 2 = 101010_base2) çevirir.   

To Binary: Girdiyi sayı olarak değil, yan yana yazılmış '4' ve '2' adlı iki ayrı metin karakteri olarak okur ve her bir karakterin 8 bitlik ASCII tablosundaki karşılığını ('4' için 00110100, '2' için 00110010) üretir.   
## Flag
`academy{101010}`

