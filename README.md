# 한국반칙축구리그연맹 (K-Foul Time)

경기 일정, 실시간 스코어, 순위표, 팀·선수 기록을 보는 반칙축구 리그 사이트입니다.
데이터는 Firebase Firestore에 저장되고, 관리자가 고치면 열려 있는 모든 화면에 바로 반영됩니다.

## 파일

- `index.html` 사이트 본체
- `firebase-config.js` Firebase 설정값 (직접 채워야 합니다)
- `firestore.rules` Firestore 보안 규칙 (콘솔에 붙여 넣습니다)

## 설정 순서

1. [Firebase 콘솔](https://console.firebase.google.com)에서 프로젝트를 만듭니다.
2. **Firestore Database**를 만듭니다. 프로덕션 모드, 위치는 `asia-northeast3`(서울)을 권장합니다.
3. **Authentication > 로그인 방법**에서 `이메일/비밀번호`를 켭니다. **사용자** 탭에서 관리자 계정을 하나 추가합니다. 이 비밀번호가 사이트의 관리자 비밀번호가 됩니다.
4. Firestore의 **규칙** 탭에 `firestore.rules` 내용을 붙여 넣고 이메일을 관리자 이메일로 바꾼 뒤 게시합니다.
5. **프로젝트 설정 > 내 앱**에서 웹 앱(`</>`)을 추가하고, 나온 설정값을 `firebase-config.js`에 입력합니다. `adminEmail`에는 3번의 이메일을 적습니다.
6. GitHub에 저장소를 만들고 이 폴더의 파일을 올립니다.
7. 저장소 **Settings > Pages**에서 `Deploy from a branch`, 브랜치 `main`, 폴더 `/ (root)`를 선택합니다.
8. Firebase **Authentication > 설정 > 승인된 도메인**에 `아이디.github.io`를 추가합니다.

## 사용법

화면 왼쪽 아래 `관리자` 버튼을 누르고 관리자 비밀번호를 입력하면 `관리` 탭이 열립니다. 팀, 선수, 경기를 추가하고 득점과 카드를 기록하세요.

## 참고

- 관리자 비밀번호는 코드에 들어 있지 않습니다. Firebase 인증이 확인합니다.
- 규칙 때문에 관리자 계정이 아니면 읽기만 가능합니다.
- 무료(Spark) 요금제의 읽기·쓰기 한도 안에서 쓰는 소규모 리그에는 충분합니다.
