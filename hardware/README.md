# 🛠️ Smart Pillbox Hardware Specification

스마트 약통 하드웨어의 모듈 구성, 외관 설계, 전체 회로도, 핀 매핑 및 펌웨어 통신 사양입니다. 본 기기는 **Seeed XIAO ESP32C3**를 메인 컨트롤러로 사용하여 3칸 약통의 복약 감지(IR 센서), 시각·청각 알림(3색 LED, 피에조 부저), 물리 버튼 제어 및 USB Serial 기반 JSON 양방향 통신을 수행합니다.

---

## 1. 하드웨어 구성도 및 외관 설계

### 1.1 하드웨어 모듈 구성도
<div align="center">
  <img src="../images/hardware_diagram.png" alt="하드웨어 구성도" width="600" />
</div>

### 1.2 외관 설계 및 실제 프로토타입
| 외관 및 내부 구조 설계도 (150 × 95 × 65 mm) | 실제 프로토타입 회로 구성 |
| :---: | :---: |
| <img src="../images/hardware_blueprint.jpg" alt="하드웨어 설계도" width="450" /> | <img src="../images/hardware_prototype.jpg" alt="실제 회로 사진" width="450" /> |

- **케이스 규격:** 가로 150 mm × 세로 95 mm × 높이 65 mm (상단 20° 경사, 3칸 개별 슬롯)
- **내부 배치:** 45 × 35 × 8.5 mm 브레드보드, Seeed XIAO ESP32C3, 슬롯별 QRE1113 IR 센서 3개, 피에조 부저, Li-Po 배터리 및 전면 버튼 누름봉 구조

---

## 2. 주요 부품 명세 (BOM)

| 부품명 | 수량 | 역할 및 기능 |
| :--- | :---: | :--- |
| **Seeed XIAO ESP32C3** | 1 | 메인 MCU (USB Serial 115,200 bps 통신, 센서·알림·일정 제어) |
| **QRE1113 적외선 반사 센서** | 3 | 약통 1~3번 칸 하부에서 반사광 20회 평균 측정 및 약 유무 판별 |
| **LED 모듈 (Green / Yellow / Red)** | 각 1 | 배터리 잔량 상태 표시(정상/주의/충전필요) 및 복약 알림 점멸 (100~220Ω 직렬 저항 연결) |
| **피에조 부저 (Piezo Buzzer)** | 1 | 전원 ON/OFF 효과음 및 복약 시각 도래 시 알람음 출력 |
| **택트 스위치 (전면 버튼)** | 1 | 전원 제어(짧게 누름 ON / 3초 길게 누름 OFF) 및 수동 측정(더블클릭) |
| **Li-Po 배터리 (3.7V 200mAh)** | 1 | 기기 구동용 전원 공급 |

---

## 3. 전체 회로도 및 핀 매핑 (Seeed XIAO ESP32C3)

<div align="center">
  <img src="../images/hardware_circuit.png" alt="전체 회로도" width="750" />
</div>
<br>

| 핀 번호 (펌웨어 기준) | 연결 부품 | 입출력 | 비고 |
| :---: | :--- | :---: | :--- |
| `D0` (`A0`) | QRE1113 센서 (1번 칸) | `INPUT` | 아날로그 반사값 측정 (`SENSOR_1_PIN`) |
| `D2` (`A2`) | QRE1113 센서 (2번 칸) | `INPUT` | 아날로그 반사값 측정 (`SENSOR_2_PIN`) |
| `D1` (`A1`) | QRE1113 센서 (3번 칸) | `INPUT` | 아날로그 반사값 측정 (`SENSOR_3_PIN`) |
| `D9` | 녹색 LED (`LED_GREEN`) | `OUTPUT` | 배터리 80% 이상(정상) / 알람 점멸 |
| `D8` | 노란색 LED (`LED_YELLOW`) | `OUTPUT` | 배터리 40~79%(주의) / 알람 점멸 |
| `D7` | 빨간색 LED (`LED_RED`) | `OUTPUT` | 배터리 40% 미만(충전필요) / 알람 점멸 |
| `D5` | 피에조 부저 (`BUZZER_PIN`) | `OUTPUT` | 전원음 및 복약 알람음 (`2000Hz`) |
| `D6` | 물리 버튼 (`BUTTON_PIN`) | `INPUT_PULLUP` | 대각선 연결, 전원 ON/OFF 및 수동 측정 |

---

## 4. 핵심 동작 로직

- **물리 버튼 제어**
  - **전원 OFF 상태:** 짧게 누르면 전원 ON (재부팅 없이 상태 유지)
  - **전원 ON 상태:** 3초 이상 길게 누르면 전원 OFF / 0.6초 이내 **더블클릭** 시 수동 측정(`user_check`) 실행
- **복약 알림 및 센서 판별**
  - 설정된 알람 시각 도래 시 **20초간** 3색 LED 점멸 및 부저 울림
  - 알림 시작 **10초 후** 해당 칸의 QRE1113 센서를 20회 샘플링(20ms 간격)하여 평균값(`sensorAverage`) 산출
  - 임계값(`3500`) 미만이면 약 있음(`medicineDetected: true` → 백엔드에서 `not_taken` 처리), 이상이면 약 없음(`false` → `taken` 처리)

---

## 5. 서버 통신 사양 (USB Serial & JSON Lines)

- **통신 설정:** USB Serial `115,200 bps`, `ArduinoJson v6`, 개행 문자(`\n`) 기준 1줄 1JSON 처리
- **수신 명령 (`Server → ESP32`):** `set_time`(시간 동기화), `set_battery`(배터리 테스트), `clear_schedule`(일정 초기화), `device_status`(상태 조회), `measure`(웹 수동 측정), 복약 일정 등록 JSON(`scheduleId`, `pillboxNumber`, `alarmTime`)
- **송신 데이터 (`ESP32 → Server`):** 측정 결과(`alarm` / `user_check`), 기기 상태, 에러 응답(`power_off`, `busy` 등)

```json
{
  "deviceUid": "ESP32_001",
  "scheduleId": 1,
  "pillboxNumber": 1,
  "power": true,
  "mode": "alarm",
  "batteryPercent": 82,
  "connected": true,
  "sensorAverage": 3200,
  "medicineDetected": true
}
