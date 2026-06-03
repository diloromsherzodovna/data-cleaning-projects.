# Student Marks – Data Cleaning

Ushbu loyiha bir nechta qismlarga bo‘lingan CSV fayllarni birlashtirib, o‘quvchilarning ballarini tozalaydi.

## Dataset manbasi

- **Manba**: [Kaggle – Student Performance Data Set] (https://www.kaggle.com/datasets/...)
- Yoki: Sintetik ma’lumotlar (o‘zimiz yaratdik)
- Fayllar: `student_data_part1.csv` … `part4.csv` (4 qismga bo‘lingan)

## Tozalash bosqichlari

1. **Birlashtirish** – `student_data_part1.csv` dan ustun nomlari olinadi, qolgan qismlar `header=None` bilan yuklanadi.
2. **Ism** – qo‘shtirnoq va apostroflar olib tashlanadi, bosh harf katta qilinadi.
3. **Jins** – barcha variantlar (`M`, `Male`, `F`, `0`, `1` va hokazo) `Male` / `Female` ga keltiriladi.
4. **Sinf** – `Grade 10` → `10`, `03` → `3`, faqat raqam qoldiriladi.
5. **Ballar** – `marks` so‘zi, vergul va boshqa belgilar tozalanadi, `float` ga o‘giriladi.
6. **Chegaralar** – 0–100 oralig‘idan tashqaridagi ballar `NaN` qilinadi.
7. **Total** – `Math+Science+English` bilan solishtiriladi, farq >0.5 bo‘lsa qayta hisoblanadi.
8. **NaN to‘ldirish** – fan ballari o‘z o‘rtacha qiymati bilan to‘ldiriladi.
9. **Dublikatlar** – olib tashlanadi.

## Fayllar

- `data/student_data_part1.csv` … `part4.csv` – asl ma’lumotlar (4 qism)
- `student_marks_cleaning.ipynb` – tozalash notebooki
- `cleaned_student_data.csv` – tozalangan natija (kod ishlaganda hosil bo‘ladi)

## Ishlatish

```bash
jupyter notebook student_marks_cleaning.ipynb