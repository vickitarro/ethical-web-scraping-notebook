# Ethical Web Scraping – RemoteOK

## 📌 Project Overview
This project demonstrates **ethical web scraping** using the **RemoteOK public API**.  
The goal is to collect **publicly available job listings** in a transparent and reproducible way, without bypassing authentication, paywalls, or site restrictions.

The scraping process is fully documented using a **Jupyter Notebook** and focuses on **raw data extraction** before any cleaning or analysis.

---

## 📊 Data Source
- **Source:** RemoteOK Public API  
- **Access Type:** Public, no authentication required  
- **Method:** API-based data extraction  
- **Ethical Considerations:**  
  - No login or private endpoints accessed  
  - No CAPTCHA bypass  
  - Rate-limited requests  
  - Data collected only from publicly available endpoints  

---

## 📂 Files in This Repository
- `remoteok_ethical_scraping.ipynb`  
  → Jupyter Notebook documenting the scraping and aggregation process  

- `remoteok_jobs_raw_aggregated.csv`  
  → Aggregated **raw dataset** containing job listings  

---

## 🧾 Dataset Fields
The raw dataset includes the following fields:
- **job_title**
- **company**
- **location**
- **tags**
- **url**

---

## 🔢 Data Volume
- Jobs were aggregated across multiple public tags to overcome single-request API limits.
- **Total raw entries extracted:** 586  
- The dataset is intentionally kept **raw** (duplicates and inconsistencies may exist).

---

## 🛠 Tools & Technologies
- Python
- Jupyter Notebook
- Requests
- Pandas
- VS Code

---

## ⚠️ Notes
- This repository focuses on **raw data collection only**.
- Data cleaning, deduplication, and analysis can be performed as a separate step if required.

---

## ✅ Conclusion
This project showcases a responsible and ethical approach to web data collection using public APIs, with clear documentation and reproducibility.

