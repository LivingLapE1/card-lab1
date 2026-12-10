# 지침: 01 MEMORY 카드 게임 — 학년별 단어 200개 검증 (Review)

## 할 일
Build 단계가 구현한 변경을 **독립적으로** 검증하고 `memory/review.md`를 작성한다. 코드를 고치지 않는다. 문제를 찾으면 review.md에 적고 보고한다(고치는 것은 그 다음 단계).

## 기준
- 승인된 계획: `memory/spec.md` (사용자가 8장 질문 9개를 모두 "권장대로" 승인).
- 바뀐 파일(브랜치 `update-memory-wordbank`, 아직 커밋 전): `memory/words.js`, `memory/index.html`, `memory/apps-script/Code.gs`, `memory/README.md`, `memory/images/그림_넣는_방법.txt`. 변경은 `git -C C:\1114\card-lab1 diff` 로 본다. 바뀌기 전 상태는 `git show HEAD:memory/<파일>`.

## 작업 범위
- 쓰기: `memory/review.md` 만. 다른 파일은 고치지 않는다. git 커밋·푸시·브랜치 변경 금지.
- 테스트용 임시 파일은 `C:\Users\winte\AppData\Local\Temp\claude\da7199b01562cfc4\6ba2e9f5-21ba-4d69-984a-c77235210f8e\scratchpad\review\` 안에만 만든다.

## 확인할 것
1. **spec 7장 체크리스트 전부** (7-1 단어 데이터, 7-2 무작위 뽑기, 7-3 화면 태블릿 가로 1024×768·세로 768×1024, 7-4 메인 화면 START로 들어올 때, 7-5 기존 기록 이전, 7-6 Code.gs). 각 항목을 통과/실패/확인 못 함으로 표시하고 근거를 적는다.
2. **spec과 다르게 구현한 점 판단**: Build는 단어 더미 "다시 채우기" 규칙(spec 3-3의 2번)을 바꿨다고 했다 — spec대로 하면 50개를 다 보기 전에 반복되는 문제가 있어서, 더미가 비었을 때만 새로 채우도록 했다고 한다. 이것이 사용자가 승인한 목표("50개를 다 본 뒤 반복, 바로 앞 판 단어 피하기")에 맞는지 직접 시뮬레이션해 판단한다.
3. **회귀 없음**: 그만 버튼의 게임 안 확인창, 레벨 순서·연습 모드, 미리 보기, +2초, 소리 켜기/끄기, `?nick&practice&sfx&bgm`, `layout()` 카드 배치, 결과 창이 그대로 동작하는지.
4. **코드 문제**: 오류 처리(localStorage·네트워크 실패 시 멈추지 않는지), 예전 기록 이전이 여러 번 실행돼도 안전한지, 학생 이름 등 바깥 값이 화면에 그대로 HTML로 들어가지 않는지(textContent 사용), 쓸모없는 코드.
5. **범위**: `memory/` 밖이나 허용된 5개 밖의 파일이 바뀌지 않았는지.
6. Build가 남긴 메모도 판단해 적는다: `config.js`가 아직 "교사용_설치_안내.md"를 언급함(이번 범위 밖), 새로고침 안 한 예전 페이지의 반 순위, 단어 보기에서 그림 찾기 요청 250번, 좁은 화면(597px)에서 긴 단어 글자 11.1px.

## 실행 방법
- 로컬 서버: `powershell -NoProfile -ExecutionPolicy Bypass -File C:\1114\.claude\serve.ps1 -Root C:\1114\card-lab1 -Port 8768` 를 백그라운드로 띄우고 `http://localhost:8768/memory/?nick=review` 로 연다. 메인 화면 흐름은 `http://localhost:8768/#/login/student` 에서 구글 로그인 버튼(체험용, 비밀번호 없음) → 게임 선택 → 01 MEMORY → START. 끝나면 서버를 끈다.
- Build가 만든 테스트 스크립트를 참고할 수 있다(scratchpad의 `check_words.js`, `test_pick.js`, `compare.js`, `test_codegs.js`). 다만 그대로 믿지 말고 필요한 것은 직접 확인한다.

## review.md 형식
1. 결론 한 줄 (합칠 수 있음 / 고칠 것 있음)
2. 체크리스트 결과 표
3. 찾은 문제 — 심각도(꼭 고침 / 고치면 좋음 / 참고), 위치(파일:줄), 무엇이 어떻게 잘못되는지, 고치는 방법 제안
4. Build의 spec 변경(다시 채우기 규칙)에 대한 판단
5. 사용자(초등 교사)가 알아야 할 점 — 쉬운 말로

## 보고
끝나면 결론, "꼭 고침" 문제 목록, "고치면 좋음" 개수를 짧게 보고한다.
