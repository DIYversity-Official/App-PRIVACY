# DIYversity 앱 개인정보 처리방침 / Privacy Policy

**시행일 / Effective date:** 2026-12-23
**적용 대상 / Applies to:** DIYversity 모바일 앱 (Android `kr.co.diyversity.ledcontrol`, iOS `kr.co.diyversity.ledcontrol`)
**운영자 / Operator:** DIYversity — biz@diyversity.co.kr
**공개 URL / Public URL:** https://github.com/DIYversity-Official/App-PRIVACY/blob/main/PRIVACY.md

---

## 한국어

### 요약

DIYversity 앱은 **개인정보를 수집하지 않습니다.** 계정도, 서버도, 분석·광고 SDK도 없습니다. 앱이 다루는 정보는 전부 사용자의 휴대폰과 사용자의 Wi-Fi 안에 있는 DIYversity LED 제어기 사이에서만 오갑니다.

### 1. 앱이 기기에 저장하는 정보

앱은 아래 정보를 **휴대폰 안에만** 저장하며 DIYversity 나 제3자에게 전송하지 않습니다.

- 사용자가 등록했거나 자동으로 발견된 LED 제어기의 정보: 제어기 이름, 로컬 IP 주소, MAC 주소, 마지막 연결 시각, 사용자가 붙인 이름, 숨김 여부
- 앱 설정: 테마(라이트/다크), 자동 탐색 여부, 정렬 옵션 등

이 정보는 앱을 삭제하면 함께 삭제됩니다. Android 에서는 운영체제의 앱 백업 기능(Google 계정 백업)에 포함될 수 있으며, 이는 사용자의 Android 설정에 따릅니다.

### 2. 로컬 네트워크 접근

앱은 같은 Wi-Fi 에 있는 DIYversity 제어기를 찾기 위해 **로컬 네트워크(mDNS/Bonjour, 서비스 타입 `_diyversity._tcp`)** 를 사용하고, 찾은 제어기와 **사설 네트워크 안에서 HTTP/WebSocket** 으로 통신합니다. 이 통신은 사용자의 공유기 밖으로 나가지 않습니다. 앱은 제어기 이외의 다른 기기를 조회하거나 그 정보를 수집하지 않습니다.

iOS 에서는 처음 실행 시 "로컬 네트워크" 접근 권한을 요청합니다. 거부하면 자동 탐색은 동작하지 않지만, IP 주소를 직접 입력해 제어기를 추가할 수 있습니다.

### 2-1. 새 기기 추가와 주변 Wi-Fi
아직 Wi-Fi 에 연결하지 않은 제어기를 추가할 때, 앱은 이름이 `DIYversity-` 로 시작하는 제어기 자체 Wi-Fi 를 찾아 사용자가 고른 제어기에 잠깐 직접 연결합니다. 사용자가 "새 기기 추가"를 열었을 때만 동작합니다.

- **Android**: 주변 Wi-Fi 목록을 읽으려면 Android 가 "주변 기기"와 "위치" 권한을 요구합니다. 앱은 이 권한을 제어기의 Wi-Fi 이름을 찾는 데만 쓰고, 사용자의 위치를 알아내지 않으며, 주변 Wi-Fi 목록이나 위치 정보를 저장하거나 외부로 보내지 않습니다. 권한을 거부해도 IP 주소를 직접 입력해 제어기를 추가할 수 있습니다.
- **iOS**: 시스템이 제공하는 기기 선택 창을 사용하며 위치 권한을 요청하지 않습니다.

### 3. 외부 서버와의 통신

앱이 인터넷의 외부 서버와 통신하는 경우는 **한 가지**뿐입니다.

- **펌웨어 릴리스 정보 조회**: 등록된 제어기의 펌웨어 저장소에 새 버전이 있는지 확인하기 위해 GitHub 공개 API(`api.github.com`)에 릴리스 목록을 요청합니다. 이 요청에는 개인정보나 기기 식별자가 포함되지 않습니다(GitHub 는 일반적인 웹 요청과 마찬가지로 요청자의 IP 주소를 볼 수 있습니다). GitHub 의 개인정보 처리방침: https://docs.github.com/site-policy/privacy-policies/github-privacy-statement

