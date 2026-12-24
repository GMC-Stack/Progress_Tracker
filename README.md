# ⚖️ Progress Tracker 3.0

A free, Excel-based personal productivity and well-being tracker.  
Monitor your energy, manage your goals, track your time, and develop your skills — all in one place.

---

## 📌 What is this?

The **Progress Tracker** is a personal dashboard built in Microsoft Excel.  
It brings together well-being monitoring, goal management, time tracking, and personal growth metrics into a single, automated file.

The tracker applies the same logic organizations use for KPIs and performance dashboards — but at the individual level.

> *"How do I actually know if I'm growing?"*  
> This tool was built to answer that question — week by week.

---

## ✨ Features

| Sheet | Description |
|---|---|
| 📋 Start here | One-page guide: routine, sheets, activity codes and daily check boxes |
| 👤 (NAME) Sheet | Ikigai-inspired purpose reflection and goal tracker with progress bars |
| 📊 (NAME) Sheet (2) | Monthly assertiveness self-assessment and Skills Reflection check-list |
| ⚠️ Risk assesment | Risk log with 5×5 matrix, Impact × Feasibility prioritization matrix, 2-4 week work plan |
| ⏱️ Progress calculator | Weekly time tracker across 6 activity categories and a weekly habit log |
| 🔋 Well-Being | Personal battery level across 5 dimensions |
| 📈 Weekly Progress | Weekly history, filled in by the save buttons |
| 📉 Statistics | Last-8-weeks KPIs, trend, averages by activity and well-being profile |

---

## ⚙️ Automation (`.xlsm` edition)

| Button / macro | What it does |
|---|---|
| **Save week** (Progress calculator, Well-Being) | Copies the current ratings into the matching week of Weekly Progress |
| **Reset week** (Progress calculator, Well-Being) | Empties the grid or the check boxes (Well-Being also moves the dates forward 7 days) |
| **Close week** (Weekly Progress) | Saves both sheets, resets them and moves to the next week in one click |
| **Close year & reset** (Weekly Progress) | Archives Weekly Progress and Statistics to a new `.xlsx`, then restarts from week 1 |

Week numbers follow the ISO 8601 standard, based on the first date in the Well-Being sheet.

---

## 🔋 Well-Being Dimensions

The tracker monitors 5 dimensions, each with 2 daily check boxes:

- ⚡ **Physical** — Energy, Healthy diet
- 🧠 **Mental** — Focus on what matters, Low mental fatigue
- 🌿 **Social** — Connection with people who matter, Intentions and optimism
- ✨ **Spiritual / Values** — Faith, prayer or meditation, Acting on your values
- 📚 **Personal Growth** — Active reading or learning, Concrete growth step

---

## 🚀 How to Get Started

1. **Download** `Progress_Tracker_3.0.xlsm`
2. **Unblock it** (Windows): right-click the file → *Properties* → tick **Unblock** → *OK*
3. **Open it** in Excel and choose **Enable content** to allow macros
4. **Read the "Start here" sheet** and personalize your profile
5. In **Well-Being**, check that the date in the first row is the Monday of your current week
6. Log your hours and check boxes during the week, then press **Close week**

If you cannot or do not want to enable macros, use `Progress_Tracker_3.0.xlsx`: same sheets and formulas, no buttons (copy the weekly values into Weekly Progress by hand).

> ⏱️ It takes about 10 minutes per day.  
> The value is in the trend, not in any single week.

---

## 📋 Requirements

- Microsoft 365 or Excel 2019 or later (the formulas use `IFS`; check boxes need Microsoft 365)
- Macros require the Excel desktop app; they do not run in Excel for the web
- Some features may not work correctly in Google Sheets or older Excel versions

---

## 📦 Files in this Repository

| File | Description |
|---|---|
| `Progress_Tracker_3.0.xlsm` | The tracker with buttons and macros — current version |
| `Progress_Tracker_3.0.xlsx` | Macro-free edition |
| `Progress_Tracker_3.0_Guide.pdf` | User guide |
| `README.md` | This file |
| `CONTRIBUTING.md` | How to contribute to this project |
| `CODE_OF_CONDUCT.md` | Community standards and values |
| `SECURITY.md` | Security policy and data privacy |
| `LICENSE` | Creative Commons CC BY 4.0 |

---

## 📖 User Guide

[`Progress_Tracker_3.0_Guide.pdf`](Progress_Tracker_3.0_Guide.pdf) covers setup, every sheet, how the ratings are calculated, and troubleshooting.

---

## 🔄 Changelog

### Version 3.0 — December 2026
- Added save, reset, weekly close and year-end close buttons (`.xlsm`), plus a macro-free `.xlsx` edition
- Well-Being reduced from 3 to 2 daily indicators per dimension, with new wording and score thresholds
- New Skills Reflection, Impact × Feasibility matrix (replaces the Problem Matrix), work plan and weekly habit log
- New rating rules in the Progress calculator
- Statistics rebuilt around last-8-weeks KPIs and three charts (replaces the previous five)
- Week number now follows ISO 8601
- The long glossary sheet is replaced by a short "Start here" page
- Fixes: Statistics averages now include weeks 1 and 2 and use the last recorded weeks
- New user guide for 3.0
- Fixes: the Spiritual Balance score is now visible on Well-Being; corrected the instructions for the assertiveness quiz and the Well-Being check boxes

> Upgrading from 2.0: Well-Being scores are not comparable between the two versions, because indicators and thresholds changed.

### Version 2.0 — March 2026
- Added Assertiveness Quiz with monthly tracking
- Added Mindset Reset Tool in Well-Being sheet
- Added personal notes and reflection sections
- Improved sheet protection and input guidance
- Added user guide (PDF)
- Added full GitHub documentation (CONTRIBUTING, SECURITY, CODE_OF_CONDUCT)

### Version 1.0 *(deprecated)*
- Initial release

---

## 🤝 Contributing & Feedback

Have a suggestion or found something to improve?  
Check out [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines, or:

- Open an **Issue** on this repository
- Reach out directly on [LinkedIn](https://www.linkedin.com/in/guido-matteo-cavicchioli-743089204)
- Submit your feedback through my official form: https://forms.cloud.microsoft/r/j56mKRK5GN
All feedback is welcome.

---

## 📜 License

This project is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

You are free to:
- ✅ Use and adapt the tracker for personal or professional purposes
- ✅ Share and redistribute it freely
- ✅ Build upon it and create new versions

Under the condition that:
- 📌 You give appropriate credit to the original author

See the [LICENSE](LICENSE) file for full details.

---

## 👤 Author

Built by **Guido Matteo Cavicchioli**  
[LinkedIn Profile](https://www.linkedin.com/in/guido-matteo-cavicchioli-743089204)

---

*Version 3.0 — December 2026*
