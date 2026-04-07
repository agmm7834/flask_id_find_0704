# Flask — O'rta Darajadagi 25 Ta Masala

> Har bir masalada URL, funksiya nomi, ro'yxat (kerak bo'lsa), HTML fayli va vazifa berilgan.
> Masalalar oddiy Flask bilimidan bir qadam yuqori — bir nechta route, mantiq va shartlar birgalikda ishlatiladi.

---

## Masala 1

| Maydon | Qiymat |
|---|---|
| **URL** | `/` |
| **Funksiya** | `home()` |
| **HTML** | `index.html` |

**Vazifa:** Bosh sahifada ro'yxatdagi barcha mahsulotlarni ko'rsating. Har bir mahsulot yonida uning tartib raqami va `/mahsulot/<indeks>` havolasi bo'lsin.

**Ro'yxat:**
```python
mahsulotlar = ["Noutbuk", "Telefon", "Planshet", "Qulaqchin", "Kamera"]
```

---

## Masala 2

| Maydon | Qiymat |
|---|---|
| **URL** | `/mahsulot/<int:indeks>` |
| **Funksiya** | `mahsulot_detail(indeks)` |
| **HTML** | `detail.html` |

**Vazifa:** Indeks bo'yicha mahsulot nomini ko'rsating. Agar indeks `0` dan kichik yoki ro'yxat uzunligidan katta yoki teng bo'lsa, foydalanuvchiga `"Bunday mahsulot mavjud emas"` xabarini ko'rsating.

**Ro'yxat:**
```python
mahsulotlar = ["Noutbuk", "Telefon", "Planshet", "Qulaqchin", "Kamera"]
```

---

## Masala 3

| Maydon | Qiymat |
|---|---|
| **URL** | `/mahsulot/qidir/<nom>` |
| **Funksiya** | `mahsulot_qidir(nom)` |
| **HTML** | `qidiruv.html` |

**Vazifa:** Foydalanuvchi kiritgan nomni ro'yxatdan katta-kichik harfga qaramasdan qidiring. Topilsa — nomni va uning indeksini ko'rsating. Topilmasa — `"Mahsulot topilmadi"` xabarini chiqaring.

**Ro'yxat:**
```python
mahsulotlar = ["Noutbuk", "Telefon", "Planshet", "Qulaqchin", "Kamera"]
```

---

## Masala 4

| Maydon | Qiymat |
|---|---|
| **URL** | `/talabalar` |
| **Funksiya** | `talabalar_royxati()` |
| **HTML** | `talabalar.html` |

**Vazifa:** Talabalar ro'yxatini alfavit tartibida saralab ko'rsating. Sahifada talabalarning umumiy soni ham ko'rinsin.

**Ro'yxat:**
```python
talabalar = ["Zafar", "Malika", "Ali", "Gulnora", "Bekzod"]
```

---

## Masala 5

| Maydon | Qiymat |
|---|---|
| **URL** | `/talabalar/<ism>/uzunlik` |
| **Funksiya** | `ism_uzunlik(ism)` |
| **HTML** | `uzunlik.html` |

**Vazifa:** URL dan olingan ismni ro'yxatda qidiring. Topilsa — ismning harflar sonini va `"Uzun ism"` (6+ harf) yoki `"Qisqa ism"` (<6 harf) kategoriyasini ko'rsating. Topilmasa xabar bering.

**Ro'yxat:**
```python
talabalar = ["Zafar", "Malika", "Ali", "Gulnora", "Bekzod"]
```

---

## Masala 6

| Maydon | Qiymat |
|---|---|
| **URL** | `/sonlar` |
| **Funksiya** | `sonlar_statistika()` |
| **HTML** | `statistika.html` |

**Vazifa:** Sonlar ro'yxatining eng katta, eng kichik, yig'indi va o'rtacha qiymatlarini hisoblab, barchasini bitta sahifada ko'rsating.

**Ro'yxat:**
```python
sonlar = [14, 8, 33, 5, 71, 22, 9, 46]
```

---

## Masala 7

