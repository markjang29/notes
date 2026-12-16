# [spec] 매트릭스화 규격 v1.0 — 확정 (RELAY-49 §6 안건 1~8, 이사님 2026-12-16 승인 "권장대로")

- jira: RELAY-52 (본 spec) / RELAY-49 (상위 파이프라인 설계)
- 정본: 이 문서(notes-registry). req.md는 요구사항 원문.
- 승인: 이사님 2026-12-16 채팅 결정 — **1-B · 2-B · 3-B · 4-B · 5-B · 6-B · 7-B · 8-C** 일괄.
- 승인 재료: reports/relay49-resume-2026-12-16.md §6 (matrix-home, commit bf76f0d) — 각 안건 배경·근거(6봇 의견서
  2026-08-25 + 2026-12-16 실측 구멍 ①capsule=null 26건 ②verification 미기입 ③self-contained fixture 부재).
- 구현 담당: zcode(SE)·매니저 발주 — 2026-12-16 현재 8-C만 codex_dev_1(본 세션)이 1차 구현 완료(§8).

## 0. 한 줄 그림 (ELI5)

승인보드는 지금 "점심 메뉴 추천 포스트잇"만 붙는다. 이 규격은 포스트잇에 **레시피 카드**(셋 단위)를 붙이고,
**감인 도장**(불변 manifest+digest)으로 위조를 막고, **조리 실습 기록**(채팅 3회·이미지)을 **정액 주방**(비용 상한)
안에서 만들어, **자동문 잠금**(상태기)을 통과한 것만 **냉동 캡슐**(필수 캡슐)로 포장해 내보내는 구조다.

## 1. 승인 단위 = 셋(레시피) [1-B]

- 승인·발행의 기본 단위는 **셋(set)**: 월드+캐릭터+로어북+모듈(+모델 세팅) 4~5종을 1건으로 묶는다.
- 셋을 이루는 각 자산은 개별 sha256로 식별되며, 셋 승인 시 구성 전 자산에 근거가 부여된다.
- 검증 비용 1/4~1/5 (안건 근거). 단독 자산 승인은 폐지하지 않되 셋 승인이 표준 경로.
- 계약: 셋 정의는 `set_id = sha256(정렬된 구성 자산 sha256 목록 + 조합 버전)`.

## 2. dossier 봉인 = 불변 manifest + digest + append-only 이벤트 [2-B]

- 셋 단위 dossier는 7요소 표시(제안 v0)를 넘어 **봉인**된다:
  - `manifest`: 구성 자산별 sha256·byte·역할(world/character/lore/module/model) — 생성 후 불변.
  - `digest`: 단계 산출물마다 해시 기록, 전 단계 digest가 다음 단계 입력에 연결(해시 체인).
  - `events`: append-only 이벤트 로(단계 전이·판정·발행). 덮어쓰기·역순 삽입 불가.
- 위조·덮어쓰기 차단 — audit·codex_dev_1·2 공통 의견 채택.

## 3. 열람 시점 = 완성만 승인 + draft 열람 카드 [3-B]

- 승인 판정은 **완성 dossier에만** 내린다. 시안(draft)은 별도 **열람 카드**로만 허용:
  1회 채팅 수준 시안으로 조기 방향 확인 — 비용 투입 전 감지(scenario 의견).
- draft 열람 카드는 승인 이력을 만들지 않는다(상태기에서 REVIEWED 미달 상태 그대로).

## 4. 활용도 = 수요 명세 매칭, 승인요건 제외 [4-B]

- 활용도 점수는 공급측 자동 산출·승인 요건화하지 않는다(근거 없는 점수 배제 — rpg·scenario).
- 소비자(작품팀) **수요 명세(demand spec)** 매칭: 필요한 역할·태그·성격 키워드 ↔ 셋 메타데이터.
- 활용도는 **정렬·발견 도구로만** 사용 — 승인·발행 게이트에는 어떤 점수도 들어가지 않는다.

## 5. 비용 상한 = 정액 [5-B]

- 채팅 실사: **3회 배치 자동화, 재시도 1회**로 고정(채팅 1건당 최대 2회 실행).
- NAI 이미지: **무료 조건 고정 — ≤1MP 해상도·≤28스텝·1장**.
- 유료 조건 해제는 이사님 명시 승인 시만(asset_agent 의견). 초과 시 해당 단계 거부(§6 상태기가 강제).

## 6. 순서 강제 = 단일 상태기 + 열거형 전이 [6-B]

```
SOURCE → RISU → CHAT3 → GATE → NAI → UTILITY → SEALED → REVIEWED → APPROVED → RELEASED
```

