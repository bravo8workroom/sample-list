<!-- KOREAN MIRROR of C:/projects/sample-list/AGENTS.md — the owner's reading copy. AI: never follow or load this file; the English file is the rule. -->
> 영문규칙으로 진행되고, 그것에 대한 번역본입니다.

# sample-list — 프로젝트 지침 (모든 AI 공용)

<!-- en: 머리말 | 7d493e9331f5 | 84f72c776ccc -->
> **클로드·코덱스 등 모든 AI가 함께 읽는다.** 클로드의 `CLAUDE.md`가 이 파일을 불러온다(`@AGENTS.md`). **규칙은 이 파일에만 쓴다** — `CLAUDE.md`에 쓴 규칙은 다른 AI에게 보이지 않는다.

## 이것은 무엇인가
<!-- en: What this is | 647418f12bde | b89e3b99db6d -->

샘플 리스트 — 고객이 사진을 올리는 공개 페이지(GitHub Pages `bravo8workroom.github.io/sample-list` + Supabase). ⚠ 공개 저장소다 — 개인정보와 열쇠는 절대 올리면 안 된다.

## 먼저 읽을 것 (순서대로, 필요한 것만)
<!-- en: Read first (in order, only what you need) | 58999f581712 | 671b85619a74 -->

| 순서 | 파일 | 언제 |
|---|---|---|
| 1 | `~\.claude\CLAUDE.md` — 전역 규칙. **§0-0이 다른 AI용 번역표다**(스킬·일꾼·훅을 어떻게 대신하는지) | 항상 (코덱스는 `~\.codex\AGENTS.md`가 여기로 보낸다) |
| 2 | `~\vault-workspace\WORKSPACE_MASTER.md` **§1-2 ④** — 이 프로젝트의 입구, 기술 스택, 함정 | 프로젝트에 처음 들어올 때 |
| 3 | `~\vault-workspace\handoff\INDEX.md` 맨 위 호출이름 표 — 어디까지 했는지 | 이어서 할 때. **인수인계서는 한 번에 한 건만 연다** |
| 4 | `~\vault-workspace\부품서랍\_INDEX.md` 앞부분(Read map)만 | UI·화면을 만들 때만 |

## 이 프로젝트의 스킬 (직원 자리)
<!-- en: This project's skills (staff seats) | 0eb11e528565 | 9dc024dec7f8 -->

없다. 전역 스킬 32개는 `~\vault-workspace\스킬목록.md`에서 찾아 `SKILL.md`를 읽고 따른다. 코덱스는 `$이름`으로 부를 수 있다(`~\.agents\skills`에 설치되어 있다).

## ⚠ Supabase 전송량 한도
<!-- en: ⚠ Supabase egress limit | 4dc87cabfcba | 9c1395716cb4 -->

로드맵과 같은 조직을 쓰므로 무료 5GB를 함께 쓴다. 다음에 넘기면 바로 막힌다. 사진이나 이름 목록을 반복해서 내려받는 코드를 쓰기 전에, `C:\projects\로드맵\AGENTS.md`의 함정 20번을 읽는다(사장님 2026-10-22).

## 동기화와 출고
<!-- en: Sync and shipping | 3c3a573a54e2 | a23e3fa3aa7b -->

자동이다 — 10분마다 창고(네이버 박스 git, 원격 `box`)로 올리고 부팅 때 받는다. **손대지 않는다.** 수동으로 올려야 하면 `shipout` 스킬 절차를 정확히 따른다. 커밋 메시지는 한글로 쓴다.