앱은 그 밖에 어떤 서버에도 데이터를 보내지 않습니다. 사용 통계, 오류 보고, 광고 식별자, 위치 정보를 수집하지 않습니다.

### 4. 제어기 화면(WebView)

앱의 기기 화면은 **제어기 자체가 로컬 네트워크에서 제공하는 웹 페이지**를 표시합니다. 이 페이지는 사용자의 제어기에서 오는 것이며 DIYversity 서버가 아닙니다. 설정 백업 파일 내려받기나 프리셋 올리기는 사용자가 직접 실행할 때만, 사용자의 휴대폰과 제어기 사이에서만 이루어집니다.

### 5. 아동의 개인정보

앱은 개인정보를 수집하지 않으므로 아동의 개인정보도 수집하지 않습니다.

### 6. 방침의 변경

이 방침이 바뀌면 앱 배포 페이지와 이 문서에 시행일과 함께 갱신합니다.

### 7. 문의

biz@diyversity.co.kr

---

## English

### Summary

The DIYversity app **does not collect personal information.** There is no account, no server and no analytics or advertising SDK. Everything the app handles stays between your phone and the DIYversity LED controllers on your own Wi-Fi.

### 1. Information stored on your device

The app stores the following **only on your phone** and does not transmit it to DIYversity or any third party:

- Information about the LED controllers you added or that were discovered automatically: controller name, local IP address, MAC address, last-seen time, the custom name you gave it, hidden flag
- App settings: theme (light/dark), automatic discovery, sorting options, etc.

This information is deleted together with the app. On Android it may be included in the operating system's app backup (Google account backup), according to your Android settings.

### 2. Local network access

To find DIYversity controllers on the same Wi-Fi, the app uses the **local network (mDNS/Bonjour, service type `_diyversity._tcp`)** and talks to the controllers it finds over **HTTP/WebSocket inside your private network**. This traffic never leaves your router. The app does not enumerate or collect information about any other device.

On iOS the app asks for "Local Network" access on first launch. If you decline, automatic discovery will not work, but you can still add a controller by typing its IP address.

### 2-1. Adding a new device and nearby Wi-Fi
To add a controller that is not on your Wi-Fi yet, the app looks for the controller's own Wi-Fi (names starting with `DIYversity-`) and briefly connects directly to the one you pick. This happens only when you open "Add device".

- **Android**: Android requires the "Nearby devices" and "Location" permissions to read the list of nearby Wi-Fi networks. The app uses them only to find the Wi-Fi names of controllers. It does not determine your location, and it does not store the nearby Wi-Fi list or location data or send them anywhere. If you decline, you can still add a controller by typing its IP address.
- **iOS**: The app uses the device picker provided by the system and does not request the location permission.

### 3. Communication with external servers

There is **exactly one** case in which the app contacts a server on the Internet:

- **Firmware release lookup**: to check whether a newer firmware version exists for the repository of a registered controller, the app requests the release list from the public GitHub API (`api.github.com`). This request contains no personal information or device identifiers (as with any web request, GitHub can see the requester's IP address). GitHub's privacy statement: https://docs.github.com/site-policy/privacy-policies/github-privacy-statement

The app sends no data to any other server. It collects no usage statistics, crash reports, advertising identifiers or location data.

### 4. Controller screen (WebView)

The app's device screen shows the **web page served by the controller itself on the local network**. That page comes from your controller, not from a DIYversity server. Downloading a settings backup or uploading a preset happens only when you trigger it, and only between your phone and the controller.

### 5. Children's privacy

Since the app collects no personal information, it collects none from children either.

### 6. Changes to this policy

If this policy changes, the app's store page and this document will be updated with a new effective date.

### 7. Contact

biz@diyversity.co.kr

---

*DIYversity 앱은 오픈소스 WLED-Android(Apache License 2.0)를 바탕으로 만들어졌습니다. / The DIYversity app is based on the open-source WLED-Android app (Apache License 2.0).*
