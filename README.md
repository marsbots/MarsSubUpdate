# MarsSubUpdate

MARSUB PC 앱, Raspberry Pi OS 이미지, Pi 코어, 확장 기능의 공개 업데이트 저장소입니다.

## PC 앱 업데이트

1. [Releases](https://github.com/marsbots/MarsSubUpdate/releases)에서 최신 `MARSUB-win-x64-<version>.exe`를 받아 설치합니다.
2. **0.4.33 이상**은 MARSUB 실행 중 새 버전을 자동으로 내려받고, 재시작 안내 창이 뜹니다. `App Update` 메뉴에서 수동으로 확인/다운로드할 수도 있습니다.
3. **0.4.27 ~ 0.4.32**에서 자동 업데이트가 안 되거나 `Please check update first` 오류가 나오면, 이번 한 번만 최신 설치 파일을 직접 설치하세요. 설치 후부터는 자동 업데이트가 동작합니다.

## Pi 업데이트

1. Pi가 인터넷에 연결되어 있는지 확인합니다. Wi-Fi가 꺼져 있으면 **Pi Setup → Wi-Fi**에서 켜고 연결하세요.
2. MARSUB에서 Pi Setup 창을 열고 **F5**를 누릅니다.
3. 화면 위쪽의 **업데이트 알림** 또는 메뉴의 빨간 배지를 확인합니다.
4. **Raspberry Pi OS** 메뉴:
   - `Check for core update` → 최신 Pi 코어 설치 (Pi 서비스와 Setup UI만 교체, 재부팅 없음)
   - 이미지 업데이트가 있으면 `Update Raspberry Pi OS image (OTA)` 실행 (진행률과 현재 단계 표시, 자동 재부팅)
   - OTA 후에도 확장·설정·Wi-Fi·SSH는 자동으로 복원됩니다.
5. **Extensions** 메뉴:
   - MARSUB STORE에서 `Update`로 표시된 카메라/장치 확장을 업데이트합니다.

## 자주 발생하는 문제

- `Check failed: manifest missing 'latest'`
  - Pi의 인터넷 연결 또는 시계가 맞지 않을 때 발생합니다. Wi-Fi/이더넷을 확인하고 Pi Setup에서 F5 후 다시 확인하세요.
- `Please check update first`
  - 0.4.27~0.4.32 PC 앱의 업데이트 오류입니다. 최신 설치 파일을 한 번 직접 설치하세요.
- Pi 이미지 OTA
  - 표준 A/B 이미지가 설치된 **Raspberry Pi 4 / 5**에서 지원됩니다. Pi 3는 이미지 OTA를 지원하지 않습니다.

## 현재 공개 버전

- PC 앱: `0.4.35`
- Pi 코어: `0.4.59`
- Pi 이미지: `0.4.43`

공개 저장소와 비공개 `hgh680918/MARSUB-PI` 모두 종류별 최신 3개 릴리스만 유지됩니다. 이전 릴리스는 자동으로 정리됩니다.