| Maydon | Qiymat |
|---|---|
| **URL** | `/sonlar/toq` |
| **Funksiya** | `toq_sonlar()` |
| **HTML** | `toq.html` |

**Vazifa:** Ro'yxatdan faqat toq sonlarni ajratib, ularni va ularning yig'indisini ko'rsating.

**Ro'yxat:**
```python
sonlar = [14, 8, 33, 5, 71, 22, 9, 46]
```

---

## Masala 8

| Maydon | Qiymat |
|---|---|
| **URL** | `/sonlar/juft` |
| **Funksiya** | `juft_sonlar()` |
| **HTML** | `juft.html` |

**Vazifa:** Ro'yxatdan faqat juft sonlarni ajratib ko'rsating. Agar juft son bo'lmasa `"Juft sonlar yo'q"` deb yozing.

**Ro'yxat:**
```python
sonlar = [14, 8, 33, 5, 71, 22, 9, 46]
```

---

## Masala 9

| Maydon | Qiymat |
|---|---|
| **URL** | `/shaharlar` |
| **Funksiya** | `shaharlar_royxati()` |
| **HTML** | `shaharlar.html` |

**Vazifa:** Shaharlar ro'yxatini ko'rsating. Har bir shahar yonida `/shaharlar/<int:i>/info` havolasi bo'lsin.

**Ro'yxat:**
```python
shaharlar = ["Toshkent", "Samarqand", "Buxoro", "Namangan", "Andijon"]
```

---

## Masala 10

| Maydon | Qiymat |
|---|---|
| **URL** | `/shaharlar/<int:i>/info` |
| **Funksiya** | `shahar_info(i)` |
| **HTML** | `shahar_info.html` |

**Vazifa:** Indeks bo'yicha shahar nomini ko'rsating. Qo'shimcha: shahar nomidagi harflar sonini va nom bosh harf bilan boshlanishini ham ko'rsating. Noto'g'ri indeksda xabar bering.

**Ro'yxat:**
```python
shaharlar = ["Toshkent", "Samarqand", "Buxoro", "Namangan", "Andijon"]
```

---

## Masala 11

| Maydon | Qiymat |
|---|---|
| **URL** | `/hisob/<int:a>/<int:b>/<amal>` |
| **Funksiya** | `hisoblash(a, b, amal)` |
| **HTML** | `hisob.html` |

**Vazifa:** URL dan ikkita son va amal (`qosh`, `ayir`, `kop`, `bол`) qabul qiling. Amalni bajarib natijani ko'rsating. Bo'lishda `b=0` bo'lsa, `"Nolga bo'lib bo'lmaydi"` deb chiqaring. Noto'g'ri amal uchun xabar bering.

---

## Masala 12

| Maydon | Qiymat |
|---|---|
| **URL** | `/so'z/<matn>/tahlil` |
| **Funksiya** | `soz_tahlil(matn)` |
| **HTML** | `tahlil.html` |

**Vazifa:** URL dan so'z olib quyidagilarni ko'rsating: harflar soni, so'z teskari (reverse), bosh harflar bilan (`upper()`), va palindrommi yoki yo'qmi.

---

## Masala 13

| Maydon | Qiymat |
|---|---|
| **URL** | `/fanlar` |
| **Funksiya** | `fanlar_royxati()` |
| **HTML** | `fanlar.html` |

**Vazifa:** Fanlar ro'yxatini ko'rsating. Faqat harflari soni **7 dan ko'p** bo'lgan fanlarni alohida ajratib `"Uzun nomli fanlar"` sarlavhasi ostida ko'rsating.

**Ro'yxat:**
```python
fanlar = ["Matematika", "Fizika", "Kimyo", "Biologiya", "Tarix", "Informatika", "Geografiya"]
```

---

## Masala 14

| Maydon | Qiymat |
|---|---|
| **URL** | `/fanlar/<fan>/qidir` |
| **Funksiya** | `fan_qidir(fan)` |
| **HTML** | `fan_natija.html` |

