# SAP S/4HANA Quantity Contracts (`MK`), Quota Arrangement (`MEQ3`) & Automated Source Determination Case Study

![SAP S/4HANA MM](https://img.shields.io/badge/SAP-S%2F4HANA%20MM-0070B8?style=flat-square&logo=sap)
![Sourcing](https://img.shields.io/badge/SOURCING-CONTRACTS%20(MK)%20%7C%20QUOTA-2E7D32?style=flat-square)
![Automation](https://img.shields.io/badge/AUTOMATION-ME51N%20SOURCE%20DETERMINATION-EF6C00?style=flat-square)

## 1. Executive Summary & Business Scenario

This portfolio project documents a strategic **Sourcing & Automated Source Determination** configuration on **SAP S/4HANA (Plant `1010` – Hamburg)**.

The objective was to eliminate manual vendor selection and distribute purchasing volume across two strategic suppliers using **Quantity Contracts (`MK`)** and a **70% / 30% Quota Arrangement (`MEQ3`)**, validated via automated **Source of Supply** assignment inside a **Purchase Requisition (`ME51N`)**.

---

## 2. End-to-End Sourcing Architecture & T-Code Map

| Phase | Process Step | SAP T-Code | Key Configuration & Operational Output |
| :--- | :--- | :--- | :--- |
| **1. Contract A** | Quantity Contract (`MK`) | `ME33K` | **Contract `4600000033`** — Vendor `1000008` (`1,000 PC × 100.00 EUR`, Plant `1010`). |
| **2. Contract B** | Quantity Contract (`MK`) | `ME33K` | **Contract `4600000034`** — Vendor `METAL95` (`1,000 PC × 92.00 EUR`, Plant `1010`). |
| **3. Quota Split** | Quota Arrangement | `MEQ3` | **Quota Arr. `7`** — Material `640`: **`70%` (`1000008`)** / **`30%` (`METAL95`)**, Min. Qty `100 PC`. |
| **4. Validation** | Auto Source Determination | `ME51N` | PR for **`100 PC`** automatically assigned **Fixed Vendor `1000008`** and **Info Record `5300005033`**. |

---

## 3. Step-by-Step Execution & System Proof

### 1. Quantity Contract – Primary Supplier (`ME33K`)
Created Quantity Contract **`4600000033`** (`Document Type MK`) with **`1000008 ANADOLU CELIK VE METAL SAN. A.`** for **1,000 PC** of Material **`640`** at **`100.00 EUR / PC`**.

![ME33K Contract 4600000033](01_ME33K_Contract_4600000033_1000008.jpg)

### 2. Quantity Contract – Secondary Supplier (`ME33K`)
Created Quantity Contract **`4600000034`** (`Document Type MK`) with **`METAL95 (METAL PAHALI AMA FAST)`** for **1,000 PC** of Material **`640`** at **`92.00 EUR / PC`**.

![ME33K Contract 4600000034](02_ME33K_Contract_4600000034_METAL95.jpg)

### 3. Quota Arrangement Configuration (`MEQ3`)
Configured **Quota Arrangement `7`** (`10.12.2026 – 31.12.2027`, Minimum Qty **`100 PC`**) splitting procurement volume **`70%`** to **`1000008`** and **`30%`** to **`METAL95`**.

![MEQ3 Quota Arrangement 70/30](03_MEQ3_Quota_Arrangement_70_30.jpg)

### 4. Automated Source of Supply Determination (`ME51N`)
Created a Purchase Requisition for **`100 PC`** of Material **`640`** (`Plant 1010`). SAP automatically evaluated the active Quota Arrangement and populated **Fixed Vendor `1000008`** along with **Info Record `5300005033`**.

![ME51N Auto Source Determination](04_ME51N_Auto_Source_Determination.jpg)
