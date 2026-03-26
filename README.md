# PD-SPEC
PD-SPEC

기준 표면 대비 상태 변화를 감지하는 포토다이오드 기반 저비용 표면 판별 시스템.
IR LED와 2개의 포토다이오드를 이용해 반사 신호를 측정하고, 사용자가 저장한 기준값(baseline)과 비교하여 현재 상태를 NORMAL 또는 ALERT로 판정한다.

Overview

PD-SPEC은 고가의 비전 검사 장비를 대체하기보다는, 기준 표면 유지 여부나 상태 변화 발생 여부를 빠르게 확인하기 위한 보조 판별 장치로 설계되었다.
최종 버전에서는 IR LED ON/OFF 차분 측정, PD1/PD2 이중 포토다이오드 차동 보정, 버튼 기반 캘리브레이션, 트리머 기반 허용 오차 조절, OLED/LED/부저 인터페이스를 통합하였다.

Key Features
IR LED ON/OFF 차분 측정을 통한 반사 신호 추출
PD1(측정용), PD2(배경광 보정용) 2채널 포토다이오드 사용
버튼 입력을 통한 기준 표면 캘리브레이션
트리머를 이용한 허용 오차(tolerance) 조절
OLED에 실시간 측정 정보 표시
초록 LED / 빨간 LED / 부저를 통한 상태 알림
Serial Monitor를 통한 디버깅 출력
Hardware
Arduino Nano
IR LED
Photodiode x2
SSD1306 I2C OLED Display
Push Button
Trimmer Potentiometer
Green LED
Red LED
Buzzer
LM358 기반 아날로그 프론트엔드
3D-printed housing
Pin Mapping
Component	Pin
IR LED	D3
Calibration Button	D5
Buzzer	D6
Green LED	D9
Red LED	D10
PD1 (measurement)	A0
PD2 (ambient compensation)	A1
Trimmer	A2
OLED (I2C)	SDA / SCL
Signal Processing

PD-SPEC의 핵심 신호 계산식은 아래와 같다.

signal = (PD1_on - PD1_off) - (PD2_on - PD2_off)

IR LED를 켠 상태와 끈 상태에서 각각 PD1, PD2를 평균 측정한 뒤, 두 채널의 변화량 차이를 이용해 최종 signal을 계산한다. 이 방식은 외부광과 배경광의 영향을 일부 줄이기 위한 구조이다.

State Logic

시스템은 다음 순서로 동작한다.

전원 인가 및 OLED 초기화
IR LED ON/OFF 측정 수행
signal 계산
트리머 입력값을 읽어 tolerance 설정
버튼 입력 시 기준 표면을 10회 측정하여 baseline 저장
diff = signal - baseline 계산
abs(diff) <= tolerance 이면 NORMAL
그 외에는 ALERT 출력
Display / Output
UNCAL

캘리브레이션 전 상태.
OLED에 SIG, TRIM, BTN TO CAL이 표시되며, 사용자는 버튼을 눌러 기준값을 저장해야 한다.

NORMAL

현재 측정값이 기준값과 허용 오차 범위 내에 있는 상태.
초록 LED가 켜지고, OLED에 SIG / BASE / DIFF / TOL / NORMAL이 표시된다.

ALERT

현재 측정값이 기준값에서 허용 범위를 벗어난 상태.
빨간 LED가 켜지고, 부저가 동작하며, OLED에 SIG / BASE / DIFF / TOL / ALERT가 표시된다.

Calibration

캘리브레이션 버튼이 눌리면 현재 기준 표면을 10회 측정한 뒤 평균값을 baseline으로 저장한다.
캘리브레이션 완료 후에는 짧은 부저음과 함께 OLED에 CAL DONE 및 BASE 값이 표시된다.

Tolerance Control

tolerance는 트리머 입력값을 바탕으로 아래와 같이 설정된다.

tolerance = map(trimVal, 0, 1023, 5, 80)

즉, 사용자는 트리머를 돌려 판정 민감도를 직접 조절할 수 있다.

Serial Monitor Example

캘리브레이션 전:

UNCAL SIGNAL=... TRIM=...

캘리브레이션 후:

PD1_on=... PD1_off=... PD2_on=... PD2_off=... SIGNAL=... BASE=... DIFF=... TOL=... STATUS=...

Libraries
Wire.h
Adafruit_GFX.h
Adafruit_SSD1306.h
Development Environment
Language: Arduino C/C++
IDE: Arduino IDE
System: Arduino Nano based embedded system
UI: SSD1306 I2C OLED, LEDs, buzzer, button, trimmer
Mechanical: 3D-printed integrated housing
Project Goal

이 프로젝트의 목표는 절대적인 재질 식별이 아니라, 사용자가 지정한 기준 표면 대비 변화량을 감지하는 실용적인 저비용 보조 판별 장치를 구현하는 것이다.
최종 프로토타입은 회로, 제어 코드, 상태 표시, 기구 설계를 통합한 형태로 제작되었으며, 기준 표면이 있을 때는 NORMAL, 제거되면 ALERT가 출력되는 동작까지 확인되었다.

Future Work
센서 헤드 고정 정밀도 향상
차광 구조 보강
baseline 자동 저장 및 다중 기준값 기능 추가
판정 로직 고도화
데이터 로깅 및 장기 측정 기능 확장

