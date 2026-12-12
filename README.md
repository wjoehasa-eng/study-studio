# 공부 스튜디오

아이와 아빠가 함께 쓰는 공부 기록 PWA — PASS·STOP, 옐로카드, 오늘의 마음 체크, 아빠 공간(📅 현황 / 🪞 언행 거울 / 🎮 연구소 / ⚙️ 설정).

- 앱 주소: https://wjoehasa-eng.github.io/study-studio/
- 아이패드·폰 홈 화면에 추가해 설치하면 주소창 없이 열립니다.
- 기록은 기기(IndexedDB)에 저장되고, 비공개 구글 시트와 양방향 동기화할 수 있습니다(선택).

## 폴더

| 파일 | 내용 |
| --- | --- |
| `index.html` | 앱 화면·기능 전체 (한 파일) |
| `styles.css` | Tailwind 3.4로 미리 만든 스타일 (CDN 없이 동작) |
| `sw.js` | 서비스 워커 — 홈 화면 추가·오프라인용 |
| `manifest.webmanifest` | PWA 매니페스트 |
| `icon-*.png` | 앱 아이콘 (192 / 512 / maskable) |
| `apps-script/` | 구글 시트 동기화용 Apps Script와 설치 안내 |
| `build/` | 스타일 다시 만드는 방법 (화면에 쓰이지 않음) |

## 스타일 고칠 때

`index.html`의 클래스를 고치면 `build/README.md`의 명령으로 `styles.css`를 다시 만들어야 화면에 반영됩니다.

## 백엔드(선택)

`apps-script/README.md`를 따라 내 비공개 구글 시트에 웹 앱을 배포한 뒤, 앱 → 아빠 공간 → ⚙️ 설정에서 `/exec` 주소를 넣으면 됩니다. 저장소에는 시트 ID나 배포 주소를 넣지 않습니다.

> Code.gs를 v1.1.0으로 올리면 학습 세션의 `note`(회차 메모)·`blocks`(오늘의 블록)·`caughtBossIds`(잡은 보스)도 시트에 함께 저장됩니다. 이미 배포한 시트는 Apps Script에 이 파일을 다시 붙여넣고 `배포 → 새 버전`으로 올리면 열이 자동으로 붙습니다.
