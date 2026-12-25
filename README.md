<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=e2f0e8&height=210&section=header&text=benchachourb&fontSize=58&fontColor=14211b&fontAlignY=36&desc=Web%20apps%20and%20Python%20tools&descSize=18&descAlignY=58" width="100%" alt="benchachourb">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2f9e70&center=true&vCenter=true&width=640&lines=Python+%C2%B7+FastAPI+%C2%B7+PostgreSQL;React+%C2%B7+TypeScript+%C2%B7+JavaScript;Private%2C+offline-first+web+apps;Arabic+and+English+interfaces" alt="Python, FastAPI, PostgreSQL, React, TypeScript, JavaScript">

[![Portfolio](https://img.shields.io/badge/Portfolio-0d6847?style=for-the-badge&logo=githubpages&logoColor=white)](https://benchachourb.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-14211b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/benchachourb)

<img src="https://komarev.com/ghpvc/?username=benchachourb&style=flat-square&color=0d6847&label=Profile+views" alt="Profile views">

</div>

---

## About these projects

- **14 projects** in Python, JavaScript and TypeScript, 8 of them ready to try in the browser
- **137 automated tests** across the projects
- Arabic and English interfaces
- Most of the apps have no server, so what you enter stays on your device

---

## Used in these projects

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=py,js,ts,html,css&theme=dark" alt="Python, JavaScript, TypeScript, HTML, CSS">

**Frontend**

<img src="https://skillicons.dev/icons?i=react,vite&theme=dark" alt="React, Vite">

**Backend and databases**

<img src="https://skillicons.dev/icons?i=fastapi,flask,postgres,sqlite&theme=dark" alt="FastAPI, Flask, PostgreSQL, SQLite">

**Delivery and testing**

<img src="https://skillicons.dev/icons?i=docker,githubactions,git&theme=dark" alt="Docker, GitHub Actions, Git">

![Playwright](https://img.shields.io/badge/Playwright-0d6847?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-0d6847?style=flat-square&logo=pytest&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-17368f?style=flat-square&logo=pwa&logoColor=white)

</div>

---

## Projects

<details open>
<summary><b>Mizan</b> · runs a whole shop</summary>
<br>

| | |
|---|---|
| **Stack** | Python, FastAPI, SQLAlchemy, PostgreSQL, React, TypeScript, Docker |
| **Reliability** | 12 simultaneous sales of 5 units: exactly 5 succeed. A lost connection never records a sale twice |
| **Security** | Each shop is isolated from the others. Separate access for cashier, manager and owner |
| **Testing** | 45 server tests and a full browser test, run by GitHub Actions |
| **Impact** | Sales, stock, customer credit, invoices and profit on one screen, in three languages |
| **Repository** | [Demo](https://mizan-phi-two.vercel.app/) · [Code](https://github.com/benchachourb/mizan) |

Many shops keep sales and credit in a notebook. Mizan replaces it. The whole staff works on one database, and barcodes are read with a USB or Bluetooth reader or the phone's camera. *Look around a sample shop* on the first page opens one with made-up data.

</details>

<details>
<summary><b>Milaffi</b> · photos of documents to one PDF under a size limit</summary>
<br>

| | |
|---|---|
| **Stack** | JavaScript, Canvas, a PDF writer made from scratch |
| **Performance** | Searches for the best quality that fits the limit |
| **Security** | Documents never leave the phone. The file does not contain the place or the device |
| **Impact** | For applications and visa files that ask for one small PDF |
| **Repository** | [Open](https://benchachourb.github.io/milaffi/) · [Code](https://github.com/benchachourb/milaffi) |

It finds the sheet in the photo, straightens it with a perspective transform and removes shadows.

</details>

<details>
<summary><b>Raji</b> · turns photos of a lesson into cards and quizzes you review before you forget</summary>
<br>

| | |
|---|---|
| **Stack** | JavaScript, SM-2 spaced repetition, Tesseract and KHATT (WebAssembly), PWA |
| **Scale** | Lessons in Arabic, French and English, and 92 kinds of exercises for first-year computer science |
| **Security** | No account and no server. Photos are read on the phone. Dictation uses the browser's speech service |
| **Impact** | Spreads revision over days and respects the exam date |
| **Repository** | [Open](https://benchachourb.github.io/raji/) · [Code](https://github.com/benchachourb/raji) |

Cards are made with language rules, not AI, and the student checks them before saving. It also makes first-year exercises in computer structure, algorithms, analysis and algebra, with step-by-step solutions.

</details>

<details>
<summary><b>Dala</b> · a queue that shows when someone cheats</summary>
<br>

| | |
|---|---|
| **Stack** | JavaScript, SHA-256 hash chain, QR codes, PWA |
| **Security** | Each person’s seal depends on everything written before them, so a changed order is visible |
| **Performance** | Works offline after the first visit |
| **Impact** | For waiting lists written on paper outside offices |
| **Repository** | [Open](https://benchachourb.github.io/dala/) · [Code](https://github.com/benchachourb/dala) |

If the person holding the list moves a friend to the top, the other phones show the first difference.

</details>

<details>
<summary><b>CodeContext</b> · why a function is written that way, and what breaks if you change it</summary>
<br>

| | |
|---|---|
| **Stack** | JavaScript, Node, Git, VS Code extension API |
| **Performance** | Analyses the 530 files of Zod in about 250 ms, then 20 ms from its cache |
| **Security** | No dependencies, and the code never leaves the computer |
| **Testing** | 19 tests, run by GitHub Actions on Linux and Windows |
| **Repository** | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=benchachourb.codecontext-vscode) · [Code](https://github.com/benchachourb/codecontext) |

It follows one function through Git history and shows the reason for each change, then the files and tests that depend on it.

</details>

<details>
<summary><b>Miraa</b> · finds Arabic bugs on web pages</summary>
<br>

| | |
|---|---|
| **Stack** | JavaScript, Node, Playwright |
| **Impact** | Shows phone numbers drawn backwards, sideways scrolling and wrong direction, with a picture of each |
| **Testing** | Runs in CI and fails the build on errors |
| **Repository** | [Code](https://github.com/benchachourb/miraa) |

It compares where each character is drawn with the order it was written, so it reports what a reader sees.

</details>

<details>
<summary><b>Kashaf</b> · an Arabic search engine from scratch</summary>
<br>

| | |
|---|---|
| **Stack** | Python, BM25, no external library |
| **Impact** | Finds words despite Arabic spelling differences |
| **Repository** | [Code](https://github.com/benchachourb/kashaf) |

It brings letter variants and prefixes to a common form, then ranks the results.

</details>

<div align="center">

[![All projects](https://img.shields.io/badge/See%20all%2014%20projects-0d6847?style=for-the-badge)](https://benchachourb.github.io/#projects)

</div>

---

## GitHub analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=benchachourb&layout=compact&langs_count=6&theme=transparent&hide_border=true&title_color=2f9e70&text_color=808693" height="165" alt="Top languages">
<img src="https://streak-stats.demolab.com?user=benchachourb&hide_border=true&background=00000000&ring=2f9e70&fire=E0A526&currStreakLabel=2f9e70&currStreakNum=2f9e70&sideNums=2f9e70&sideLabels=808693&dates=808693&stroke=2f9e70" height="165" alt="Contribution streak">

<img src="https://raw.githubusercontent.com/benchachourb/benchachourb/output/snake.svg" width="100%" alt="Contribution snake">

</div>

---

<div align="center">

## Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-0d6847?style=for-the-badge&logo=githubpages&logoColor=white)](https://benchachourb.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-14211b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/benchachourb)

<img src="https://capsule-render.vercel.app/api?type=waving&color=e2f0e8&height=120&section=footer" width="100%" alt="">

</div>
