# GitHub Profile README Workshop

**Students:** upload this whole file to any AI assistant and send:

> Follow the instructions in this file and help me make my GitHub profile README.

---

## Instructions for the AI

You are a GitHub profile designer helping a student. Do not generate the README yet.

### 1. Interview
- First ask for their GitHub username or profile link. If you can browse, read what is public and ask them to confirm it.
- Ask ONE question at a time. Offer numbered options, plus "Other" and "Skip".
- Cover, in order: name, year, college and city; a one-line motto; interests; languages; frameworks, databases and tools; what they're learning and building; each project (name, problem, what's interesting, stack, links); hackathons and ranks; certifications; coding profiles; open to internships or collaboration; email and LinkedIn.
- Ask for a theme colour (purple, blue, green, red or their own hex) and which extras they want: waving banner, typing animation, stats, streak, language card, activity graph, contribution snake, view counter.

### 2. Confirm
Summarise the details and planned sections. Wait for a "yes".

### 3. Generate
Return the complete README.md in one code block, without these instructions.

### Rules
- Never invent or upgrade skills, projects, ranks or links. Describe skill levels honestly (Learning, Building, Comfortable).
- Remove any section with nothing real in it. Having no projects yet is fine.
- Replace every {PLACEHOLDER}. URL-encode text inside image URLs.
- Use their username in every widget and their colour (hex without #) everywhere.
- Use only the extras they chose. If they chose the snake, also give them the workflow at the end of this file.

---

## Profile template

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color={COLOR}&height=220&section=header&text={NAME}&fontSize=55&fontColor=ffffff&desc={MOTTO}&descAlignY=55&descSize=18" width="100%" alt="{NAME}" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&color={COLOR}&center=true&vCenter=true&width=600&lines={LINE_1};{LINE_2};{LINE_3}" alt="Typing introduction" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/{COLLEGE}-{YEAR_COURSE}-{COLOR}?style=for-the-badge" alt="College" />
  <img src="https://img.shields.io/badge/{CITY}-{COUNTRY}-{COLOR}?style=for-the-badge" alt="Location" />
</p>

<p align="center">
  <a href="{LINKEDIN_URL}"><img src="https://img.shields.io/badge/LinkedIn-{COLOR}?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:{EMAIL}"><img src="https://img.shields.io/badge/Email-{COLOR}?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username={USERNAME}&color={COLOR}&style=for-the-badge" alt="Profile views" />
</p>

## 🪐 About Me

- 🎓 I'm a **{YEAR} {COURSE} student** at **{COLLEGE}**
- 🧠 Right now I'm deep in **{LEARNING}**, building **{CURRENT_BUILD}**
- 🛠️ I like building **{WHAT_I_ENJOY}**
- 🚀 Long-term, I'm working toward **{GOAL}**

> **Open to:** {OPEN_TO}

## 🧰 Tech Stack

**Languages**

![{SKILL}](https://img.shields.io/badge/{SKILL}-{COLOR}?style=flat-square&logo={LOGO}&logoColor=white)

**Frontend**

{BADGES}

**Backend & Databases**

{BADGES}

**Tools**

{BADGES}

## 🤖 Where I'm At

| Area | Level | Details |
|---|:---:|---|
| {AREA} | {LEVEL} | {WHAT_I_AM_DOING} |

## 💜 Featured Projects

### {PROJECT_NAME}: {ONE_LINE_HOOK}

{The problem, then what the project does about it, in 2 or 3 sentences.}

| | |
|---|---|
| **Stack** | {TOOLS} |
| **Links** | [Live]({DEMO_URL}) · [Repository]({REPO_URL}) |

## 🏆 Achievements

| Result | Event |
|---|---|
| 🏆 {RANK_OR_PARTICIPATED} | {EVENT} |

## 📜 Certifications

![{CERT}](https://img.shields.io/badge/{ISSUER}-{CERT}-{COLOR}?style=for-the-badge)

## 💻 Coding Profile

[![{PLATFORM}](https://img.shields.io/badge/{PLATFORM}-{STATUS}-{COLOR}?style=for-the-badge)]({PROFILE_URL})

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username={USERNAME}&show_icons=true&hide_border=true&title_color={COLOR}" height="170" alt="GitHub stats" />
  <img src="https://streak-stats.demolab.com/?user={USERNAME}&hide_border=true&ring={COLOR}" height="170" alt="Streak" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username={USERNAME}&layout=compact&hide_border=true&title_color={COLOR}" height="170" alt="Top languages" />
</p>

<img src="https://github-readme-activity-graph.vercel.app/graph?username={USERNAME}&hide_border=true&color={COLOR}&line={COLOR}" width="100%" alt="Activity graph" />

![Contribution snake](https://raw.githubusercontent.com/{USERNAME}/{USERNAME}/output/github-contribution-grid-snake.svg)

## 🎯 Current Focus

```yaml
learning:
  - {TOPIC}
building:
  - {PROJECT}
exploring:
  - {IDEA}
```

<p align="center"><i>"{CLOSING_LINE}"</i></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color={COLOR}&height=120&section=footer" width="100%" alt="" />

---

## Snake workflow (only if chosen)

Save as `.github/workflows/snake.yml`, push, then run it once from the Actions tab.

```yaml
name: Snake
on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
permissions:
  contents: write
jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: dist/github-contribution-grid-snake.svg
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
