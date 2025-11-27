# 🚀 Quick Start Guide

Flutter 설치가 완료되었다면 이 가이드를 따라 프로젝트를 바로 시작하세요!

## ✅ 사전 확인

터미널에서 Flutter가 정상적으로 설치되었는지 확인:

```bash
flutter --version
flutter doctor
```

## 📦 1단계: Flutter 프로젝트 생성

```bash
# personal_project 디렉토리로 이동 (현재 위치 확인)
cd ~/personal_project

# 기존 smart_notification_manager 폴더 제거 (문서만 있는 상태)
rm -rf smart_notification_manager

# Flutter 프로젝트 생성
flutter create --org com.smartnotif smart_notification_manager

# 프로젝트 디렉토리로 이동
cd smart_notification_manager
```

## 🔧 2단계: pubspec.yaml 설정

`pubspec.yaml` 파일에 필요한 의존성을 추가합니다:

```yaml
dependencies:
  flutter:
    sdk: flutter

  # 상태 관리
  provider: ^6.1.1

  # 로컬 데이터베이스
  sqflite: ^2.3.0
  path_provider: ^2.1.1

  # UI 컴포넌트
  intl: ^0.18.1

  # 네이티브 통신
  flutter_local_notifications: ^16.3.0

  cupertino_icons: ^1.0.2

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0
```

의존성 설치:

```bash
flutter pub get
```

## 📱 3단계: Android 설정

### AndroidManifest.xml 수정

`android/app/src/main/AndroidManifest.xml` 파일에 권한과 서비스 추가:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- 권한 추가 -->
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:label="Smart Notification Manager"
        android:icon="@mipmap/ic_launcher">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:theme="@style/LaunchTheme"
            android:configChanges="orientation|keyboardHidden|keyboard|screenSize|smallestScreenSize|locale|layoutDirection|fontScale|screenLayout|density|uiMode"
            android:hardwareAccelerated="true"
            android:windowSoftInputMode="adjustResize">

            <meta-data
              android:name="io.flutter.embedding.android.NormalTheme"
              android:resource="@style/NormalTheme"
              />

            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>

        <!-- NotificationListenerService 추가 -->
        <service
            android:name=".NotificationListener"
            android:label="Smart Notification Listener"
            android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE"
            android:exported="true">
            <intent-filter>
                <action android:name="android.service.notification.NotificationListenerService" />
            </intent-filter>
        </service>

        <meta-data
            android:name="flutterEmbedding"
            android:value="2" />
    </application>
</manifest>
```

### build.gradle 설정

`android/app/build.gradle` 파일에서 최소 SDK 버전 확인:

```gradle
android {
    defaultConfig {
        minSdkVersion 26  // Android 8.0 이상
        targetSdkVersion flutter.targetSdkVersion
    }
}
```

## 💻 4단계: 네이티브 코드 작성

### NotificationListener.kt 생성

`android/app/src/main/kotlin/com/smartnotif/smart_notification_manager/NotificationListener.kt`:

```kotlin
package com.smartnotif.smart_notification_manager

import android.service.notification.NotificationListenerService
import android.service.notification.StatusBarNotification
import io.flutter.plugin.common.MethodChannel

class NotificationListener : NotificationListenerService() {

    companion object {
        var methodChannel: MethodChannel? = null
    }

    override fun onNotificationPosted(sbn: StatusBarNotification?) {
        super.onNotificationPosted(sbn)

        sbn?.let {
            val notification = mapOf(
                "id" to it.id,
                "packageName" to it.packageName,
                "postTime" to it.postTime,
                "title" to it.notification.extras.getString("android.title"),
                "text" to it.notification.extras.getString("android.text")
            )

            methodChannel?.invokeMethod("onNotificationPosted", notification)
        }
    }

    override fun onNotificationRemoved(sbn: StatusBarNotification?) {
        super.onNotificationRemoved(sbn)

        sbn?.let {
            methodChannel?.invokeMethod("onNotificationRemoved", it.id)
        }
    }
}
```

### MainActivity.kt 수정

`android/app/src/main/kotlin/com/smartnotif/smart_notification_manager/MainActivity.kt`:

```kotlin
package com.smartnotif.smart_notification_manager

import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity: FlutterActivity() {
    private val CHANNEL = "com.smartnotif.notification"

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)

        val methodChannel = MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL)
        NotificationListener.methodChannel = methodChannel

        methodChannel.setMethodCallHandler { call, result ->
            when (call.method) {
                "getActiveNotifications" -> {
                    // 활성 알림 가져오기
                    result.success(emptyList<Map<String, Any>>())
                }
                "deleteNotification" -> {
                    // 알림 삭제
                    result.success(true)
                }
                else -> {
                    result.notImplemented()
                }
            }
        }
    }
}
```

## 🎨 5단계: Flutter UI 기본 구조

`lib/main.dart` 파일을 다음과 같이 수정:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Smart Notification Manager',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
        useMaterial3: true,
      ),
      home: const NotificationListScreen(),
    );
  }
}

class NotificationListScreen extends StatelessWidget {
  const NotificationListScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('알림 관리'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Icon(
              Icons.notifications_active,
              size: 100,
              color: Colors.blue,
            ),
            const SizedBox(height: 20),
            const Text(
              'Smart Notification Manager',
              style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 10),
            const Text('알림 관리를 시작하세요'),
            const SizedBox(height: 40),
            ElevatedButton.icon(
              onPressed: () {
                // TODO: 권한 요청
              },
              icon: const Icon(Icons.settings),
              label: const Text('알림 접근 권한 설정'),
            ),
          ],
        ),
      ),
    );
  }
}
```

## 🏃 6단계: 앱 실행

### 에뮬레이터 실행

```bash
# 에뮬레이터 목록 확인
flutter emulators

# 에뮬레이터 실행
flutter emulators --launch <emulator_id>
```

### 앱 실행

```bash
# 연결된 디바이스 확인
flutter devices

# 앱 실행
flutter run

# 또는 특정 디바이스에서 실행
flutter run -d <device_id>
```

## 🔍 7단계: 권한 설정

앱 실행 후:

1. 설정 → 앱 → Smart Notification Manager
2. 권한 → 알림 접근 권한 활성화
3. 앱으로 돌아가서 기능 테스트

## 📝 다음 단계

이제 기본 프로젝트가 설정되었습니다! 다음 기능들을 구현할 차례입니다:

1. **알림 목록 화면 구현**

   - NotificationService를 통한 알림 데이터 가져오기
   - 리스트뷰로 알림 표시
   - 스와이프 액션 (보관/삭제)

2. **멀티 선택 모드**

   - 길게 눌러서 선택 모드 진입
   - 체크박스로 다중 선택
   - 상단 앱바에 액션 버튼

3. **보관함 기능**

   - SQLite로 저장된 알림 관리
   - 폴더 생성 및 정리

4. **차단 기능**

   - 차단 규칙 저장
   - NotificationListener에서 실시간 차단

5. **자동 필터링**
   - 키워드 기반 자동 처리
   - 규칙 관리 UI

## 🐛 문제 해결

### Flutter 버전 문제

```bash
flutter upgrade
flutter pub upgrade
```

### 빌드 오류

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

### 권한 문제

AndroidManifest.xml에서 권한이 제대로 추가되었는지 확인하세요.

## 📚 참고 자료

- [Flutter 공식 문서](https://flutter.dev/docs)
- [Android NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)
- [Flutter Platform Channels](https://flutter.dev/docs/development/platform-integration/platform-channels)

이제 개발을 시작할 준비가 완료되었습니다! 🎉
