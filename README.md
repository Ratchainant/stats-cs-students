# Statistics for Computer Science — Lab notebooks for learners

[![English](https://img.shields.io/badge/lang-English-blue)](README.md) [![ภาษาไทย](https://img.shields.io/badge/lang-%E0%B8%A0%E0%B8%B2%E0%B8%A9%E0%B8%B2%E0%B9%84%E0%B8%97%E0%B8%A2-lightgrey)](README.th.md)

🇹🇭 [อ่านเป็นภาษาไทย](README.th.md)

Notebooks for the YouTube series *Statistics for Computer Science* (English and Thai audio and subtitles), from describing data and probability to the family of distributions, the limit theorems and statistical inference, with examples from computer science: API logs, latency, packets and hash functions. Every lab has an English notebook; the links below open them.

📖 **Read the lessons online:** https://ratchainant.github.io/stats-cs-students/en/

Each lab has two files:

- **✏️ Starter** (`.en.student.ipynb`) — most of the code is ready; watch the video and fill in only the `✏️ TODO`s. Each TODO gives the time in the video where that code is explained.
- **✅ Solution** (`.en.ipynb`) — the same code as in the video, ready to run; compare when you get stuck.

## Getting started

1. Click **Open in Colab** for the lab you want (or download the `.ipynb` and open it in Jupyter)
2. Run every cell from top to bottom; the first cell installs the packages the lab needs

The data in the labs is simulated with a fixed seed; every output shown comes from a real run.

## EP01 Describing Data

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1 — Meet the Data | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab1-meet-the-data.en.student.ipynb) · [file](ep01-describing-data/ep01-lab1-meet-the-data.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab1-meet-the-data.en.ipynb) · [file](ep01-describing-data/ep01-lab1-meet-the-data.en.ipynb) |
| Lab 2 — Spread and Pictures | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab2-spread-and-pictures.en.student.ipynb) · [file](ep01-describing-data/ep01-lab2-spread-and-pictures.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab2-spread-and-pictures.en.ipynb) · [file](ep01-describing-data/ep01-lab2-spread-and-pictures.en.ipynb) |
| Lab 3 — Standard Scores and Outliers | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab3-standard-scores.en.student.ipynb) · [file](ep01-describing-data/ep01-lab3-standard-scores.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab3-standard-scores.en.ipynb) · [file](ep01-describing-data/ep01-lab3-standard-scores.en.ipynb) |
| Lab 4 — The Same with pandas and SciPy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab4-pandas-scipy.en.student.ipynb) · [file](ep01-describing-data/ep01-lab4-pandas-scipy.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep01-describing-data/ep01-lab4-pandas-scipy.en.ipynb) · [file](ep01-describing-data/ep01-lab4-pandas-scipy.en.ipynb) |

## EP02 Relationships Between Variables

| Lab | ✏️ Starter | ✅ Solution |
|---|---|---|
| Lab 1 — Tables and Time | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab1-tables-and-time.en.student.ipynb) · [file](ep02-relationships/ep02-lab1-tables-and-time.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab1-tables-and-time.en.ipynb) · [file](ep02-relationships/ep02-lab1-tables-and-time.en.ipynb) |
| Lab 2 — Scatter and r by Hand | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab2-scatter-and-r.en.student.ipynb) · [file](ep02-relationships/ep02-lab2-scatter-and-r.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab2-scatter-and-r.en.ipynb) · [file](ep02-relationships/ep02-lab2-scatter-and-r.en.ipynb) |
| Lab 3 — Correlation Traps | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab3-correlation-traps.en.student.ipynb) · [file](ep02-relationships/ep02-lab3-correlation-traps.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab3-correlation-traps.en.ipynb) · [file](ep02-relationships/ep02-lab3-correlation-traps.en.ipynb) |
| Lab 4 — The Same with pandas and SciPy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab4-pandas-scipy.en.student.ipynb) · [file](ep02-relationships/ep02-lab4-pandas-scipy.en.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ratchainant/stats-cs-students/blob/main/ep02-relationships/ep02-lab4-pandas-scipy.en.ipynb) · [file](ep02-relationships/ep02-lab4-pandas-scipy.en.ipynb) |

## License

Code in the notebooks is under [MIT](LICENSE); everything else (notebook text, the site, and the videos) is under [CC BY-NC-SA 4.0](LICENSE-CONTENT.md). Details and the sources the course cites are in [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
