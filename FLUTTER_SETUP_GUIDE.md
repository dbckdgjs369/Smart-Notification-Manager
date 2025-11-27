# Flutter 설치 가이드 (macOS)

## 1. Flutter SDK 설치

### 방법 1: Homebrew 사용 (권장)

```bash
# Flutter 설치
brew install --cask flutter

# Flutter 경로 설정 확인
which flutter
```

### 방법 2: 수동 설치

```bash
# Flutter SDK 다운로드 및 압축 해제
cd ~/development
curl -O https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_arm64_stable.tar.xz
tar xf flutter_macos_arm64_stable.tar.xz

# PATH 환경변수 추가
echo 'export PATH="$PATH:$HOME/development/flutter/bin"' >> ~/.zshrc
source ~/.zshrc
```

## 2. Android 개발 환경 설정

### Android Studio 설치

1. [Android Studio 다운로드](https://developer.android.com/studio)
2. 설치 후 실행하여 Android SDK 설치

### Flutter에서 Android Studio 경로 설정

```bash
# Android Studio 경로 설정
flutter config --android-studio-dir=/Applications/Android\ Studio.app/Contents

# 또는 Android SDK 경로 직접 설정
flutter config --android-sdk=$HOME/Library/Android/sdk
```

### Android SDK 명령줄 도구 설치

Android Studio 실행 → Settings → Appearance & Behavior → System Settings → Android SDK

- SDK Platforms: Android 13.0 (API 33) 이상 체크
- SDK Tools:
  - Android SDK Build-Tools
  - Android SDK Platform-Tools
  - Android SDK Command-line Tools
  - Android Emulator

## 3. Flutter 설치 확인

```bash
# Flutter Doctor 실행 (설치 상태 확인)
flutter doctor

# 라이선스 동의
flutter doctor --android-licenses
```

### 예상 출력:

```
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.x.x)
[✓] Android toolchain - develop for Android devices
[✓] Xcode - develop for iOS and macOS
[✓] Chrome - develop for the web
[✓] Android Studio (version 2023.x)
[✓] VS Code (version 1.x.x)
[✓] Connected device (1 available)
[✓] Network resources
```

## 4. 에뮬레이터 또는 실제 기기 설정

### 안드로이드 에뮬레이터 생성

```bash
# AVD Manager를 통해 에뮬레이터 생성
# Android Studio → Tools → Device Manager → Create Device

# 또는 명령줄로 에뮬레이터 목록 확인
flutter emulators
```

### 실제 안드로이드 기기 연결

1. 기기에서 개발자 옵션 활성화
2. USB 디버깅 활성화
3. USB로 컴퓨터와 연결
4. 연결 확인: `flutter devices`

## 5. VS Code Flutter 확장 설치 (선택사항)

1. VS Code 실행
2. Extensions 탭 (⌘+Shift+X)
3. "Flutter" 검색 후 설치 (Dart 확장도 자동 설치됨)

## 6. 프로젝트 생성 테스트

```bash
# 프로젝트 생성
cd ~/personal_project
flutter create --org com.smartnotif smart_notification_manager

# 프로젝트 디렉토리로 이동
cd smart_notification_manager

# 의존성 확인
flutter pub get

# 앱 실행 (에뮬레이터나 실제 기기 필요)
flutter run
```

## 문제 해결

### "cmdline-tools component is missing" 오류

```bash
# Android Studio에서 SDK Manager를 통해 설치하거나
# 또는 수동으로 설치:
sdkmanager --install "cmdline-tools;latest"
```

### "Unable to find bundled Java version" 오류

```bash
# Android Studio의 JDK 경로 확인 및 설정
export JAVA_HOME=/Applications/Android\ Studio.app/Contents/jbr/Contents/Home
```

### CocoaPods 설치 (iOS 개발용, 선택사항)

```bash
sudo gem install cocoapods
```

## 설치 완료 후

Flutter 설치가 완료되면 다음 명령어로 Smart Notification Manager 프로젝트를 생성하세요:

```bash
cd ~/personal_project
flutter create --org com.smartnotif smart_notification_manager
```

설치 중 문제가 발생하면 `flutter doctor -v`로 상세 정보를 확인하세요.
