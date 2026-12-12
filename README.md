# 0번째 회귀자: 별빛 프로토콜 — Android 출시 빌드 가이드

**스튜디오**: Starlight Forge Studio  
**패키지명**: `com.starlightforge.regressor`

## 1. 사전 준비 (PC에 설치)
1. **Node.js (LTS 버전)** 설치
2. **Android Studio** 설치 (Android SDK 포함)

## 2. 프로젝트 세팅 (터미널에서 순서대로 실행)
이 ZIP 압축을 푼 폴더에서 터미널을 열고 아래 명령어를 실행하세요.

```bash
npm install
npx cap add android
npx cap sync android
```

## 3. Google AdMob 설정
1. `admob_config_template/AndroidManifest_snippet.xml`의 `<meta-data>` 코드를 복사해  
   `android/app/src/main/AndroidManifest.xml`의 `<application>` 태그 안에 붙여넣으세요.
2. 테스트 중에는 기본값(구글 공식 테스트 광고 ID)으로 먼저 테스트하세요.
3. 정식 출시 직전에 `www/admob-config.js`에서 본인의 AdMob 보상형 광고 ID를 입력하고 `isTesting: false`로 변경한 뒤 `npx cap sync android`를 다시 실행하세요.

## 4. Android Studio에서 APK / AAB 빌드
```bash
npx cap open android
```
- **테스트용 APK**: 상단 메뉴 `Build > Build Bundle(s) / APK(s) > Build APK(s)`
- **Play 스토어 업로드용 AAB**: 상단 메뉴 `Build > Generate Signed Bundle / APK > Android App Bundle (.aab)` (신규 Keystore 생성 후 비밀번호 안전 보관!)

## 5. 스토어 에셋 포함 내역 (`store_assets/`)
- `app_icon_512x512.png`: Google Play Console용 512×512 고해상도 아이콘
- `privacy_policy.html`: 개인정보처리방침 웹페이지 (이메일 수정 후 GitHub Pages 등에 올려 URL 입력)
- `store_listing_ko.md`: 스토어 소개 문구, 데이터 보안 입력 가이드, 12명 14일 테스트 체크리스트
