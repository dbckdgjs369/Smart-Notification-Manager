# Smart Notification Manager

스마트 알림 관리자 - 안드로이드 알림을 효율적으로 관리하는 앱

## 📱 프로젝트 개요

Smart Notification Manager는 안드로이드 상단 알림바에 쌓이는 알림을 효율적으로 관리할 수 있는 앱입니다. 사용자가 원하는 알림은 보관하고, 필요 없는 알림은 삭제하며, 다시 보고 싶지 않은 알림은 차단할 수 있습니다.

### 플랫폼

- **Android**: Kotlin 네이티브 (NotificationListenerService)
- **UI**: Flutter

### 주요 기능

#### 1. 알림 목록 확인 📋

- 상단 알림바의 모든 알림을 실시간으로 표시
- 표시 정보:
  - 앱 아이콘, 앱 이름
  - 알림 제목, 내용 요약
  - 타임스탬프
- 개별 알림 처리:
  - 보관함 이동
  - 삭제
  - 차단

#### 2. 멀티 선택 모드 ✅

- 길게 눌러서 선택 모드 진입
- 여러 알림 동시 선택 가능
- 상단 앱바 액션:
  - 보관함 이동
  - 삭제
  - 차단
  - 모두 선택 / 선택 해제
- 뒤로가기 또는 0개 선택 시 자동 종료

#### 3. 보관함/폴더 관리 📁

- 중요한 알림을 보관함에 저장
- 폴더별 정리 지원 (예: 오늘 회의, 쇼핑, 메시지)
- 기능:
  - 폴더 생성/수정/삭제
  - 폴더 간 이동
  - 멀티 선택 지원

#### 4. 알림 차단 🚫

- 앱, 채널, 키워드 기반 차단
- NotificationListenerService를 통한 실시간 차단
- 차단된 알림은 즉시 상단 알림바에서 제거
- 차단 목록 관리 가능

#### 5. 자동 규칙/필터링 🤖

- 특정 앱 알림 자동 보관
- 광고/프로모션 알림 자동 삭제
- 키워드 기반 자동 처리

#### 6. 전체 삭제 🗑️

- 선택하지 않은 모든 알림 한 번에 삭제
- 보관함 및 차단 대상 제외

## 🚀 시작하기

### 사전 요구사항

1. **Flutter 설치**

   - Flutter가 설치되어 있지 않다면 [FLUTTER_SETUP_GUIDE.md](./FLUTTER_SETUP_GUIDE.md)를 참조하세요
   - 설치 확인: `flutter doctor`

2. **Android 개발 환경**
   - Android Studio
   - Android SDK (API 26 이상)
   - Android Emulator 또는 실제 안드로이드 기기

### 프로젝트 생성

Flutter 설치가 완료되면 다음 명령어로 프로젝트를 생성하세요:

```bash
# personal_project 디렉토리로 이동
cd ~/personal_project

# Flutter 프로젝트 생성
flutter create --org com.smartnotif smart_notification_manager

# 프로젝트 디렉토리로 이동
cd smart_notification_manager
```

### 의존성 설치

프로젝트가 생성되면 필요한 패키지를 설치합니다:

```bash
flutter pub get
```

### 프로젝트 실행

```bash
# 에뮬레이터나 연결된 기기에서 실행
flutter run

# 디버그 모드로 실행
flutter run --debug

# 릴리즈 모드로 실행
flutter run --release
```

## 📁 프로젝트 구조

프로젝트 생성 후 다음과 같은 구조로 개발될 예정입니다:

```
smart_notification_manager/
├── android/
│   ├── app/
│   │   └── src/
│   │       └── main/
│   │           ├── kotlin/com/smartnotif/smart_notification_manager/
│   │           │   ├── NotificationListenerService.kt  # 알림 리스너 서비스
│   │           │   ├── NotificationRepository.kt       # 알림 데이터 관리
│   │           │   └── MainActivity.kt                 # Flutter 연동
│   │           └── AndroidManifest.xml                 # 권한 설정
│   └── build.gradle
├── lib/
│   ├── main.dart                    # 앱 진입점
│   ├── models/
│   │   ├── notification_model.dart  # 알림 데이터 모델
│   │   ├── folder_model.dart        # 폴더 데이터 모델
│   │   └── filter_rule_model.dart   # 필터 규칙 모델
│   ├── services/
│   │   ├── notification_service.dart # 알림 서비스 (네이티브 통신)
│   │   ├── storage_service.dart      # 로컬 저장소 관리
│   │   └── filter_service.dart       # 필터링 로직
│   ├── screens/
│   │   ├── notification_list_screen.dart  # 알림 목록 화면
│   │   ├── archive_screen.dart            # 보관함 화면
│   │   ├── folder_screen.dart             # 폴더 관리 화면
│   │   ├── block_list_screen.dart         # 차단 목록 화면
│   │   └── settings_screen.dart           # 설정 화면
│   ├── widgets/
│   │   ├── notification_item.dart         # 알림 아이템 위젯
│   │   ├── folder_item.dart               # 폴더 아이템 위젯
│   │   └── multi_select_app_bar.dart      # 멀티 선택 앱바
│   └── utils/
│       ├── constants.dart                 # 상수 정의
│       └── helpers.dart                   # 유틸리티 함수
├── pubspec.yaml                     # Flutter 의존성 관리
└── README.md                        # 프로젝트 문서
```

## 🔧 기술 스택

### Frontend (Flutter)

- **Flutter**: UI 프레임워크
- **Provider / Riverpod**: 상태 관리
- **Hive / Sqflite**: 로컬 데이터베이스
- **MethodChannel**: 네이티브 통신

### Backend (Android Native)

- **Kotlin**: 네이티브 코드
- **NotificationListenerService**: 알림 수신
- **Room Database**: 로컬 데이터 저장 (선택사항)
- **WorkManager**: 백그라운드 작업

## 📋 개발 로드맵

프로젝트가 생성되면 다음 순서로 개발이 진행됩니다:

- [ ] Flutter 프로젝트 초기 설정
- [ ] Android NotificationListenerService 구현
- [ ] Flutter-Native 통신 채널 구축
- [ ] 알림 목록 UI 구현
- [ ] 멀티 선택 모드 구현
- [ ] 보관함 및 폴더 관리 기능
- [ ] 알림 차단 기능
- [ ] 자동 필터링 규칙
- [ ] 설정 화면
- [ ] 테스트 및 디버깅
- [ ] 릴리즈 빌드 및 최적화

## 🔐 필요한 권한

앱이 정상적으로 동작하기 위해 다음 권한이 필요합니다:

```xml
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

또한, NotificationListenerService 사용을 위해 사용자가 앱 설정에서 **알림 접근 권한**을 직접 허용해야 합니다.

## 📖 다음 단계

1. [FLUTTER_SETUP_GUIDE.md](./FLUTTER_SETUP_GUIDE.md)를 따라 Flutter를 설치하세요
2. Flutter 설치 확인: `flutter doctor`
3. 프로젝트 생성: `flutter create --org com.smartnotif smart_notification_manager`
4. 개발을 시작하세요!

## 🤝 기여

이 프로젝트는 개인 프로젝트입니다. 개선 사항이나 버그 리포트는 환영합니다.

## 📄 라이선스

MIT License

## 📞 문의

프로젝트 관련 문의사항이 있으시면 이슈를 생성해주세요.
