# Weather Status Widget for Windows
Windows 11 x64 작업표시줄 옆에 기온과 예보를 표시하는 개인용 위젯입니다. **무료 비상업용**입니다.

**[정식판 v0.1.0 다운로드](https://github.com/p4147691/weather-status-widget/releases/tag/v0.1.0)**

## 실제 위젯 화면

![날씨 위젯의 도시 선택과 7일 예보](docs/weather-widget-weekly-seoul-sample.png)

배포판과 같은 위젯 화면입니다. 서울 예시 데이터를 사용했으며 실시간 예보가 아닙니다.

## 사용 방법

1. ZIP을 풀고 WeatherStatusWidget.exe를 실행하세요. 별도 설치나 관리자 권한은 필요하지 않습니다.
2. 기온 줄을 누르면 7일 예보가 열리고, 날짜를 누르면 시간별 예보가 나옵니다.
3. 상세 창 위에서 마우스 뒤로 버튼은 상세 → 목록 → 닫기, 앞으로 버튼은 최근 날짜(없으면 오늘)를 엽니다.
4. 기온 줄을 우클릭하고 **종료**를 누르세요. 자동 시작은 등록하지 않습니다. 설정과 소량의 진단 로그는 %LOCALAPPDATA%\WeatherStatusWidget에 저장합니다.

예보 데이터: [Open-Meteo](https://open-meteo.com/en/license), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 기온과 강수확률을 읽기 쉽게 반올림하여 표시합니다. 무료 API는 [비상업적 용도](https://open-meteo.com/en/terms)로 제한됩니다. 앱은 예보를 요청할 때 선택 도시의 좌표를 Open-Meteo에 전송합니다. 계정·광고·분석 추적은 없습니다.

실행 파일은 서명하지 않았습니다. Windows가 경고하면 배포 페이지의 SHA-256을 확인하세요. 보안 경고를 우회해야 하는 환경에는 설치를 권장하지 않습니다. Windows에서 일반 최대화 시 표시, 영상 전체화면에서 숨김, 전체화면 종료 후 원래 위치로 복귀하는 동작을 확인했습니다. 실제 게임 전체화면, 다중 모니터, 물리 마우스 앞·뒤 버튼과 새 Windows 11 환경 첫 실행은 아직 검증하지 않았습니다.

## 자발적 후원

위젯은 누구나 무료로 쓸 수 있습니다. 도움이 됐다면 [Buy Me a Coffee에서 한 번 후원](https://buymeacoffee.com/weatherstatuswidget)할 수 있어요. 후원 여부에 따른 기능 차이는 없습니다.
