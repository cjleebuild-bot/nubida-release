# 누비다 (Nubida) 릴리즈

누비다 안드로이드 앱의 **배포용 APK** 저장소입니다. 소스 코드는 비공개 저장소에 있습니다.

- 최신 버전 받기: [Releases → Latest](https://github.com/cjleebuild-bot/nubida-release/releases/latest)
- 앱은 실행할 때마다 이 저장소의 최신 릴리즈를 확인하고,
  설치된 버전보다 높으면 업데이트 화면을 띄웁니다(강제 업데이트).

## 새 버전 올리는 방법

1. 앱의 `versionCode`·`versionName`을 올려서 APK를 빌드합니다.
2. 이 저장소에서 **Releases → Draft a new release**
3. 태그: `v` + versionName (예: `v0.1.4`), 제목은 자유
4. 설명: 변경 사항 (앱의 업데이트 화면에 그대로 보입니다)
5. APK 파일 1개를 첨부하고 **Publish release**
   - Pre-release 로 체크하면 앱이 무시합니다(테스트용).
