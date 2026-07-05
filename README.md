# EDS Desktop — Releases

EDS Desktop(수거/배송 비상 스캔 콘솔)의 **배포 전용 저장소**입니다.
소스 코드는 비공개 저장소에서 관리되며, 여기에는 빌드 산출물(Windows 설치본)과
electron-updater 자동 업데이트 피드만 올라갑니다.

## 설치

[최신 릴리스](https://github.com/jlc488/eds-desktop-releases/releases/latest)에서
`EDS-Desktop-Setup-<버전>.exe`(NSIS 설치본)를 받아 설치하세요.
portable exe는 자동 업데이트를 지원하지 않습니다.

설치 후에는 앱이 시작 시 + 4시간 간격으로 새 버전을 자동 확인하고,
다운로드 후 **앱 종료 시** 설치됩니다.
