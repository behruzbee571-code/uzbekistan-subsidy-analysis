# 🏠 Uzbekistan Mortgage Subsidy Analysis (2026) | O‘zbekistonda Ipoteka Subsidiyalari Tahlili (2026)

![Python](https://shields.io)
![Pandas](https://shields.io)
![Visualization](https://shields.io)
![Machine Learning](https://shields.io)

---

## 🇬🇧 English Version

### 📌 Project Overview
This project analyzes official data on state mortgage subsidies allocated for low-income citizens and families in need of housing improvement in Uzbekistan for **2026** (under Presidential Decree **PF-29**). The goal is to evaluate regional demand, competition levels per subsidy quota, and approval rates across all 14 administrative regions.

### 🎯 Key Objectives
* **Data Cleaning & Validation:** Removing aggregate summary rows, handling structural anomalies, and preparing clean regional metrics.
* **Feature Engineering:** Calculating regional competition ratios (applications per 1 subsidy quota) and applicant approval percentages.
* **Exploratory Data Analysis (EDA):** Comparing regional demand against state-allocated quotas.
* **Machine Learning:** Encoding categorical variables and building a regression pipeline to analyze quota distribution relationships.

### 📊 Key Insights
* **100% Quota Utilization:** All **30,000** state-allocated subsidy slots across the 14 regions were fully distributed.
* **National Average Competition:** On average, **7.8 applicants** competed for every 1 subsidy slot nationwide (approx. 12.8% approval rate).
* **High-Demand Regions:** **Jizzakh** (11.7 applications per slot, 8.5% approval rate) and **Syrdarya** (10.2 applications per slot, 9.8% approval rate) experienced significantly higher competition than the national average, indicating a need for increased quota allocation in future cycles.

### 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn (`LabelEncoder`, `LinearRegression`)
* **Environment:** Google Colab

---

## 🇺🇿 O‘zbekcha Talqin

### 📌 Loyiha Haqida
Ushbu loyiha O‘zbekiston Respublikasi Prezidentining **PF-29-sonli Farmoniga** asosan **2026-yilda** daromadi yuqori bo‘lmagan hamda uy-joy sharoitlarini yaxshilashga muhtoj fuqarolar uchun ajratilgan ipoteka subsidiyalari statistikasini tahlil qiladi. Loyihaning asosiy maqsadi — 14 ta hudud kesimida aholi talabi, 1 ta subsidiya o‘rniga to‘g‘ri keladigan raqobat darajasi va arizalarning qondirilish foizini aniqlashdir.

### 🎯 Asosiy Vazifalar
* **Ma’lumotlarni tozalash (Data Cleaning):** Umumiy yig‘indi ("Jami") qatorini va ortiqcha indekslarni olib tashlash, ma’lumotlar aniqligini tekshirish.
* **Yangi ko‘rsatkichlar yaratish (Feature Engineering):** Har bir hududda 1 ta limitga nechta ariza to‘g‘ri kelishini va muvaffaqiyat foizini hisoblash.
* **Tahlil va Vizualizatsiya (EDA):** Hududlar kesimida ajratilgan limitlar va tushgan arizalarni solishtirish.
* **Machine Learning:** Matnli hudud nomlarini raqamlashtirish (`LabelEncoder`) va chiziqli bog‘liqliklarni modellashtirish.

### 📊 Asosiy Tahliliy Xulosalar
* **Kvotalarning to‘liq o‘zlashtirilishi:** Respublika bo‘yicha 14 ta hududga ajratilgan **30 000 ta** subsidiya limiti 100% to‘liq taqsimlangan.
* **Respublika o‘rtacha raqobati:** Mamlakat bo‘yicha o‘rtacha **1 ta subsidiya o‘rniga 7.8 ta ariza** to‘g‘ri kelgan (o‘rtacha qondirilish ko‘rsatkichi — 12.8%).
* **Talab eng yuqori hududlar:** **Jizzax** (1 o‘ringa 11.7 ta ariza, 8.5% muvaffaqiyat) va **Sirdaryo** (1 o‘ringa 10.2 ta ariza, 9.8% muvaffaqiyat) viloyatlarida raqobat respublika o‘rtachasidan ancha yuqori bo‘lib, kelgusi yillarda ushbu hududlarga qo‘shimcha kvota ajratish maqsadga muvofiq.

### 🛠️ Ishlatilgan Texnologiyalar
* **Dasturlash tili:** Python
* **Ma’lumotlar tahlili:** Pandas, NumPy
* **Grafiklar:** Matplotlib, Seaborn
* **Mashinani o‘qitish (ML):** Scikit-learn (`LabelEncoder`, `LinearRegression`)
* **Ish muhiti:** Google Colab
