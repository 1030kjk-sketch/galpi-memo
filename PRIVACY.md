# Mewmo 개인정보 처리방침

시행일 : 2026년 12월 6일 (이전 : 2026년 11월 17일)

Mewmo는 Mac · iPhone · Windows에서 쓰는 메모 앱입니다. 이 문서는 세 앱에 모두 적용됩니다.
로그인은 **선택**입니다. 로그인하지 않으면 아래 1 · 2만 해당합니다.

## 1. 기기 안에만 저장되는 것
- 메모 · 사진 · 그림 · 설정 · 백업은 사용자의 기기(컴퓨터 · iPhone) 안에 저장됩니다. 로그인하거나 공유하지 않으면 어디에도 전송되지 않습니다.
- 메모 잠금 비밀번호, iPhone의 사진 속 글자 찾기 결과, 지난 판(30일)은 그 기기에만 있고 서버로 가지 않습니다. Face ID · Touch ID는 기기(Apple)가 확인하며 Mewmo는 생체 정보를 받지 않습니다.
- 광고 · 사용 통계 · 추적 도구를 쓰지 않고, 위치 · 연락처 · 기기 식별 정보를 모으지 않습니다.

## 2. '공유' 기능을 쓸 때 서버에 올라가는 것
공유 메모를 만들거나 초대 코드로 참여하면, 같은 코드를 가진 사람끼리 실시간으로 같이 쓰기 위해 아래 정보가 공유 서버에 저장됩니다.

| 항목 | 내용 |
| --- | --- |
| 공유한 메모의 글 · 사진 · 그림 | 공유한 메모만 (공유하지 않은 메모는 올라가지 않음) |
| 표시 이름 | 사용자가 설정에 직접 입력한 이름 ('○○ 입력 중' 표시용) |
| 익명 ID | 앱이 만든 무작위 ID (이름 · 이메일과 연결되지 않음) |

- 볼 수 있는 사람 : 같은 초대 코드를 가진 사람
- 보관 기간 : 공유에서 나가거나 휴지통에서 영구 삭제할 때 마지막 사람이었다면 서버의 그 공유 메모도 지워집니다. 남은 사람이 있으면 그 사람들을 위해 남습니다. 메모에서 지운 사진은 10분 뒤 서버에서 지워집니다. 따로 삭제를 원하면 아래 문의처로 요청해 주세요(초대 코드는 적지 마세요).

## 3. 로그인(Apple · Google)과 메모 동기화 — Mac · iPhone
같은 계정으로 Mac과 iPhone의 메모를 맞추고 싶을 때만 로그인합니다. 로그인하지 않아도 모든 메모 기능을 쓸 수 있습니다. (Windows 앱에는 아직 로그인이 없습니다.)

| 항목 | 내용 |
| --- | --- |
| 계정 정보 | Apple 또는 Google이 알려 주는 이메일 주소 · 이름(공개 이름), 로그인 방식, 계정 ID. Apple의 '나의 이메일 가리기'를 고르면 가려진 주소만 받습니다 |
| 메모 | 이 계정의 메모 글 · 사진 · 그림 · 이름 · 색 · 차례 · 휴지통 여부 (공유 메모는 글 대신 공유 방 정보만) |

- 이용 목적 : 로그인한 기기끼리 메모를 맞추는 것 (그 외 목적으로 쓰지 않음, 광고 · 분석 · 판매 없음)
- 볼 수 있는 사람 : 그 계정으로 로그인한 본인 기기만 (서버 규칙으로 막음)
- 보관 기간 : 계정을 지울 때까지. 로그아웃해도 서버의 메모는 남아 다시 로그인하면 이어집니다

## 4. 계정 삭제
- 앱의 **설정 › 계정 › 계정 삭제**에서 바로 지울 수 있습니다(Mac · iPhone 같음).
- 지우면 서버에 있던 이 계정의 메모 · 사진과 계정 정보(이메일 · 이름)가 바로 삭제되고 되돌릴 수 없습니다. 각 기기 안의 메모는 그대로 남습니다.
- 보안을 위해 오래전에 로그인했다면 다시 로그인한 뒤 계정 삭제를 한 번 더 눌러 달라고 할 수 있습니다.

## 5. 서버와 국외 이전
- 서버 : Google Firebase (Google LLC) — Realtime Database 싱가포르 리전, 로그인은 Firebase Authentication
- 2 · 3의 정보는 보관 · 전송을 위해 국외(싱가포르 등 Google 데이터 센터)로 이전됩니다.
- 모든 전송은 암호화(HTTPS)됩니다.

## 6. 이용자의 권리
- 로그인 · 공유를 쓰지 않으면 어떤 정보도 서버로 가지 않습니다.
- 서버에 있는 내 정보의 열람 · 삭제를 요청할 수 있고, 계정은 앱에서 직접 지울 수 있습니다.

## 7. 문의처
- 개발자 : 1030kjk-sketch
- 문의 : 이 저장소의 Issues (https://github.com/1030kjk-sketch/galpi-memo/issues)

---

# Mewmo Privacy Policy (summary)

Applies to Mewmo for Mac, iPhone and Windows. Sign-in is optional.

- **On your device:** memos, images, drawings, settings and backups stay on your device. The lock password, photo text search results and past versions never leave the device. Face ID / Touch ID is checked by Apple; Mewmo never receives biometric data. No ads, analytics or tracking.
- **Share:** only when you share a memo or join with an invite code, that memo's text, images and drawings, the display name you enter, and a random anonymous ID are stored so people with the same code can edit together. When the last person leaves or permanently deletes it, the shared memo is deleted from the server.
- **Sign in with Apple / Google (Mac and iPhone):** only if you choose to sign in to sync your memos between devices. We receive your email address and name from Apple or Google (or Apple's private relay address), and store your memos (text, images, drawings, names, colors, order) under your account. Used only for sync; visible only to you; kept until you delete your account. Signing out keeps them on the server.
- **Delete your account:** Settings › Account › Delete Account in the app. This immediately deletes your memos, images and account data (email, name) from the server. Memos on your devices remain.
- **Servers:** Google Firebase (Realtime Database, Singapore region; Firebase Authentication). Data is transferred over HTTPS and stored outside Korea.
- **Contact:** the Issues page of this repository.
