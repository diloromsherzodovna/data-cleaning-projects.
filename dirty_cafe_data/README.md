# Café savdo maʼlumotlarini tozalash loyihasi

**Maqsad**: `dirty_cafe_sales.csv` faylidagi iflos maʼlumotlarni tahlil qilish va tozalash.

**Manba**: (https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

**Hajmi**: 10000 qator, 8 ustun.

## Aniqlangan muammolar

| Ustun               | Yo‘qotilgan qiymatlar (%) | Boshqa muammolar |
|---------------------|---------------------------|------------------|
| Payment Method      | 25.8%                     | `UNKNOWN`, `ERROR` |
| Location            | 32.7%                     | `UNKNOWN`, `ERROR` |
| Item                | 3.3%                      | `UNKNOWN`, `ERROR` |
| Transaction Date    | 1.6%                      | `UNKNOWN`, noto‘g‘ri format |
| Quantity, Price, Total Spent | ~1.5% | `ERROR` matni, noto‘g‘ri tiplar |

## Tozalash bosqichlari

1. **Nusxa olish** – `df_raw = df.copy()` (taqqoslash uchun)
2. **Raqamli ustunlarni o‘tkazish** – `pd.to_numeric(errors='coerce')`
3. **Sana ustunini formatlash** – `pd.to_datetime(format='%Y-%m-%d')`
4. **`UNKNOWN` va `ERROR` ni `NA` ga almashtirish**
5. **Yo‘qotilgan qiymatlarni to‘ldirish**:
   - `Quantity`, `Price Per Unit` → mediana
   - `Item` → eng ko‘p uchraydigan (mode)
   - `Payment Method`, `Location` → `'Unknown'`
   - `Transaction Date` → eng ko‘p uchraydigan sana
6. **`Total Spent` ni qayta hisoblash**
7. **Tozalangan faylni saqlash** – `cafe_sales_clean.csv`

## Natija

- Barcha yo‘qotilgan qiymatlar to‘ldirildi.
- Maʼlumotlar tahlilga tayyor holatga keltirildi.
- Tozalangan fayl hajmi: 10000 qator, 8 ustun.

## Ishga tushirish

```bash
# Kutubxonalarni o‘rnatish
pip install -r requirements.txt

# Notebookni ishga tushirish
jupyter notebook notebooks/02_data_cleaning.ipynb
