# 날짜 맞추기 사이트 배포 방법

참여자는 아무 계정도 필요 없습니다. 아래 작업은 주최자 1명만 합니다. git은 쓰지 않습니다.

## 1. Firebase에 저장소 만들기 (Google 계정 필요)

1. https://console.firebase.google.com 접속 → 프로젝트 추가 → 이름 입력 → 만들기 (Google 애널리틱스는 꺼도 됨)
2. 왼쪽 메뉴 Build → Firestore Database → 데이터베이스 만들기
   - 위치: asia-northeast3 (서울)
   - 모드: 프로덕션 모드
3. Firestore 화면의 "규칙(Rules)" 탭 → 내용을 모두 지우고 `firestore.rules` 파일 내용을 붙여넣기 → 게시
4. 프로젝트 개요 옆 톱니바퀴 → 프로젝트 설정 → "내 앱"에서 웹(</>) 아이콘 → 앱 이름 입력 → 등록
   - Firebase Hosting 체크는 하지 않음
5. 화면에 나오는 `firebaseConfig = { ... }` 값 6개(apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId)를 복사

## 2. index.html에 설정 붙여넣기

메모장 등으로 `index.html`을 열고 아래 부분의 빈 따옴표에 위에서 복사한 값을 넣고 저장합니다.

```
const FIREBASE_CONFIG = {
  apiKey: "",
  ...
};
```

apiKey는 공개돼도 되는 값입니다. 접근 제한은 3단계에서 넣은 규칙이 담당합니다.

## 3. 사이트 올리기 (Netlify Drop)

1. https://app.netlify.com/drop 접속
2. `index.html`이 들어 있는 폴더를 통째로 끌어다 놓기
3. 바로 `xxxx.netlify.app` 주소가 생김
4. **반드시 가입(무료) 후 사이트를 claim 할 것.** 로그인 없이 올린 사이트는 claim 하지 않으면 1시간 안에 삭제되고, 그 전까지는 임시 비밀번호가 걸려 있음
5. 이 주소를 참여자에게 공유

수정할 때는 Netlify 사이트 화면의 Deploys 탭에 고친 폴더를 다시 끌어다 놓으면 됩니다.

## 알아둘 점

- 링크를 아는 사람은 누구나 입력할 수 있고, 같은 이름을 쓰면 남의 응답을 고칠 수 있습니다 (when2meet과 같음). 삭제는 규칙에서 막아 두었습니다.
- 응답을 지우거나 이름을 정리하려면 Firebase 콘솔 → Firestore → `people` 컬렉션에서 직접 지우면 됩니다.
- 설정을 넣기 전에 열면 "Firebase 설정 전" 표시가 뜨고, 그 브라우저에만 저장됩니다.
