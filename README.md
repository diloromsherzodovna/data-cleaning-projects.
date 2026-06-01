# Data Cleaning Projects

Ushbu repozitoriyada 3 xil “iflos” (messy) dataset ustida bajarilgan tozalash ishlari keltirilgan.

## Loyihalar

1. **Student Marks** – bir nechta CSV fayllarni birlashtirish, ism/jins/sinf/ballarni tozalash.
2. **Customer Messy Data** – mijozlar ma’lumotlarini tozalash (telefon, email, manzil).
3. **Cafe Sales** – savdo ma’lumotlarini tozalash (sana, mahsulot, daromad).

## Papka tuzilishi

- `student_marks/` – birinchi loyiha
- `customer_messy_data/` – ikkinchi loyiha
- `cafe_sales/` – uchinchi loyiha

Har bir papka ichida:
- `data/` – asl CSV fayllar
- `*_cleaning.ipynb` – Jupyter notebook (tozalash bosqichlari)
- `cleaned_*.csv` – tozalangan natija
- `README.md` – shu loyihaga oid qisqacha izoh

## Ishga tushirish

```bash
git clone https://github.com/your-username/data-cleaning-projects.git
cd data-cleaning-projects
pip install -r requirements.txt
jupyter notebook student_marks/student_marks_cleaning.ipynb
