# Architecture — Smart Kickboard Safety

## 1. 구성 요소

| 모듈 | 역할 |
|---|---|
| FSR402 ×8 | 발판의 위치별 하중 분포 신호 수집 |
| 10kΩ 저항 | 각 FSR 전압 분배 측정 회로 구성 |
| ESP32 | ADC 읽기, UART 송신, LCD 출력 제어 |
| PC Python | 센서 수치 처리, RandomForest 추론, 상태 안정화 |
| I2C LCD | 탑승 상태 및 경고의 로컬 표시 |
| Vonage SMS API | 2인 이상 탑승 상태 경고의 원격 발송 경로 |

## 2. 동작 순서

```mermaid
sequenceDiagram
    participant F as 8 FSR Sensors
    participant E as ESP32
    participant P as Python PC
    participant L as I2C LCD
    participant S as SMS API
    F->>E: 8채널 아날로그 신호
    loop 0.1초 주기
        E->>P: ADC 값 8개 CSV / UART
        P->>P: 필터링 + 모델 추론 + 상태 안정화
        P-->>E: LCD 제어 메시지
        E->>L: 탑승 상태 표시
        opt 2인 이상 지속
            P->>S: 경고 발송 (쿨다운 30초)
        end
    end
```

## 3. 아날로그 측정과 필터링 설계
- 12비트 ADC 값(0~4095)을 이용하여 하중의 상대 분포를 해석
- 다양한 체중·발 위치 때문에 단일 합계 임계치만으로 분류하기 어려움
- 중앙값 필터로 일시적 스파이크를 완화
- Zero-Lock 및 연속 판정으로 상태 전환 흔들림 완화

## 4. 구현 범위의 주의점
현재 실험 구조의 AI 추론은 PC Python에서 실행되었습니다. ESP32의 역할은 센서 읽기와 직렬 통신·로컬 표시이며, 단일 MCU 완전 독립형 시스템은 향후 개선 과제입니다.
