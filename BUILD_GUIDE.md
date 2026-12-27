# Android `.aab` 빌드 & 플레이스토어 업로드 가이드

## 1. 효영님 PC에서 빌드할 때 (가장 빠른 방법)
필요 프로그램: **Node.js 20+** · **Android Studio**

```bash
cd android-build
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio가 열리면:
1. `android/app/src/main/res/mipmap-*` 아이콘을 `release/icon-512.png` 기준으로 교체 (`Image Asset` 도구 사용 → Adaptive Icon 자동 생성!)
2. `build.gradle`에서 **`targetSdkVersion 35`** 확인
3. 상단 메뉴 **`Build → Generate Signed Bundle / APK → Android App Bundle(.aab)`** 선택
4. 새 업로드 키스토어(`ev-charge-upload.jks`) 생성 후 **안전한 곳에 꼭 백업!** (분실하면 업데이트 불가)
5. 생성된 `app-release.aab`를 Google Play Console 비공개 테스트에 업로드!

## 2. 개인정보처리방침 URL 무료 배포 (GitHub Pages)
1. GitHub에 새 공개 저장소 생성 (예: `ev-charge-privacy`)
2. `release/privacy-policy.html` 안의 `[여기에 출시용 이메일 입력]`을 실제 이메일로 수정 후 `index.html`로 업로드
3. 저장소 `Settings → Pages → Branch: main` 켜면 무료 공개 URL 생성!
4. 이 URL을 Google Play Console `앱 콘텐츠 → 개인정보처리방침`에 입력

## 3. 출시 직전 4단계 순서
1. **Google Play Console** 개인 개발자 계정 개설 (`$25`, 본인확인)
2. 스토어 정보 입력 (`release/store-listing.md` 복사) + `icon-512.png` + `feature-graphic-1024x500.png` + 스크린샷 4~6장 업로드
3. 비공개 테스트 트랙에 `.aab` 업로드 → 테스터 Gmail **15~20명** 등록 → **14일 연속 참여**
4. `프로덕션 액세스 신청` → 승인 후 정식 출시!
