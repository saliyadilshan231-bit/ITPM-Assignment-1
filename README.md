# 📝 Singlish to Sinhala Transliteration Testing

> **IT3040 – IT Project Management (ITPM) | Assignment 1 | SLIIT**

![Python](https://img.shields.io/badge/Python-3.11%2B-blue?style=flat-square&logo=python)
![Playwright](https://img.shields.io/badge/Playwright-Automation-green?style=flat-square&logo=playwright)
![OpenPyXL](https://img.shields.io/badge/OpenPyXL-Excel-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📌 Project Overview

This project evaluates the **accuracy and reliability** of a chat-based **Singlish-to-Sinhala transliteration tool**.

🔗 **Tool Under Test:**
[https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator)

The system uses **50 automated negative test cases** to identify incorrect or unexpected transliteration outputs. All tests are executed using a **Python + Playwright** automation framework, and results are recorded in an Excel sheet.

---

## 🎯 Objectives

- ✅ Validate transliteration accuracy
- ✅ Identify failure scenarios using **negative testing**
- ✅ Automate testing with **Playwright**
- ✅ Store and analyze results efficiently using **Excel**

---

## 🛠️ Technologies Used

| Technology               | Purpose                    |
|--------------------------|----------------------------|
| Python 3.11 / 3.12       | Core programming language  |
| Playwright               | Browser automation         |
| OpenPyXL                 | Excel file handling        |
| Google Chrome / Chromium | Test execution browser     |

---

## ⚙️ Installation Guide

### 1️⃣ Clone or Download the Project

```bash
git clone https://github.com/saliyadilshan231-bit/ITPM-Assignment-1.git
cd test_automation
```

### 2️⃣ Install Dependencies

```bash
pip install playwright openpyxl
```

### 3️⃣ Install Playwright Browsers

```bash
playwright install
```

---

## ▶️ Running the Automation Script

```bash
python test_automation.py \
  --excel "Assignment 1 - Test cases.xlsx" \
  --url "https://www.pixelssuite.com/chat-translator" \
  --wait-ms 5000 \
  --type-delay-ms 80 \
  --slow-mo-ms 200 \
  --save-every 1 \
  --keep-open
```

---

## 📂 Project Structure

```
test_automation/
│
├── test_automation.py               # Main automation script
├── Assignment 1 - Test cases.xlsx   # Test cases and results
└── README.md                        # Project documentation
```

---

## 📊 Output

After execution, the Excel file is automatically updated with the following columns:

| Column        | Description                           |
|---------------|---------------------------------------|
| Actual Output | Transliteration result from the tool  |
| Status        | Pass / Fail based on comparison       |

---

## 👨‍💻 Author

| Field       | Details                        |
|-------------|--------------------------------|
| Name        | Saliya Dilshan                 |
| Student ID  | IT23637764                     |
| Module      | IT3040 – IT Project Management |
| Institution | SLIIT                          |

---

## ⚠️ Important Notes

- Ensure the Excel file name is **exactly correct**
- Maintain a **stable internet connection**
- Do **not close the browser** during execution

---

## ✅ Final Submission Checklist

- [x] Excel file completed (50 test cases)
- [x] Automation script executed
- [x] GitHub repository updated
- [x] README.md added
- [x] ZIP file submitted to CourseWeb

---

*IT3040 – IT Project Management | SLIIT | Assignment 1*
