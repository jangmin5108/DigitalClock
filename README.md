# ESP8266 디지털 시계 제작 프로젝트

## 1. 프로젝트 소개

ESP8266을 활용하여 현재 시각과 온도·습도를 LCD에 표시하고, 웹페이지에서 시계를 설정하거나 알람을 관리할 수 있는 디지털 시계를 제작하였다. 브레드보드에서 작동을 확인한 뒤 만능기판에 납땜하여 조립하였다.


### 🌐 [디지털 시계 웹사이트 바로가기](http://10.74.252.158) — `http://10.74.252.158`

### 🎬 [디지털 시계 작동 영상 바로 보기 (YouTube)](https://youtube.com/shorts/wcaTbnNUnjc?si=ewaY7mmFCD6jJJ9U) — `https://youtube.com/shorts/wcaTbnNUnjc?si=ewaY7mmFCD6jJJ9U`

> **웹사이트 안내:** ESP8266 전원이 켜져 있고, 접속 기기가 학교 네트워크 `403CLASS`에 접근할 수 있어야 한다. 네트워크 환경에 따라 접속이 제한되거나 IP 주소가 바뀔 수 있다.

## 2. 사용 부품 및 개발 환경

- ESP8266(NodeMCU) 개발 보드
- 16×2 I2C LCD(주소 `0x27`)
- DHT11 온습도 센서
- 부저, 브레드보드, 점퍼선 및 만능기판
- Visual Studio Code, PlatformIO, Arduino 프레임워크(C++)

## 3. 주요 기능

| 구분 | 구현 내용 |
|---|---|
| LCD | 시·분·초 및 온도·습도 표시 |
| 웹페이지 | 현재 시각과 온습도 확인 |
| 시간 설정 | 접속한 휴대폰 또는 컴퓨터의 시간으로 시계 맞추기 |
| 화면 테마 | 다크 모드 / 화이트 모드 전환 |
| 알람 | 여러 개 추가, 개별 ON/OFF, 삭제 (현재 코드 기준 최대 30개) |
| 부저 | 웹페이지 테스트 버튼으로 소리 확인, 알람 시각에 알림 |
| 설정 저장 | 등록된 알람을 EEPROM에 저장 |

## 4. 프로그램 구성 및 주요 코드

전체 실행 코드는 GitHub 저장소의 [`src/main.cpp`](src/main.cpp)에, 라이브러리 설정은 [`platformio.ini`](platformio.ini)에 있다. 아래는 핵심 부분을 발췌한 코드이다.

### 센서 및 화면 설정

```cpp
#define DHTPIN D6
#define DHTTYPE DHT11
#define BUZZER_PIN D5

LiquidCrystal_I2C lcd(0x27, 16, 2);
DHT dht(DHTPIN, DHTTYPE);
ESP8266WebServer server(80);
```

### 학교 Wi-Fi 연결

```cpp
// 학교 Wi-Fi의 비밀번호는 공개 저장소에 올리지 않음
WiFi.mode(WIFI_STA);
WiFi.begin(WIFI_NAME, WIFI_PASSWORD);
```

### 웹페이지의 주요 기능

```cpp
server.on("/", []() {
  server.send_P(200, "text/html; charset=utf-8", WEB_PAGE);
});
server.on("/status", sendStatus);
server.on("/add", addAlarm);
server.on("/toggle", toggleAlarm);
server.on("/delete", deleteAlarm);
server.on("/settime", setClockTime);
server.on("/format", changeTimeFormat);
server.on("/buzz", buzzerTest);
```

### 부저 출력 예시

```cpp
// 웹페이지의 테스트 버튼 요청을 받으면 소리를 재생
void buzzerTest() {
  tone(BUZZER_PIN, 1000, 300);
  server.send(200, "text/plain", "OK");
}
```

> 참고: 공개 GitHub 저장소에 올리기 전에 `main.cpp` 안의 학교 Wi-Fi 비밀번호를 삭제하거나 예시 문자열로 교체해야 한다. 실제 설정값이 담긴 파일을 그대로 공개하지 않는다.

## 5. 제작 및 테스트 과정

1. ESP8266, LCD, DHT11을 브레드보드에 연결하고 기본 프로그램을 업로드하였다.
2. LCD의 I2C 주소 `0x27`을 확인하고 시간 및 온습도 표시 기능을 구현하였다.
3. 학교 Wi-Fi에 연결하여 ESP8266이 제공하는 웹페이지를 컴퓨터에서 열었다.
4. 웹페이지에 다크/화이트 모드와 여러 알람 추가·삭제 및 개별 ON/OFF 기능을 적용하였다.
5. 부저 테스트 버튼으로 소리가 출력되는 것을 확인하였다.
6. 부품을 만능기판에 옮겨 납땜하였다. **납땜 후 전체 기능 재검사 결과는 최종 확인 후 기록할 예정이다.**

## 6. 작동 영상

LCD 표시, 웹페이지 제어, 알람 관리 및 부저 동작을 보여 주는 시연 영상이다.

**[유튜브 작동 영상 보기](https://youtube.com/shorts/wcaTbnNUnjc?si=ewaY7mmFCD6jJJ9U)** — `https://youtube.com/shorts/wcaTbnNUnjc?si=ewaY7mmFCD6jJJ9U`

> 영상은 유튜브에 일부 공개로 업로드한 링크를 첨부하였다.
