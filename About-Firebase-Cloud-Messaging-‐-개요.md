### Firebase Cloud Messaging(FCM)
iOS, Android, Web 등 다양한 환경에서 메시지를 무료로 전송할 수 있는 크로스 플랫폼 메시징 솔루션

## 처리 흐름

![fcm-architecture](https://firebase.google.com/static/docs/cloud-messaging/images/diagram-FCM.png?hl=ko)

1. server → FCM backend 메시지 발송 요청
2. FCM backend → 메시지 ID 등 메타 데이터 생성, topic 통해 fan-out 수행
3. 플랫폼 전송 레이어 → client 기기로 메시지 라우팅, 필요한 경우 플랫폼 별 구성 적용
    - Android용 ATL, iOS용 APN, Web push protocol 등이 포함
4. client 기기의 FCM SDK가 로직에 따라 메시지 처리

### 필요한 것

1. 알림 전송할 client 기기 토큰 (FCM js SDK 통해서 획득)
2. 서버의 FCM 발송 요청 로직 (Firebase Admin SDK 사용 또는 API 요청)
3. client app의 메시지 처리 로직 (FCM js SDK 사용)
    - 백그라운드 처리 위해서는 service worker 등록

## FCM 메시지 종류

### 유형

1. 알림 메시지: FCM SDK에서 자동으로 사용자에게 표시
    - push 알림 발생 및 백그라운드 처리 등을 FCM SDK에서 자동으로 처리
    - optional하게 data payload 포함할 수 있음 - notification 관련 payload는 FCM SDK가, data payload는 client app이 처리
2. 데이터 메시지: client app에서 처리

#### 알림 메시지 형식

```json
{
  "message":{
    "token":"bk3RNwTe3H0:CI2k_HHwgIpoDKCIZvvDMExUdFQ3P1...",
    "notification":{
      "title":"Portugal vs. Denmark",
      "body":"great match!"
    }
  }
}
```

- token: 사용자 기기 토큰
- notification.title, body: 사용자에게 표시되는 알림 제목, 본문
    - 해당 필드들은 플랫폼에 관계 없이 해석될 수 있는 공통 필드

#### 데이터 메시지 형식

```json
{
  "message":{
    "token":"bk3RNwTe3H0:CI2k_HHwgIpoDKCIZvvDMExUdFQ3P1...",
    "data":{
      "Nick" : "Mario",
      "body" : "great match!",
      "Room" : "PortugalVSDenmark"
    }
  }
}
```

- data: client app이 해석해서 처리할 data
    - 플랫폼에 관계없이 해석되는 공통 필드
    - custom key-value에 예약어는 사용하지 말것(`from`, `notification`, `message_type`, `google*`, `gcm*`)

#### 데이터 필드 포함한 알림 메시지 예시

```json
{
  "message":{
    "token":"bk3RNwTe3H0:CI2k_HHwgIpoDKCIZvvDMExUdFQ3P1...",
    "notification":{
      "title":"Portugal vs. Denmark",
      "body":"great match!"
    },
    "data" : {
      "Nick" : "Mario",
      "Room" : "PortugalVSDenmark"
    }
  }
}
```

## Firebase Admin SDK

백엔드의 FCM 발송 요청을 구현하는 방법은 크게 두 가지

1. SDK 사용 - Java, Node.js, Python, C#, Go 지원
2. API 직접 호출 - 세 가지 프로토콜 지원(최신 HTTP v1 API, 기존 HTTP, 기존 XMPP - 최신 프로토콜 권장)

SDK는 최신 HTTP v1 API 프로토콜 기반 → 지원되는 언어일 경우 SDK 사용하면 편리

### 서버에 SDK 추가

1. gradle 의존성 추가
2. Firebase 프로젝트 생성 및 키 파일 생성
    - Firebase Console에서 생성 가능, json 파일
3. 키 파일의 인증 정보 이용해서 FirebaseApp 초기화

#### Gradle 의존성 추가

**build.gradle**
```groovy
dependencies {
  implementation 'com.google.firebase:firebase-admin:9.2.0'
}
```

**build.gradle.kts**
```kotlin
dependencies {
    implementation("com.google.firebase:firebase-admin:9.2.0")
}
```

#### json 키 파일로 Firebase App 초기화

Spring의 `ClassPathResource` 사용 (아래 코드는 bean 등록 method의 내용)

```java
final ClassPathResource firebaseAccountResource = new ClassPathResource("/config/firebase-admin-account.json");
try {
    final FirebaseOptions options = FirebaseOptions.builder()
            .setCredentials(GoogleCredentials.fromStream(firebaseAccountResource.getInputStream()))
            .build();

    if (FirebaseApp.getApps().isEmpty()) {
        FirebaseApp.initializeApp(options);
        log.info("Firebase app initialized");
    }
    return FirebaseMessaging.getInstance();
} catch (IOException e) {
    throw new RuntimeException("FirebaseApp을 초기화할 수 없습니다.", e);
}
```

#### reference

- [Firebase 클라우드 메시징 (google.com)](https://firebase.google.com/docs/cloud-messaging?hl=ko)
