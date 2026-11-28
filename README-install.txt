N5 일본어 열차 퀴즈 — 아이폰 설치 방법

이 폴더는 아이폰 Safari에서 "홈 화면에 추가"로 설치하는 웹앱(PWA)입니다.
설치하면 앱 아이콘이 생기고, 전체 화면으로 열리며, 한 번 연 뒤에는 인터넷 없이도 동작합니다.
아이폰에 설치하려면 이 폴더를 https 주소로 올려야 합니다. 아래는 무료인 GitHub Pages 방법입니다.

[1] 인터넷에 올리기 (PC에서, 처음 한 번)
  1. https://github.com 에 가입하고 로그인합니다.
  2. 오른쪽 위 + → New repository → 이름(예: n5-train) 입력 → Public 선택 → Create repository.
  3. 새 저장소 화면에서 "uploading an existing file"을 누르고,
     이 폴더 안의 파일 8개(index.html, sw.js, manifest.webmanifest, 아이콘 png 4개, 이 txt)를 끌어다 놓은 뒤 Commit changes.
  4. Settings → Pages → Branch를 main, 폴더를 / (root)로 고르고 Save.
  5. 1~2분 뒤 같은 화면 위쪽에 주소가 나옵니다. 예: https://아이디.github.io/n5-train/

[2] 아이폰에 설치
  1. 아이폰 Safari로 위 주소를 엽니다. (Chrome 등 다른 브라우저 말고 Safari 권장)
  2. 아래쪽 공유 버튼(네모에 위쪽 화살표) → "홈 화면에 추가" → 추가.
  3. 홈 화면의 "N5 열차" 아이콘으로 실행합니다.

[알아 두기]
  - 오답 노트·즐겨찾기·최고 기록은 아이폰 앱 안에 따로 저장됩니다.
    Claude 링크 버전에서 쌓은 기록은 옮겨 오지 않아요.
  - 발음 듣기는 아이폰에 들어 있는 일본어 음성을 씁니다.
    소리가 안 나면 설정 → 손쉬운 사용 → 콘텐츠 말하기 → 음성 → 일본어 음성을 받아 두세요.
    무음 모드 스위치가 켜져 있어도 소리가 안 날 수 있어요.
  - 게임을 고쳐서 다시 올릴 때는 sw.js 맨 위 VERSION 값(n5-v1)을 n5-v2처럼 바꿔야
    아이폰에 새 버전이 반영됩니다. 앱을 한 번 열었다가 닫고 다시 열면 바뀝니다.
  - 한자 획순 데이터: KanjiVG (https://kanjivg.tagaini.net) © Ulrich Apel, CC BY-SA 3.0.
