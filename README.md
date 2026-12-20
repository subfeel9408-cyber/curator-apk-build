# 취향 큐레이터 APK 빌드 키트 (임시 Public 레포용)

기존 Private 레포(`my-feed-curator`)의 Actions 결제 제한을 우회하여,
개인 데이터 없이 깨끗하게 APK만 다시 빌드하는 패키지입니다.

## 포함된 핵심 수정 사항
- `@capacitor/app`, `@capacitor/browser` 네이티브 플러그인 설치 (`backButton`, 인앱 브라우저 동작 보장)
- `AndroidManifest.xml`에 `android:enableOnBackInvokedCallback="false"` 자동 패치 (Android 14/15+ 예측형 뒤로 가기 우회 방지)
- `app-icon.png` → 안드로이드 런처 아이콘 자동 적용

## 빌드 방법 (GitHub Public 임시 레포)
1. GitHub에서 새 **Public** 빈 저장소를 만듭니다 (예: `curator-apk-build`).
2. 이 ZIP의 압축을 풀고 안의 모든 파일(`.github/workflows/build-apk.yml` 포함)을 해당 저장소 `main` 브랜치에 올립니다.
3. 저장소의 **Actions** 탭 → **Build Android APK** 완료 후 하단 **Artifacts → `humor-curator-debug-apk`**를 내려받아 설치합니다.
4. 설치 확인 후 임시 저장소는 삭제하셔도 됩니다.
