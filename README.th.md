# Statistics for Computer Science — Lab notebooks สำหรับผู้เรียน

[![English](https://img.shields.io/badge/lang-English-lightgrey)](README.md) [![ภาษาไทย](https://img.shields.io/badge/lang-%E0%B8%A0%E0%B8%B2%E0%B8%A9%E0%B8%B2%E0%B9%84%E0%B8%97%E0%B8%A2-red)](README.th.md)

Notebook ประกอบคลิป YouTube ชุด *Statistics for Computer Science* ตั้งแต่การบรรยายข้อมูลและความน่าจะเป็น ไปจนถึงตระกูลของ distribution ทฤษฎีบทลิมิต และการอนุมานเชิงสถิติ พร้อมตัวอย่างจากงาน computer science เช่น log ของ API, latency, packet และ hash function

📖 **อ่านเนื้อหาบทเรียนออนไลน์:** https://ratchainant.github.io/stats-cs-students/

แต่ละ lab มี 2 ไฟล์

- **✏️ Starter** — โค้ดส่วนใหญ่เตรียมไว้แล้ว ดูคลิปแล้วเติมเฉพาะจุด `✏️ TODO` ทุกจุดบอกเวลาในคลิปที่อธิบายโค้ดตรงนั้น
- **✅ เฉลย** — โค้ดชุดเดียวกับในคลิป รันได้ทันที ใช้เทียบเมื่อติด

🇬🇧 **English:** [README in English](README.md) · notebook ภาษาอังกฤษ (`.en.ipynb`) อยู่ในโฟลเดอร์เดียวกัน

## เริ่มต้น

1. กดปุ่ม **Open in Colab** ของ lab ที่ต้องการ (หรือดาวน์โหลด `.ipynb` ไปเปิดใน Jupyter บนเครื่อง)
2. รันทุก cell จากบนลงล่าง cell แรกติดตั้ง package ที่ lab ต้องใช้ให้เอง

ข้อมูลใน lab เป็นข้อมูลจำลองที่ fix seed ไว้ ส่วนผลลัพธ์ทั้งหมดมาจากการรันจริง

## EP01 Describing Data

| Lab | ✏️ Starter | ✅ เฉลย | 🇬🇧 English |
|---|---|---|---|
| Lab 1 — Meet the Data | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab1-meet-the-data.student.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab1-meet-the-data.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab1-meet-the-data.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab1-meet-the-data.ipynb) | [starter](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab1-meet-the-data.en.student.ipynb) · [solution](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab1-meet-the-data.en.ipynb) |
| Lab 2 — Spread and Pictures | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab2-spread-and-pictures.student.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab2-spread-and-pictures.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab2-spread-and-pictures.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab2-spread-and-pictures.ipynb) | [starter](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab2-spread-and-pictures.en.student.ipynb) · [solution](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab2-spread-and-pictures.en.ipynb) |
| Lab 3 — Standard Scores and Outliers | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab3-standard-scores.student.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab3-standard-scores.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab3-standard-scores.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab3-standard-scores.ipynb) | [starter](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab3-standard-scores.en.student.ipynb) · [solution](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab3-standard-scores.en.ipynb) |
| Lab 4 — The Same with pandas and SciPy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab4-pandas-scipy.student.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab4-pandas-scipy.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab4-pandas-scipy.ipynb) · [ไฟล์](ep01-describing-data/ep01-lab4-pandas-scipy.ipynb) | [starter](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab4-pandas-scipy.en.student.ipynb) · [solution](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab4-pandas-scipy.en.ipynb) |

## License

code ใน notebook ใช้ [MIT](LICENSE) ส่วนเนื้อหาอื่นทั้งหมด (ข้อความใน notebook, เว็บ และวิดีโอ) ใช้ [CC BY-NC-SA 4.0](LICENSE-CONTENT.md) รายละเอียดและแหล่งที่วิชานี้อ้างอิงอยู่ใน [LICENSE-CONTENT.md](LICENSE-CONTENT.md)