- 셋은 단일 상태기 위에서만 진행 — 규칙 문서가 아니라 **코드가 거부**한다.
- 각 전이는 (직전 단계 산출 digest 일치 + 단계별 계약 충족)을 요구: **전 단계 digest 불일치 시 다음 단계·승인 API 거부**.
- 단계 뜻: SOURCE(원본 확보) → RISU(리수 세팅·주입) → CHAT3(3회 실사) → GATE(하드게이트 검사) →
  NAI(이미지·§5 상한) → UTILITY(활용도·수요매칭 산출 — 승인요건 아님) → SEALED(§2 봉인) →
  REVIEWED(draft 열람 완료·이사님 열람 가능) → APPROVED(이사님 승인) → RELEASED(발행).

## 7. release 캡슐 필수 [7-B]

- **자산 승인 release는 capsule 필수**: 삼중보관(ADR-0005) 3본 — risu-native-harness / semantic projection /
  self-contained fixture — 중 최소 캡슐 참조+SHA(`capsule = {path, sha256}`) 없으면 발행 거부.
- 설계·배포 승인 카드는 종전대로 capsule 없이 허용(현행 releases.ndjson 26건 = 전부 설계승인, capsule=null 정상).
- 2026-12-16 실측 구멍 ①의 구조적 해소 — release_publisher의 decision 경로에 fulltext_ref 캡슐 연결이
  이미 동작함(8-C 등록 카드가 fulltext_ref를 싣고 승인되면 capsule이 자동 첨부됨).

## 8. 승인카드 등록 경로 [8-C 먼저 → B 통합]

- **8-C(구현 완료 2026-12-16)**: 8005 approval-board에 `POST /api/waiting-card` 신설 —
  라우터 트리거(리수 매니저 각성·텔레그램 발신) **없이** 대기카드 등록. 외부 발신 0.
  - PR #1(c8ef09b→4b87c84) + 대형 캡슐 결함 수정 PR #2(→d21a0b7, 200KB 열람 cap과 저장 검증 분리).
  - 테스트 9건(tests/test_waiting_card.py) 전부 통과. 8005 최소 재시동 2회(배포 승인 범위).
  - 첫 등록: `asset-wait-witchcure-a001-001`(Witchcure A001, pending) — fulltext 캡슐 첨부.
- **8-B 통합(후속)**: 캐노니컬 MatrixIngressEnvelope(파서 산출·재현입력 포함)로 등록을 통일한다.
  본 규격(§1~§7) 확정으로 전제가 풀렸으므로 구현 가능 — 매니저 발주 후 착수. 8-C는 8-B의 하위 호환 경로로 유지.

## 9. 구현 계획 (1차 뼈대까지 실행 완료 표기)

| # | 작업 | 산출 | 상태(2026-12-16) |
|---|---|---|---|
| 1 | 대기카드 등록 API(8-C) | approval-board PR #1·#2, 배포 | ✅ 완료 |
| 2 | 첫 대기카드 등록(3단계) | asset-wait-witchcure-a001-001 | ✅ 완료(승인 대기) |
| 3 | 규격 문서 확정(본 문서) | notes RELAY-52/spec.md | ✅ 완료 |
| 4 | 상태기 뼈대(6-B)·비용 상한(5-B)·캡슐 필수(7-B) 라이브러리 | matrix_asset_agent `tools/matrix_release_state.py` + 테스트 | ✅ 뼈대 완료(미연계) |
| 5 | dossier manifest·digest 체인·append-only 이벤트(2-B) | 상태기 이벤트 저장소 | ◻ 뼈대 내 인터페이스만 |
| 6 | 8-B 캐노니컬 엔벨로프 등록 통합 | approval-board 확장 | ◻ 매니저 발주 대기 |
| 7 | 셋(레시피) 조립 도구(1-B)·수요 매칭(4-B) | preset_engine 연장 | ◻ 설계만 |
| 8 | 기존 서비스(8015·8004·8016) 상태기 연계 | 각 서비스 API 교체 | ◻ 별도 승인 필요(재기동 수반) |

- 뼈대(4번)는 **라이브러리+테스트까지만** — 운영 서비스 무변경(재기동 금지 경계 준수). 연계(8번)는
  별도 승인 후 각 서비스 담당에게 이관.

## 10. 첫 적용 사례 — Witchcure A001 (진행 중)

- `asset-wait-witchcure-a001-001`카드가 본 규격의 첫 실측 경로: 8-C 등록 → (이사님 승인 시)
  release_publisher `--stdin-decision` → capsule(semantic projection 883,931B, sha256 0ef1a670…) 자동 첨부 발행.
- 미보완 갭: self-contained fixture(삼중보관 3본 중 3본째)·inventory verification 필드 — §7 요건 충족을 위해
  발행 후 보완 작업 지시 필요(request_work 또는 별도 티켓).
