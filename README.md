# thelook_ecommerce_analysis_1
Berisi hasil analisa untuk dataset thelook ecommerce

visit : 
https://markdownlivepreview.com/

rules : 

# title
## sub-title
### sub-topic

--- garis pembatas

**namatext**  bold
*namatext*  italic

```

query temen temen

```
---
# TUJUAN

melakukan analisa untuk memberikan insight agar thelook bertumbuh
---


---
# DATASET

bigquery public data -> the look ecommerce
---

---

# TOOLS

- bigquery

# Language
- SQL
---


test<br>
<img width="1440" height="900" alt="Screenshot 2026-05-21 at 21 54 05" src="https://github.com/user-attachments/assets/f48b1924-ff9c-44f4-ad8f-1558fcb44acf" />



<img width="2310" height="1300" alt="image" src="https://github.com/user-attachments/assets/b269307b-6227-4ede-81f2-f8445a3e8b30" />


# ANALISA

## 1. **bagaimana penjualan per kategori dari product yang tersedia di thelook ecommerce ?**

```
SELECT
  p.category,
  SUM(oi.sale_price) AS total_sales,
  COUNT(oi.id) AS total_items_sold
FROM `bigquery-public-data.thelook_ecommerce.orders` AS o
INNER JOIN `bigquery-public-data.thelook_ecommerce.order_items` AS oi
  ON o.order_id = oi.order_id
INNER JOIN `bigquery-public-data.thelook_ecommerce.products` AS p
  ON oi.product_id = p.id
GROUP BY p.category
ORDER BY total_sales DESC
```

**output**

- kategori penjualan terbanyak ada pada Outerwear & Coats , Jeans , Sweaters



## 2. **berapa banyak order yang tercreate pada thelook ecommerce berdasarkan gendernya?**
```
select u.gender , o.status , count(*) as total_order
FROM bigquery-public-data.thelook_ecommerce.orders as o
INNER JOIN bigquery-public-data.thelook_ecommerce.users as u
  ON o.user_id = u.id
GROUP BY u.gender , o.status
ORDER BY total_order DESC
```
**output**
- baik female dan juga male banyak order masih pada status shipped yang jika ditotal ada di angka 37k-ish , setelah status complete dengan jumlah order hingga di angka 30k-ish
