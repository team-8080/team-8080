# 📱 지켜약 애플리케이션 화면 및 작동 방식

---

## 1. 전체 작동 방식 (System Flow)

1. **복약 일정 등록:** 앱에서 약품명, 복용량, 알람 시각, 약통 칸(1~3번)을 등록하면 MySQL(`medicines_settings`)에 저장됩니다.
2. **복약 알림 및 감지:** 설정 시각이 되면 앱 푸시 알림(FCM)과 약통 LED·부저가 동시에 작동합니다. 사용자가 약을 꺼내면 IR 센서가 변화를 감지해 JSON으로 서버에 전송합니다.
3. **실시간 DB 반영 및 통계:** Node.js 서버가 센서 데이터를 `pillbox_status_logs`와 `pillbox_intake_logs`에 기록하고, 앱의 복약 현황 및 주간 달성률 그래프를 갱신합니다.
4. **수동 측정 (`user_check`):** 앱에서 수동 측정을 요청하면 ESP32가 즉시 약통 칸을 스캔해 현재 약 유무를 반환합니다.

---

## 2. 주요 화면 안내

### 👴 어르신(피보호자) 메인 및 복약 확인
| 메인 화면 (오늘의 복약) | 수동 측정 결과 |
| :---: | :---: |
| <img src="./assets/images/senior_main.png" width="280" /> | <img src="./assets/images/manual_check.png" width="280" /> |
| 큰 글씨·카드형 UI로 당일 복약 일정 확인 | 약통 칸별 약 유무 즉시 스캔 및 상태 표시 |

### 👨‍👩‍👧 보호자 모니터링 및 복약 통계
| 보호자 대시보드 | 주간 복약 달성률 통계 |
| :---: | :---: |
| <img src="./assets/images/protector_main.png" width="280" /> | <img src="./assets/images/stats.png" width="280" /> |
| 피보호자 복약 여부·약통 배터리·연결 상태 확인 | 일별·주별 복약 이행률 막대 그래프 시각화 |

### 🤖 AI 약품 검색 및 복약 상담
| AI 약품 식별 및 등록 | AI 복약 상담 챗봇 |
| :---: | :---: |
| <img src="./assets/images/ai_search.png" width="280" /> | <img src="./assets/images/ai_chat.png" width="280" /> |
| 제형·색상·각인 기반 약품 검색 및 일정 등록 | Gemini API 기반 복약 질의응답 및 일자별 요약 |
