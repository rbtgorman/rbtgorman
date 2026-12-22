## Hello, I'm Robert Gorman

I'm an IT professional at Rutgers University with web application development and system administration experience moving into data analytics. My main project is **[Hockey Hacks](https://hockeyhacks.com)**, an NHL stats site I built end to end: the data pipeline, the database, the model and the website. I bridge the gap between hands-on infrastructure (Windows Server, Active Directory) and data analytics, backed by my MS in Business Analytics (FinTech) and my BS coursework at Rutgers.

**[hockeyhacks.com](https://hockeyhacks.com)** · [Portfolio](https://robert-gorman.netlify.app/) · [rbtgorman@gmail.com](mailto:rbtgorman@gmail.com)

---

## 🏒 Featured: Hockey Hacks

**[Live site](https://hockeyhacks.com)** · **[Code](https://github.com/rbtgorman/hockey_hacks)** · *In progress*

An NHL expected-goals (xG) model and stats site, built on every game since 2022-23 from the NHL's public API, with every number explained in plain English.

- **Data pipeline:** 6,000+ games and 500,000+ unblocked shots in PostgreSQL. The refresh checks itself and stops before anything goes live if a game is missing, the goals don't add up to the final score, or a shot gets dropped. Games with empty shift charts get rebuilt from the NHL's HTML reports.
- **The model:** LightGBM on 17 inputs per shot, trained on 2022-23 through 2025-26 and tested on 2026-27, a season it never saw. AUC 0.78.
- **Catching a leak:** 170 shots had the whistle they caused logged as the "play right before" them, and 57% of them were goals, so the model was getting a peek at the answer. I fixed the shot table and retrained.
- **Tested like it matters:** GitHub Actions runs the tests on every push, including leak tests that make sure a later game can't change an earlier rating.
- **On the site:** every team and player with league ranks, period scoring with the luck taken into account, any two teams side by side, and a study of whether linemates score together.
- **Next:** a game simulator. Its settings are locked, and it gets one test after 800 games of this season. Nothing gets published as a projection until it passes.

**Start here:** a [one-page memo](https://hockeyhacks.com/finishers) on ten players scoring way more than their chances are worth: which two I'd pay for, what could go wrong, and how I'll grade it after the season.

**Built with:** Python (pandas, NumPy, LightGBM), PostgreSQL, JavaScript, Netlify, GitHub Actions

---

## Other projects

- **[Active Directory Lab](https://github.com/rbtgorman/active-directory-lab-portfolio):** a home lab with Windows Server, AD and PowerShell scripts that automate the boring stuff (user creation, password resets, health checks).
- **[Salesforce NPSP Fundraising Database](https://github.com/rbtgorman/salesforce-npsp-fundraising-database):** a mock nonprofit database in Salesforce, with $1.35M in mock donations, reports and dashboards. I broke a lot of stuff and documented the fixes.
- **[ENZ Group NJ](https://www.enzgroupnj.com/):** a live business website I built and host on GCP.
- **[ELO Ratings Dashboard](https://github.com/rbtgorman/elo_ratings_tableau):** a Tableau viz of European football stats.

I'm also building home labs and data pipelines to sharpen my skills in automation, cloud architecture and predictive modeling.

## Skills

- **Data & analytics:** SQL (PostgreSQL), Python (LightGBM, pandas, scikit-learn), R, Tableau
- **Sysadmin & cloud:** Windows Server, Active Directory, PowerShell automation, AWS (Certified Cloud Practitioner), GCP, Terraform, Linux, ServiceNow
- **Web development:** React, JavaScript, Node.js, PHP, Netlify
- **DevOps & infrastructure:** Git, GitHub Actions, KVM virtualization, home lab management

## About me

- 🎓 MS in Business Analytics (FinTech), Rutgers University
- ☁️ AWS Certified Cloud Practitioner
- 📍 Philadelphia area
- ⚽ Big sports fan, mainly soccer, football and hockey analytics
- 📫 rbtgorman@gmail.com
