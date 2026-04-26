# Retail Rocket — Продуктовая аналитика

#### Продуктовая аналитика на основе логов событий платформы Retail Rocket. 
*Датасет: ~2.7 млн событий (view, addtocart, transaction).*

📊 [Дашборд в Tableau ](https://www.tableau.com/)

---

##  Цель проекта

Провести полный аналитический цикл платформы:
выявить узкие места в воронке конверсии, сегментировать
пользователей по поведению и проверить продуктовую гипотезу через A/B тест.

---

## Структура проекта

```text
Retail-Rocket-E-Commerce-Events-pet-project/
├── data/
│   ├── raw/          # исходные CSV
│   └── processed/    # очищенные данные и агрегаты
├── notebooks/
│   ├── 01_eda.ipynb       # загрузка, чистка
│   ├── 02_funnel.ipynb    # воронка конверсии по дням и часам
│   ├── 03_rfm.ipynb       # RFM сегментация
│   ├── 04_cohorts.ipynb   # когортный анализ и удержание
│   └── 05_ab_test.ipynb   # A/B тест, z-test, выводы
├── dashboard/ 
│   └── plotly_dashboard.html  # локальный интерактивный дашборд
│   
├── requirements.txt # Зависимости
└── README.md
```
---

## Стек технологий
* Python
* DuckDB
* SQL
* Plotly, Seaborn
* Tableau
* Jupyter Notebook
* Git, GitHub
---

### **Источник данных:** [Retail Rocket на Kaggle](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset)

---

#### *Телеграм: @r0kat*

