![:8080 Banner](https://capsule-render.vercel.app/api?type=waving&color=timeGradient&height=250&section=header&text=:8080&fontSize=140&fontColor=ffffff)

<div align="center">
  <br>
  <img src="./images/로고.png" alt="로고" width="100" />
  <h1>💊 지켜약 (Smart Pillbox)</h1>
  <p><b>AI 기반 IoT 스마트 약통 연동 맞춤 복약 케어 서비스</b></p>
  <br>
</div>

---

## 📢 1. 프로젝트 개요

**지켜약**은 고령화 시대에 어르신들의 낮은 복약 순응도 문제를 해결하기 위해 개발된 AI·IoT 융합 시니어 케어 플랫폼입니다. 스마트 약통의 적외선(IR) 센서를 통한 자동 복약 감지와 AI 복약 상담, 보호자 원격 모니터링을 하나의 서비스로 통합하였습니다.

### 🚨 기획 배경
- **만성질환 유병률 증가:** 성인 기준 고혈압 30.7%, 당뇨병 14.8% (2024 국민건강통계)
- **복약 미준수의 위험성:** 복약 순응도 저하 관련 연간 사망자 12.5만 명 발생 (CDC)
- **경제적 손실:** 복약 미준수로 인한 의료비 낭비 14.0% (영국)

### 🎯 목표 및 기대효과
- **목표:** 스마트 약통 기반 자동 복약 감지·알림으로 복약 누락을 방지하고, AI 복약 상담 및 보호자 연동 케어 제공
- **기대효과:** 어르신의 복약 순응도 향상과 건강 증진 도모, 보호자의 돌봄 부담 경감

---

## ✨ 2. 핵심 기능

<div align="center">
  <img src="./images/핵심기능.png" alt="지켜약 핵심 기능 구성도" width="800" />
</div>
<br>

지켜약은 계정 역할(`senior` / `protector`)에 따라 **어르신**과 **보호자**의 화면을 분리하여 맞춤형 UI를 제공합니다.

### 👨‍👩‍👧‍👦 사용자별 맞춤 기능
- **어르신 (피보호자):** 큰 글씨와 직관적 레이아웃 기반 당일 복약 일정 확인, 복약 알람 수신, 약통 수동 측정 요청, AI 복약·건강 상담 및 상담 요약 조회
- **보호자:** 약품 등록·검색·삭제, 피보호자 연동 관리, 실시간 복약 이행 여부 및 주간 복약 달성률 통계 확인, 약통 기기 연결 상태·배터리 잔량 모니터링

### 🚀 특화 기술 및 구현 기능
- **📡 스마트 약통 실시간 감지 및 연동:** ESP32와 IR 센서로 약품 인출 여부를 자동 판별(`alarm`) 및 수동 측정(`user_check`)하여 DB에 실시간 반영
- **📊 복약 기록 및 통계 시각화:** 일별·주별 복약 이력을 집계해 달성률 막대 그래프와 미복약 이력 제공
- **🔍 AI 기반 약품 식별 및 등록:** Gemini API와 의약품 마스터 DB를 활용해 제형·색상·각인 기반 약품 검색 및 복약 일정 자동 등록
- **💬 AI 복약 상담 (Chatbot):** Gemini API 기반 맞춤형 복약 질의응답 및 일자별 핵심 상담 내용 자동 요약

---

## 💡 3. 경쟁 서비스 분석

기존 수동 입력 중심 복약 알림 앱의 한계를 극복하고, 센서 자동 인식과 AI 기반 맞춤 관리를 제공합니다.

| 비교 항목 | 기존 시스템 (복약복약, 건강안전 보이스케어) | **지켜약** |
| :--- | :--- | :--- |
| **복약 확인** | 수동 입력 | **IR 센서 자동 인식 및 수동 측정** |
| **알림 방식** | 단순 앱 알림 | **약통 LED·부저 + 앱 푸시(FCM) 연동** |
| **데이터 활용** | 단순 기록 중심 | **주간 달성률 통계 및 패턴 관리** |
| **편의성** | 낮음 | **AI 약품 검색·상담 자동화 (높음)** |
| **보호자 기능** | 제한적 | **실시간 복약·기기 상태 원격 모니터링** |
| **접근성** | 낮음 | **역할별 맞춤 UI 및 웹·모바일 지원** |

---

## 🛠 4. 시스템 아키텍처 및 DB 설계 (Architecture & ERD)

### 시스템 구성도
<div align="center">
  <img src="./images/기술스택.png" alt="시스템 구성도" width="800" />
</div>
<br>

- **Frontend (App & Web):** React Native (Expo), TypeScript, Axios
- **Backend & Server:** Node.js, Express, SerialPort (`ReadlineParser`)
- **Database (Hybrid):**
  - **MySQL (`SmartPillbox`):** 사용자, 보호자 관계, 복약 일정, 기기 상태, 센서/복약 로그, AI 상담 및 의약품 사전 등 10개 정규화 테이블 관리
  - **Firebase:** 사용자 인증(Authentication, `uid` 발급) 및 푸시 알림(FCM) 토큰 관리
- **AI:** Google Gemini API
- **Hardware (IoT):** ESP32, IR(적외선) 센서, LED, 부저, USB Serial(UART 115,200 bps) + JSON 통신

- [**하드웨어 설계 및 모듈 명세서**](./hardware/README.md)
- [**애플리케이션 화면 및 작동 방식 안내**](https://github.com/team-8080/team-8080/blob/App/README.md)

### 데이터베이스 ERD
<div align="center">
  <br>
  <img src="./images/ERD.png" alt="데이터베이스 ERD" width="800" />
</div>

---

## 🚀 5. 향후 고도화 계획

현재 구현된 프로토타입을 기반으로 서비스 완성도를 높이기 위한 향후 확장 방향입니다.

| 파트 | 세부 고도화 목표 |
| :--- | :--- |
| **🤖 AI 파트** | 공공데이터포털(e약은요) API 연동 및 알약 이미지 인식 정밀도 고도화 |
| **🔌 임베디드** | USB Serial 유선 통신에서 Wi-Fi / MQTT 기반 완전 무선 통신으로 전환 및 저전력 최적화 |
| **📱 앱 · 서버** | 클라우드 서버 상시 배포(AWS EC2/RDS), 다중 약통 기기 지원 및 TTS 음성 안내 확장 |

---

## 👥 6. 팀원 소개 (Team :8080)

<div align="center">
  <img src="./images/팀원.png" alt="팀원 소개" width="800" />
</div>
<br>

## 📁 7. 프로젝트 산출물 및 시연 영상

- [**프로젝트 최종 발표 PPT**](./ppt/지켜약%20최종발표.pptx)
- [**프로젝트 논문 (PDF 보기)**](./ppt/지켜약%20졸업논문.pdf)
- [**시연 동영상 (YouTube)**](https://youtu.be/w1iBMLeKnaQ?si=B0nbrV7Usq3Wi1FR)
