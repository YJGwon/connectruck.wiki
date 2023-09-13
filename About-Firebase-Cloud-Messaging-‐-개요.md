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

#### reference

- [Firebase 클라우드 메시징 (google.com)](https://firebase.google.com/docs/cloud-messaging?hl=ko)
