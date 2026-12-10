# 지침: 01 MEMORY 카드 게임 — 학년별 단어 200개 구현 (Build)

## 할 일
`memory/spec.md`(승인된 계획)를 **그대로** 구현한다.

## 사용자 승인 (2026-12-10)
사용자가 spec.md 8장 질문 9개 모두 **"권장대로"** 승인했다. 즉:
1. 기존 학생 기록: **A안** — 학년으로 옮기기 (3-1·3-2 → 3학년, 4-1·4-2 → 4학년, 큰 값)
2. 뽑기 방식: **C안 단어 더미** (50개를 다 본 뒤 반복, 바로 앞 판 단어 피하기)
3. 다시하기: **새 단어**
4. 헷갈리는 묶음(3-4): **넣기** (한 판에 함께 안 나오게)
5. `make` 빼기, `jump` 뜻 "점프하다", `sit` 이모지 🧘: **그대로 적용**
6. 단어 목록 200개: **spec.md 표 그대로** (바꿀 단어 없음)
7. 카트리지 색: 3학년 노랑 · 4학년 코발트 · 5학년 빨강 · 6학년 밤색
8. 그림 파일: 이번 작업에서 만들지 않음
9. Apps Script 다시 배포: README 안내로 처리 (코드는 5-4대로)

## 작업 범위 (반드시 지킬 것)
- 고치는 파일: spec.md 6장의 표에 있는 것만 —
  `memory/words.js`, `memory/index.html`, `memory/apps-script/Code.gs`, `memory/README.md`, `memory/images/그림_넣는_방법.txt`
- 고치지 않는 것: `memory/spec.md`, `memory/instructions/`, `memory/config.js`, `memory/music/`, `memory/` 밖의 모든 파일.
- `memory/review.md`는 Review 단계가 쓴다. 이번에 만들지 않는다.
- git 커밋·푸시하지 않는다. 브랜치를 바꾸지 않는다.

## 지킬 것
- 디자인은 `design/DESIGN.md`와 지금 `memory/index.html`의 스타일을 그대로 유지한다(새 이모지 아이콘을 UI에 넣지 않는다; 단어 카드의 임시 이모지는 예외).
- 레벨 규칙·점수·시간·미리 보기·+2초·순서대로 진행·연습 모드·`?nick&practice&sfx&bgm` 처리는 바꾸지 않는다.
- 기존 동작(그만 버튼의 게임 안 확인창, 레벨 선택 화면, 카드 배치 계산 `layout()`, 소리)을 깨뜨리지 않는다.
- 단어 표는 spec.md 2-3~2-6에서 **정확히** 옮긴다(철자·뜻·이모지·품사). 옮긴 뒤 node 스크립트로 spec 7-1 항목(4×50, 영어 철자 중복 없음, 이모지 중복 없음, 학년 안 한글 뜻 중복 없음, 길이 제한, `WORD_APART`의 단어가 모두 같은 학년 목록에 있음)을 확인한다. node가 없으면 PowerShell로 확인한다.
- 이 기기 저장(localStorage)과 서버 전송이 실패해도 게임이 멈추지 않게 try/catch를 유지한다.

## 확인 (끝내기 전에)
- 로컬 서버로 직접 열어 본다: `powershell -NoProfile -ExecutionPolicy Bypass -File C:\1114\.claude\serve.ps1 -Root C:\1114\card-lab1 -Port 8767` 를 백그라운드로 띄우고 `http://localhost:8767/memory/?nick=test` 를 브라우저 도구(있으면)나 fetch로 확인한다. 끝나면 서버를 끈다.
- 콘솔 오류가 없는지, 학년 4개가 보이는지, 레벨 1 게임이 시작되는지, 같은 학년을 여러 번 시작했을 때 단어가 바뀌는지.

## 보고
끝나면 다음을 짧게 보고한다: 파일별로 바꾼 것, 단어 데이터 확인 결과, 직접 열어 본 결과, spec과 다르게 한 것(있다면 이유).
