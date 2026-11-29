<div align="center">

<h1>🎓✨ CampusDesk — Student &amp; Marks Manager ✨🎓</h1>

<h3><em>Pure Java. No external libraries. Ranked lists, search, class stats, and CSV save/load.</em></h3>

<img src="https://img.shields.io/badge/🎓_CampusDesk-v1-ED8B00?style=for-the-badge" alt="CampusDesk">
<img src="https://img.shields.io/badge/Java-Pure_JDK-ED8B00?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/No_External_Libraries-✅-16A67A?style=for-the-badge" alt="No Libraries">
<img src="https://img.shields.io/badge/OOP-Done_Properly-0B1220?style=for-the-badge" alt="OOP">
<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License">

<p><strong>A Java console app that manages students and their marks — built with pure JDK, so anyone can compile and run it.</strong></p>

<a href="https://github.com/aryancodes-dev/campusdesk"><img src="https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&amp;logo=github" alt="GitHub"></a>
<a href="https://aryancodes-dev.github.io/"><img src="https://img.shields.io/badge/🌐_Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge" alt="Portfolio"></a>

</div>

---

## 📑 Table of Contents

- [✨ What is CampusDesk?](#-what-is-campusdesk)
- [🏆 What It Proves (for a Resume)](#-what-it-proves-for-a-resume)
- [🎯 Features](#-features)
- [🚀 How to Use](#-how-to-use)
- [🧪 Try It First](#-try-it-first)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🔒 Privacy & Honest Limits](#-privacy--honest-limits)
- [🤝 Contributing](#-contributing)
- [💜 Credits](#-credits)

---

## ✨ What is CampusDesk?

<div align="center">

<table>
<tr><td>🎓</td><td>📊</td><td>🔍</td><td>💾</td></tr>
<tr><td><strong>Students</strong></td><td><strong>Marks &amp; Grades</strong></td><td><strong>Search &amp; Rank</strong></td><td><strong>CSV Save / Load</strong></td></tr>
</table>

</div>

**CampusDesk manages students and their marks from the terminal — add a student, add marks, see the ranked list, search by name or roll, check class stats, and everything auto-saves to a CSV file.**

```
🎓 CampusDesk
1. Add student (roll, name, course)
2. Add marks per subject
3. View all students — ranked by total marks
4. Search by roll number or name
5. Class stats — total students, class average, topper
6. Load demo data
0. Save & exit
```

> **Pure JDK. No external libraries. No database. No internet.** ☕

---

## 🏆 What It Proves (for a Resume)

<div align="center">

<table>
<tr><th>Skill</th><th>How CampusDesk proves it</th></tr>
<tr><td>🧩 <strong>OOP done properly</strong></td><td>Separate <code>Student</code> (data + grade logic) and <code>StudentManager</code> (list, search, sort, persistence) classes — not one giant file</td></tr>
<tr><td>📚 <strong>Collections + Streams</strong></td><td>Search by name, sort by total marks, class average — with Java Collections and Streams</td></tr>
<tr><td>💾 <strong>File persistence</strong></td><td>Students save to <code>students.csv</code> and reload on next run</td></tr>
<tr><td>✅ <strong>Validation</strong></td><td>Duplicate roll numbers rejected, marks must be 0–100</td></tr>
<tr><td>🖥️ <strong>Clean CLI</strong></td><td>Numbered menu, clear output, demo data for instant testing</td></tr>
</table>

</div>

---

## 🎯 Features

<div align="center">

<table>
<tr><th>#</th><th>Feature</th><th>What it does</th></tr>
<tr><td><strong>1</strong></td><td><strong>Add student</strong></td><td>Roll, name, course — duplicate rolls rejected</td></tr>
<tr><td><strong>2</strong></td><td><strong>Add marks</strong></td><td>Per subject, with automatic <strong>total, average and grade (A/B/C/D/F)</strong></td></tr>
<tr><td><strong>3</strong></td><td><strong>Ranked list</strong></td><td>View all students <strong>ranked by total marks</strong></td></tr>
<tr><td><strong>4</strong></td><td><strong>Search</strong></td><td>By roll number <strong>or</strong> name</td></tr>
<tr><td><strong>5</strong></td><td><strong>Class stats</strong></td><td>Total students, class average, <strong>topper</strong></td></tr>
<tr><td><strong>6</strong></td><td><strong>Demo data</strong></td><td>3 students loaded in one keypress</td></tr>
<tr><td><strong>7</strong></td><td><strong>Auto-save</strong></td><td>Saves to <code>students.csv</code> on exit — re-run the app, your students are still there</td></tr>
</table>

</div>

### 📊 Grades

| Average | Grade |
|:---:|:---:|
| 90–100 | 🅰️ **A** |
| 80–89 | 🅱️ **B** |
| 70–79 | **C** |
| 60–69 | **D** |
| Below 60 | **F** |

---

## 🚀 How to Use

### Run It

```bash
# Compile
javac -encoding UTF-8 -d out src/com/campusdesk/*.java

# Run
java -cp out com.campusdesk.Main
```

**Or, the easy way:**

| System | Command |
|:---|:---|
| 🐧 **Linux / Mac** | `./run.sh` |
| 🪟 **Windows** | `run.bat` |

**Requirements:** Java JDK 8+ • Nothing else — no libraries, no build tool, no internet

---

## 🧪 Try It First

| Step | Press | What happens |
|:---:|---|:---|
| **1** | `6` | Demo data — 3 students loaded in one keypress |
| **2** | `3` | Ranked list — see them sorted by total marks |
| **3** | `5` | Class stats — total students, average, topper |
| **4** | `0` | Save & exit — writes `students.csv` |
| **5** | Run again | Your students are still there, loaded from `students.csv` ✨ |

```
🎓 CampusDesk — Demo
1. Aarav Sharma   | BCA | Total: 452 | Avg: 90.4 | Grade: A
2. Priya Patel    | BCA | Total: 438 | Avg: 87.6 | Grade: B
3. Rohan Kumar    | BCA | Total: 421 | Avg: 84.2 | Grade: B

📊 Class Stats: 3 students | Average: 87.4 | Topper: Aarav Sharma
```

---

## 🛠️ Tech Stack

<div align="center">

<table>
<tr><th>Layer</th><th>Technology</th></tr>
<tr><td>☕ <strong>Language</strong></td><td>Java — pure JDK, no external libraries</td></tr>
<tr><td>📚 <strong>Concepts</strong></td><td>OOP, Collections, Streams, File I/O, CSV persistence</td></tr>
<tr><td>🖥️ <strong>Interface</strong></td><td>Clean console CLI — numbered menu</td></tr>
<tr><td>💾 <strong>Storage</strong></td><td><code>students.csv</code> — plain text, human-readable</td></tr>
<tr><td>🐧🪟 <strong>Run</strong></td><td><code>run.sh</code> (Linux/Mac) • <code>run.bat</code> (Windows)</td></tr>
</table>

</div>

---

## 📁 Project Structure

```
🎓 campusdesk/
│
├── 📂 src/com/campusdesk/
│   ├── 🏠 Main.java            # Menu + input handling
│   ├── 👤 Student.java         # Student data, total / average / grade, CSV format
│   └── 🗂️ StudentManager.java  # List, search, sort, save / load
├── ▶️ run.sh                   # Run on Linux / Mac
├── ▶️ run.bat                  # Run on Windows
├── 💾 students.csv             # Your data (created on first save)
└── 📖 README.md                # You are here ✨
```

---

## 🔒 Privacy & Honest Limits

- 💾 **Your data stays on your computer** — `students.csv` is a local file, nothing is uploaded
- 🔑 **No account, no server, no internet** — pure offline Java

> **Honest limit:** this is a **console app with CSV storage** — perfect for learning OOP, Collections, and file handling. It is not a web app or a database system. A real college system would need a database, multi-user login, and a web interface — that's a future version, not faked here.

---

## 🤝 Contributing

Found a bug, a better grade rule, or a cleaner menu?

> Open an issue or a pull request — **real improvements only, no fake features.** 🎓

---

## 💜 Credits

<div align="center">

<h3>Built with 💜 by</h3>

<h2><a href="https://github.com/aryancodes-dev">Aryan Kumar Shah</a></h2>
<h3><em>Aspiring Software Developer</em></h3>

<p>
<a href="https://github.com/aryancodes-dev"><img src="https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&logo=github" alt="GitHub"></a>
<a href="https://www.youtube.com/@aryancodes_dev"><img src="https://img.shields.io/badge/YouTube-@aryancodes__dev-FF0000?style=for-the-badge&logo=youtube" alt="YouTube"></a>
<a href="https://aryancodes-dev.github.io/"><img src="https://img.shields.io/badge/Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge" alt="Portfolio"></a>
</p>

<p>📧 <strong>Email:</strong> arynkmrshh@gmail.com</p>

<hr>

<p>🎓 <em>Students, marks, and ranks — managed the clean Java way.</em> ☕</p>

<p><strong>⭐ If CampusDesk helped you learn OOP, star this repo! ⭐</strong></p>

</div>
