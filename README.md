# Data Cleaning Projects

Ushbu repozitoriyada 3 xil “iflos” (messy) dataset ustida bajarilgan tozalash ishlari keltirilgan.

## Loyihalar

1. **Customer Messy Data** – mijozlar ma’lumotlarini tozalash (telefon, email, manzil).
2. **Cafe Sales** – savdo ma’lumotlarini tozalash (sana, mahsulot, daromad).
3. **Student Marks** – bir nechta CSV fayllarni birlashtirish, ism/jins/sinf/ballarni tozalash.

## Papka tuzilishi

- `customer_messy_data/` – birinchi loyiha
- `dirt_cafe` – ikkinchi loyiha
- `ztudent_marks/` – uchinchi loyiha
  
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