**Vazifa:** Fan nomini katta-kichik harfga qaramasdan qidiring. Topilsa — indeksini va harflar sonini ko'rsating. Topilmasa — ro'yxatdagi barcha fanlarni ko'rsating.

**Ro'yxat:**
```python
fanlar = ["Matematika", "Fizika", "Kimyo", "Biologiya", "Tarix", "Informatika", "Geografiya"]
```

---

## Masala 15

| Maydon | Qiymat |
|---|---|
| **URL** | `/hayvonlar` |
| **Funksiya** | `hayvonlar_royxati()` |
| **HTML** | `hayvonlar.html` |

**Vazifa:** Hayvonlar ro'yxatini ikkita ustunda ko'rsating: chapda — alfavit bo'yicha tartiblangan, o'ngda — teskari tartibda. Ikkala ustun uchun ham sarlavha bo'lsin.

**Ro'yxat:**
```python
hayvonlar = ["Sher", "Fil", "Tulki", "Bo'ri", "Quyon", "Maymun"]
```

---

## Masala 16

| Maydon | Qiymat |
|---|---|
| **URL** | `/hayvonlar/<int:i>/taqqosla` |
| **Funksiya** | `hayvon_taqqosla(i)` |
| **HTML** | `taqqosla.html` |

**Vazifa:** Indeks bo'yicha hayvon nomini oling. Uning uzunligini ro'yxatdagi barcha boshqa hayvon nomlari uzunligi bilan taqqoslab — `"Eng uzun"`, `"Eng qisqa"` yoki `"O'rtacha"` ekanini aniqlang.

**Ro'yxat:**
```python
hayvonlar = ["Sher", "Fil", "Tulki", "Bo'ri", "Quyon", "Maymun"]
```

---

## Masala 17

| Maydon | Qiymat |
|---|---|
| **URL** | `/ranglar` |
| **Funksiya** | `ranglar_royxati()` |
| **HTML** | `ranglar.html` |

**Vazifa:** Ranglar ro'yxatini ko'rsating. Har bir rang yonida uning harflar soni va `/ranglar/<rang>/info` havolasi bo'lsin.

**Ro'yxat:**
```python
ranglar = ["Qizil", "Yashil", "Ko'k", "Sariq", "To'q sariq", "Binafsha"]
```

---

## Masala 18

| Maydon | Qiymat |
|---|---|
| **URL** | `/ranglar/<rang>/info` |
| **Funksiya** | `rang_info(rang)` |
| **HTML** | `rang_info.html` |

**Vazifa:** Rang nomini ro'yxatdan qidiring (katta-kichik harfdan qat'i nazar). Topilsa — nomini, harflar sonini va ro'yxatdagi o'rnini ko'rsating. Topilmasa — mavjud ranglar ro'yxatini ko'rsating.

**Ro'yxat:**
```python
ranglar = ["Qizil", "Yashil", "Ko'k", "Sariq", "To'q sariq", "Binafsha"]
```

---

## Masala 19

| Maydon | Qiymat |
|---|---|
| **URL** | `/mamlakatlar` |
| **Funksiya** | `mamlakatlar_royxati()` |
| **HTML** | `mamlakatlar.html` |

**Vazifa:** Mamlakatlar ro'yxatini ko'rsating. Ro'yxatni ikkiga ajrating: harflari soni **7 va undan ko'p** bo'lganlar va **7 dan kam** bo'lganlar — ikki alohida bo'limda ko'rsating.

**Ro'yxat:**
```python
mamlakatlar = ["Xitoy", "Rossiya", "Germaniya", "Fransiya", "Braziliya", "Hindiston", "Misr"]
```

---

## Masala 20

| Maydon | Qiymat |
|---|---|
| **URL** | `/mamlakatlar/<int:i>/qo'shni` |
| **Funksiya** | `qoshni_mamlakat(i)` |
| **HTML** | `qoshni.html` |

**Vazifa:** Indeks bo'yicha mamlakatni oling. Ro'yxatdagi oldingi (indeks-1) va keyingi (indeks+1) mamlakatlarni `"Oldingi"` va `"Keyingi"` deb ko'rsating. Chegara holatlarda (`i=0` yoki `i=oxiri`) mos xabar bering.

