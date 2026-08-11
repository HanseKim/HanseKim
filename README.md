# 김세한 | Frontend Developer 🚀

## 🚀 About Me
프론트엔드 중심으로 성장하고 있는 개발자입니다.  
React 웹과 React Native 모바일 앱을 기반으로, 사용자가 실제로 사용할 수 있는 서비스를 만드는 것을 좋아합니다.  
필요에 따라 백엔드·AI 모델 파이프라인까지 직접 구현하며, end-to-end 플로우를 이해하려고 노력합니다.

## 💼 주요 프로젝트

### 🔒 ScanOps - AI 보안 취약점 진단 SaaS
> **"PR만 올리면 자동으로 보안 취약점을 잡아주는 AI 보안 진단 서비스"**

**기간**: 2026.03 ~ 진행중 (졸업과제, 3인 팀)  
**역할**: 프론트엔드 개발 + AI 모델 파이프라인  
**기술스택**: React 19, TypeScript, Vite, Tailwind CSS v4, React Router v7, Recharts (FSD) / Python, FastAPI, PyTorch, PEFT(QLoRA), Qwen2.5-Coder

- 소스코드·웹사이트를 입력받아 **OWASP ZAP 동적 스캔(DAST)** 과 **보안 특화 파인튜닝 LLM + taint 그래프 분석(SAST)** 으로 취약점을 탐지
- **GitHub App**을 레포에 설치하면 PR마다 XSS·인젝션·SSRF 등을 분석해 **해당 코드 줄에 한국어 리뷰 댓글** 자동 작성
- CVE/CWE 매핑·CVSS 점수·수정 가이드 자동 생성, 스캔 기록·리포트·구독을 관리하는 **대시보드** 구현
- **FSD 아키텍처**를 처음부터 적용해 도메인 단위로 화면·API·상태를 분리
- 데이터 누수(학습/평가 중복) 차단을 위해 OWASP를 학습에서 배제하고 **CVEfixes(실제 2024 CVE)로 zero-shot 재평가**
- Demo : [ScanOps](https://scanops-frontend.vercel.app/) | GitHub App : [scanops-security-scanner](https://github.com/apps/scanops-security-scanner)

### 📍 발자취(FootPrint) - 지도 위에 남기는 여행 일기 앱
> **"내가 쓴 일기가 지도처럼 펼쳐져 있다면 어떨까?"**

**기간**: 2026.07 ~ 진행중 (개인 프로젝트, App Store 출시 준비 중)  
**역할**: 기획 / 디자인 / 개발 / 배포 전담  
**기술스택**: React Native 0.85, Expo SDK 56, TypeScript(strict), @rnmapbox/maps, Reanimated 4, Zustand, Firebase, Cloudinary

- 사진·위치·일기·이동 경로를 남기면 **Mapbox 지구본 위에 핀으로 쌓이고**, 핀을 누르면 그 자리에서 **편지처럼 자라나는 상세 화면**이 열리는 여행 일기 앱
- 월·연·기간 토글, 색상 필터, 여행 경로 선, 지도 테마 4종, **핀 클러스터링**(탭 시 `getClusterExpansionZoom`으로 펼침)
- 사진 다중 선택(드래그 정렬) → 장소 검색 → 본문 작성 → **미니맵 핀 드롭**까지 이어지는 작성 플로우
- Landing : [FootPrint](https://footprint-amber.vercel.app/)

### 🧡 리얼뷰(WebView) – 앱인토스용 웹뷰 프론트엔드
**기간**: 2026.01 ~ 2026.02 (디라이브 현장실습)  
**역할**: 프론트엔드 개발 (WebView)  
**기술스택**: React, TypeScript, Vite, React Query, Zustand

- 기존 앱 화면을 **React WebView**로 재구현해, A/B 테스트와 UI 실험을 빠르게 할 수 있는 레이어 구축
- 리스트·피드·프로필·가게 상세·리뷰 상세 등 **데이터가 자주 바뀌는 화면을 WebView로 분리**
- Flutter–WebView 브릿지(AppBridge)와 React Query 캐시 전략 설계 및 문서화
- AppStore : [reALview PNU](https://apps.apple.com/kr/app/realview-pnu/id6738042359)


### 🚌 이음 - 운행/예약 관리 관리자 웹 (디라이브 주식회사)
**기간**: 2025.09 ~ 2025.12  
**역할**: 프론트엔드 개발 (기존 서비스 리팩토링)  
**기술스택**: React(Vite, TypeScript), SCSS, Zustand  

- 기존 이음 관리자 웹의 **React 코드 리팩토링** 담당  
- 흩어져 있던 **API 호출 로직을 단일 apiClient로 통합**하여
  - 에러 처리 방식 일원화, 인증 헤더 자동 주입
  - 인증 만료 시 자동 로그아웃·재로그인 유도 UX 구현
  - 추후 API 변경 시 수정 범위 최소화
- **웹 FCM 알림 토스트 메시지** 노출 기능 구현
- 로딩 상황에서 **Lottie(JSON) 기반 로딩 애니메이션** 적용
- 큰 단일 파일(1000+ 라인)을 화면/도메인 기준으로 컴포넌트 분리, 테이블 **반응형 UI** 개선
- 기존 코드·폴더 구조를 분석하며, 이후 프로젝트에서는 **FSD 아키텍처**를 도입해야겠다고 느낀 경험  
- 참고 문서: [이음 관리자 가이드](https://www.notion.so/292fe481488080268f6def9a839020a9?pvs=21)

### 🎯 OPS-MVP - 학교 성과관리시스템
**기간**: 2025 여름방학  
**역할**: 프론트엔드 개발  
**기술스택**: React, Zustand, React-Query

- 학교 성과관리를 위한 **관리자 페이지** 개발
- **Zustand**와 **React-Query** 첫 도입 프로젝트
- 상태 관리 및 서버 상태 동기화 학습
- URL : [SW성과관리시스템](https://opus.pusan.ac.kr/)

### 🏟️ MoiGO - 스포츠 관람 모임 플랫폼
> **"3일 걸릴 모임 준비, 단 3분만에"**

**기간**: 2025.06 ~ 2025.08  
**역할**: 기획 / 프론트엔드 개발  
**기술스택**: React Native Expo, Node.js, Express

- 스포츠 관람을 위한 **올인원 플랫폼** (모임 생성 → 장소 예약 → 결제 → 채팅)
- **에스크로 결제 시스템**으로 노쇼 방지 및 안전한 거래 (사업자 등록증 필요)
- **실시간 채팅** 및 **위치 기반** 매장 검색 기능
- 부산 지역 상권 활성화를 위한 **지역 상생 모델**

### 💕 너의 하루는 - 커플 다이어리 앱
> **감성적인 커플 전용 다이어리**

**기간**: 2025.01.13 ~ 2025.02.24  
**역할**: 프론트엔드 & 백엔드 개발 (2인 팀)  
**기술스택**: React Native, Node.js, Express, MySQL

- **감정 이모지** 기반 월별 감정 분석 기능
- 커플 연결, D-Day 계산, 달력 기반 일기 관리
- **JWT 인증** 및 **API 모듈화**(apiClient)로 확장 가능한 구조
- **Xcode TestFlight 배포** 경험 (빌드부터 배포까지 전과정)
- 핑크톤의 감성적 UI/UX (Figma 디자인 직접 구현)

## 💪 Skills

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

### State & Data
![Zustand](https://img.shields.io/badge/Zustand-433E38?style=for-the-badge)
![React Query](https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)

### Backend
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)

### Languages & AI
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

### Tools & Others
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

## 🎯 Development Philosophy
- **사용자 중심**: 실제로 사용할 수 있는 완성된 서비스 개발
- **지속적 학습**: 새로운 기술 스택 적극 도입 및 학습
- **문제 해결**: 실생활의 불편함을 기술로 해결하는 서비스 기획
- **팀워크**: 효과적인 협업과 커뮤니케이션

### 백준
[![Solved.ac Profile](http://mazassumnida.wtf/api/v2/generate_badge?boj=sehankim)](https://solved.ac/sehankim/)

## 📊 GitHub Activity
![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=HanseKim&theme=dark)

## 📫 Contact
- 📧 Email: [kimbird2002@naver.com]
- 💼 LinkedIn: [[Sehan Kim](https://www.linkedin.com/in/sehan-kim-9b97b5387/)]
- 🌐 Portfolio: [https://hansekim.github.io/]
