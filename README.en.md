<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:06B6D4&height=200&section=header&text=Sehan%20Kim&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Developer%20%C2%B7%20React%20%2F%20React%20Native%20%2F%20Node.js&descAlignY=58&descSize=18" width="100%" />

<a href="https://hansekim.github.io/"><img src="https://img.shields.io/badge/Portfolio-4F46E5?style=flat-square&logo=githubpages&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/sehan-kim-9b97b5387/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="mailto:kimbird2002@naver.com"><img src="https://img.shields.io/badge/Email-03C75A?style=flat-square&logo=naver&logoColor=white" /></a>
<a href="https://solved.ac/sehankim/"><img src="https://img.shields.io/badge/solved.ac-17CE3A?style=flat-square&logoColor=white" /></a>

[🇰🇷 한국어](https://github.com/HanseKim/HanseKim) · **🇺🇸 English**

</div>

<br />

## 👋 About Me

> **A frontend developer who takes products all the way — from idea to launch to running them with real users.**

- ⚛️ I build mainly with **React (web) and React Native (mobile)**, and go into **backend and AI pipelines** myself when a product needs it.
- 🗂️ I care about *structure that stays easy to change*: **Feature-Sliced Design, React Query caching rules, and a single shared API client**.
- 🚀 I shipped a solo app to the **App Store and Google Play**, and keep improving it by tracing drop-offs in GA funnels.

<br />

## 🏆 Awards

| Year | Award |
| :--: | :-- |
| 2026 | 🥇 **Grand Prize, 7th Busan·Ulsan·Gyeongnam ICT Startup Idea Competition** (ScanOps) |
| 2026 | 🥇 **Grand Prize, Geumjeong YouthCon** (ScanOps) |
| 2025 | 🏅 Excellence Award, Kakao Tech Campus (UniSchedule) |
| 2025 | 🏅 Excellence Award, PNU CSE Startup Camp (MoiGO) |
| 2025 | 🥉 3rd Place, PNU CSE Tech Week Hackathon |
| 2025 | 🎖️ D-Live S-Dreamers, 7th cohort |
| 2024 | 🥉 3rd Place, PNU CSE Ideathon |

<br />

## 💼 Featured Projects

### 🔒 ScanOps — AI Security Vulnerability Scanner (SaaS)
> **"Open a pull request, and AI finds the security holes for you."**

`2026.03 ~` · Capstone project · Team of 3 · **Frontend + AI model pipeline**

<p>
<img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/QLoRA-Qwen2.5--Coder-7C3AED?style=flat-square" />
</p>

- **DAST + SAST in one pipeline** — OWASP ZAP dynamic scanning combined with a security fine-tuned LLM and taint-graph analysis
- **GitHub App** — once installed on a repo, every PR is checked for XSS, injection, SSRF and more, with **review comments posted on the exact lines**
- **Dashboard** — automatic CVE/CWE mapping, CVSS scores and fix guides; scan history, reports and subscriptions
- Built on **Feature-Sliced Design** from day one, splitting screens, API and state by domain
- To prevent train/test leakage, excluded OWASP data from training and **re-evaluated zero-shot on CVEfixes (real 2024 CVEs)**

🔗 [Demo](https://scanops-frontend.vercel.app/) · [GitHub App](https://github.com/apps/scanops-security-scanner)

<br />

### 🐾 MILO — A Map Diary for Your Walks and Days
> **"What if your diary unfolded like a map?"**

`2026.07 ~` · Solo project · **Planning / design / development / launch / operations** · Live on iOS & Android, 300+ downloads

<p>
<img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Expo_SDK_57-000020?style=flat-square&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Mapbox-000000?style=flat-square&logo=mapbox&logoColor=white" />
<img src="https://img.shields.io/badge/Zustand-433E38?style=flat-square" />
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" />
<img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
</p>

- Photos, places and entries become **pins on a Mapbox globe** — browse by month, year or date range on the map or as a list, with pin clustering
- **Friend maps, shared diaries, place recommendations and bookmarks**, plus **MILO, a companion character** that reacts to your step count, with a WebView-based wardrobe
- **Private by design** — entries and photos are encrypted on device, with SecureStore and an account key backup for restoring on a new phone
- **Built to run for free** — Firebase security rules and atomic writes instead of paid Cloud Functions; overseas place search relayed through Cloudflare Workers
- Used a **GA funnel (home → write → save)** to find where users dropped off, then added drag-to-reorder photos and place search that moves the pin
- Release checks that **scan the full IPA/AAB for leaked secrets** and block emulator settings from production builds

🔗 [Landing](https://walkwithmilo.vercel.app/)

<br />

### 🧡 reALview — WebView Frontend for Apps in Toss

`2026.01 ~ 2026.02` · Internship at D-Live · **Owned the WebView layer**

<p>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/React_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" />
<img src="https://img.shields.io/badge/Zustand-433E38?style=flat-square" />
<img src="https://img.shields.io/badge/Flutter_Bridge-02569B?style=flat-square&logo=flutter&logoColor=white" />
</p>

- **Rebuilt the Flutter app's screens in React WebView** (feed, lists, store and review details, profiles) so UI experiments could ship faster
- Introduced **Feature-Sliced Design**; infinite scroll with `useInfiniteQuery` and pull-to-refresh
- **Designed and documented React Query key and invalidation rules** — which queries refresh after bookmarking, posting a review or switching accounts
- Implemented **Flutter ↔ WebView bridge (AppBridge)** event handlers and wrote the handover docs

🔗 [App Store](https://apps.apple.com/kr/app/realview-pnu/id6738042359)

<br />

### 🚌 Eum — Admin Web for Shuttle Operations & Bookings

`2025.09 ~ 2025.12` · D-Live Inc. · **Refactoring a live service**

<p>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/SCSS-CC6699?style=flat-square&logo=sass&logoColor=white" />
<img src="https://img.shields.io/badge/Zustand-433E38?style=flat-square" />
</p>

- **Merged scattered API calls into one apiClient** — consistent error handling, automatic auth headers, and a re-login flow when sessions expire
- Added **web FCM toast notifications**, Lottie loading animations and **responsive tables**
- Split 1,000+ line files by screen and domain — the experience that led me to **adopt FSD** in later projects

<br />

## 🗂️ Other Projects

| Project | Description | Period | Stack |
| :-- | :-- | :--: | :-- |
| 📅 **UniSchedule** | Schedule coordination for student team projects (Everytime & Google Calendar sync, auto-suggests common free time) · 🏅 Kakao Tech Campus award | 2025.09 ~ 11 | React · TS · React Query |
| 🎯 **OPS-MVP** | Admin pages for the department's project/competition management system · optimistic updates, query caching · [Link](https://opus.pusan.ac.kr/) | Summer 2025 | React · Zustand · React Query |
| 🏟️ **MoiGO** | Meetup platform for watching sports together (create a meetup → book a venue → live chat) · 🏅 Startup Camp award | 2025.06 ~ 08 | React Native Expo · Express |
| 🏀 **StreetBall** | Pickup basketball game matching site (database course project) | 2025.11 | React · Spring · MySQL |
| 💕 **Your Day** | Couple diary app with emoji-based mood tracking · JWT auth, shipped via TestFlight | 2025.01 ~ 02 | React Native · Express · MySQL |

<br />

## 🛠️ Tech Stack

<div align="center">

**Frontend**<br />
<img src="https://skillicons.dev/icons?i=react,ts,js,vite,tailwind,html,css,sass&theme=dark" />

**Mobile**<br />
<img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/Mapbox-000000?style=for-the-badge&logo=mapbox&logoColor=white" />

**State & Data**<br />
<img src="https://img.shields.io/badge/Zustand-433E38?style=for-the-badge" />
<img src="https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" />

**Backend & AI**<br />
<img src="https://skillicons.dev/icons?i=nodejs,express,firebase,mysql,python,fastapi,pytorch,cpp&theme=dark" />

**Tools & Infra**<br />
<img src="https://skillicons.dev/icons?i=git,github,docker,aws,vercel,cloudflare,figma&theme=dark" />

</div>

<br />

## 🎯 How I Work

- **User first** — I build finished products people actually use, not just demos.
- **Structure first** — I design folder structure, API layers and caching rules so features stay easy to change.
- **Evidence-driven** — I find problems through metrics and user feedback, reproduce them, then fix and verify.
- **Team-minded** — Code reviews, PR/issue templates and handover docs keep everyone on the same page.

<br />

## 📊 GitHub & Algorithm

<div align="center">

<img src="https://streak-stats.demolab.com/?user=HanseKim&theme=tokyonight&hide_border=true" />

<a href="https://solved.ac/sehankim/"><img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=sehankim" /></a>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,100:4F46E5&height=120&section=footer" width="100%" />