**Ro'yxat:**
```python
mamlakatlar = ["Xitoy", "Rossiya", "Germaniya", "Fransiya", "Braziliya", "Hindiston", "Misr"]
```

---

## Masala 21

| Maydon | Qiymat |
|---|---|
| **URL** | `/mevalar` |
| **Funksiya** | `mevalar_royxati()` |
| **HTML** | `mevalar.html` |

**Vazifa:** Mevalar ro'yxatini ko'rsating. Faqat harfi soni **5 va undan ko'p** bo'lgan mevalarni ajratib, ularning yig'indisi (umumiy harf soni) ostida ko'rsating.

**Ro'yxat:**
```python
mevalar = ["Olma", "Banan", "Shaftoli", "Uzum", "Qulupnay", "Nok", "Gilos"]
```

---

## Masala 22

| Maydon | Qiymat |
|---|---|
| **URL** | `/mevalar/<int:i>/va/<int:j>/taqqosla` |
| **Funksiya** | `meva_taqqosla(i, j)` |
| **HTML** | `meva_taq.html` |

**Vazifa:** Ikkita indeks bo'yicha ikkita meva nomini oling. Ularni uzunligi bo'yicha taqqoslab, qaysi biri uzunroq yoki teng ekanini ko'rsating. Noto'g'ri indeksda xabar bering.

**Ro'yxat:**
```python
mevalar = ["Olma", "Banan", "Shaftoli", "Uzum", "Qulupnay", "Nok", "Gilos"]
```

---

## Masala 23

| Maydon | Qiymat |
|---|---|
| **URL** | `/kitoblar` |
| **Funksiya** | `kitoblar_royxati()` |
| **HTML** | `kitoblar.html` |

**Vazifa:** Kitoblar ro'yxatini ko'rsating. Har bir kitob yonida `/kitoblar/<int:i>/bosh_harf` havolasi bo'lsin.

**Ro'yxat:**
```python
kitoblar = ["O'tkan kunlar", "Mehrobdan chayon", "Sarob", "Kecha va kunduz", "Ulug'bek xazinasi"]
```

---

## Masala 24

| Maydon | Qiymat |
|---|---|
| **URL** | `/kitoblar/<int:i>/bosh_harf` |
| **Funksiya** | `kitob_bosh_harf(i)` |
| **HTML** | `bosh_harf.html` |

**Vazifa:** Indeks bo'yicha kitob nomini oling. Nomidagi **har bir so'zning bosh harfini** ajratib, ularni birlashtirib `"Qisqartma"` hosil qiling (masalan: `"O'tkan kunlar"` → `"OK"`). Noto'g'ri indeksda xabar bering.

**Ro'yxat:**
```python
kitoblar = ["O'tkan kunlar", "Mehrobdan chayon", "Sarob", "Kecha va kunduz", "Ulug'bek xazinasi"]
```

---

## Masala 25

| Maydon | Qiymat |
|---|---|
| **URL** | `/umumiy/hisobot` |
| **Funksiya** | `umumiy_hisobot()` |
| **HTML** | `hisobot.html` |

**Vazifa:** Quyidagi uchta ro'yxat bilan ishlang. Bitta sahifada har bir ro'yxat uchun: elementlar soni, eng uzun element nomi va eng qisqa element nomini ko'rsating. Sarlavhalar alohida bo'lsin.

**Ro'yxatlar:**
```python
shaharlar  = ["Toshkent", "Samarqand", "Buxoro", "Namangan", "Andijon"]
fanlar     = ["Matematika", "Fizika", "Kimyo", "Biologiya", "Tarix"]
hayvonlar  = ["Sher", "Fil", "Tulki", "Bo'ri", "Quyon", "Maymun"]
```

---

*Har bir masalada `app.py` faylida kerakli route va funksiyalarni yozing, `templates/` papkasida mos HTML fayllarini yarating.*
