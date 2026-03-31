#  Clinical Trial Eligibility Screening

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Domain](https://img.shields.io/badge/Domain-Clinical%20Data-red?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-green?style=for-the-badge)

---

## 📌 Overview

This project simulates how patients are screened for clinical trial eligibility based on basic health parameters.

It applies simple rule-based logic to determine whether a patient qualifies and provides clear reasons in case of rejection.

---

## 🎯 Problem Statement

In clinical research, selecting the right participants is critical.
Patients must meet specific inclusion criteria to ensure safety and accurate study results.

This project models that screening process using structured logic.

---

## ⚙️ How It Works

1. Generates patient data (Age, Weight, Height, Blood Sugar)
2. Calculates BMI
3. Applies eligibility criteria:

   * Age between 18–60
   * BMI below 30
   * Blood sugar below 180
4. Classifies patients as:

   * Eligible
   * Not Eligible (with reason)
5. Stores results in a CSV file

---

##  Output Example

| ID | Age | BMI  | Sugar | Status       | Reason             |
| -- | --- | ---- | ----- | ------------ | ------------------ |
| 1  | 25  | 23.4 | 140   | Eligible     | Meets all criteria |
| 2  | 65  | 28.1 | 150   | Not Eligible | Age out of range   |

---

## 🛠️ Tech Stack

* Python
* Random module
* CSV file handling

---

## 📂 Files

* `main.py` → Core logic
* `clinical_trial_data.csv` → Generated dataset

---

## 💡 Key Learning

* Data generation and handling
* Rule-based decision systems
* Clinical data filtering logic
* Basic analysis of results

---

##  Future Improvements

* Add more clinical parameters
* Perform deeper statistical analysis
* Build dashboard for visualization
* Integrate real datasets

---

## Why This Project

This project reflects my approach to learning data analytics by focusing on real-world healthcare workflows such as patient screening and data-driven decision making.

---

##  About Me

I am transitioning from a healthcare background into data analytics and building projects that combine domain knowledge with data skills.

---
