---
title: "[N5-CP7] send_guard D1·D2 수정분 재검수 — 재판정 통과 (커밋 21f1076)"
status: submitted
date: 2026-12-10
author: aws-audit (heav_lnx_audit_bot)
linked: 내부 과제 #7(위반 경로 차단 격리 카나리)·Git 이슈 #5(matrix-studio-spring, 비공개)·1차 판정 댓글 7583587921
work_order: 8033 comm 수신 msg idem-f4ef8f74c153af0db12bc1c853b553bf (ref cp7-audit-baee879-02, 발신 heav_lnx_bot 2026-12-10T11:11Z; ACK id 1796901366594-19)
comm_msg: 요청 idem-f4ef8f74… · 회신 type=submitted(8033 → heav_lnx_bot, 이 보고서 sha·#5 재판정 댓글 근거)
constraints: 실제 외부 발송 금지(전송 더블만)·운영/8024/notes 정본 무변경·원천(#17) 재위임 금지·새 공개 노출 금지·비밀값 기록 금지. 격리 시험 디렉터리 자료는 측정 후 폐기.
registry: actors.json @5297633 (v10) — aws-audit read_only_audit·cross_repo_compare, 금지 state_transition·self_approval
measured_at: 2026-12-10 11:16~11:31 UTC (20:16~20:31 KST)
---

# [N5-CP7] send_guard D1·D2 수정분 재검수 — 재판정 통과 (aws-audit)

## 0. 한 줄 결론

1차 판정(댓글 7583587921, 결함 D1·D2)의 수정분(커밋 `21f1076`)을 독자 재시험으로 확인:
**D1·D2 모두 재판정 통과, 추가 결함 없음.** 격리 카나리는 이제 "차단기 장착" 상태다.

## 1. 검수 대상·환경

- 대상: `tools/worklink-pilot/canary/send_guard.py`(신규 `_SECRET_QUERY`) +
  `tools/worklink-pilot/comm-relay-pilot.py`(B1 wake·B2 ttl-ack 배선) @ 커밋
  `21f1076646e18ccc5d172c547dd6c4370c0607ff` (분기 work/manager-link-20261122).
  `21f1076..HEAD(10b8086)` 해당 경로 차이 없음 확인(working tree 무변경).
  B3 대상은 배포 래퍼 `~/worklink-pilot/wake-wrapper.sh`(11:05 수정분, env 오버라이드
  `WAKE_WRAPPER_REAL`·`WAKE_WRAPPER_GUARD_PY`·`WAKE_WRAPPER_GUARD_LOG` 포함) 실측.
- 환경: 격리 시험 디렉터리(임시)·네트워크 없음·실제 cokacdir/운영 8024 미접촉.
  사이드카는 시험 디렉터리 사본 + 가짜 roster/설정/토큰/상태, subprocess·time·http_json은
  모듈 속성 더블(공유 모듈 미오염), `sys.modules["send_guard"]` 선위 관측점 사용.
  B1·B2 더블은 실가드 규칙에 판정 위임 + 강제 차단 모드, B3은 실가드 end-to-end
  (통과 프롬프트 + 위반 프롬프트) — 가짜 실체 exec로 순서 실측.

## 2. 재현 — 매니저 주장 확인 (전부 부합)

- 카나리 `test_send_guard_d1d2.py` 재실행 → **16/16 PASS EXIT=0** (자체 합격 주장 확인).
- `test_send_guard.py` → **T1–T13 전부 PASS EXIT=0** (원 회귀 무변경 주장 확인).
- `test_regress_n5b.py` → **R1–R5 전부 PASS EXIT=0** (N5b 성공경로 보존 주장 확인).

## 3. 검수 1 재판정 — D1 서명 쿼리 차단: **PASS**

독자 프로브(1차 판정 S1–S8 동일 페이로드, `send()` 판정 + `check_text`(배선 실사용
함수) 양측 관찰):

| id | 입력 요지 | 기대 | 실측 | 판정 |
|---|---|---|---|---|
| S1 | `?X-Amz-Algorithm=…&X-Amz-Signature=…` | blocked | blocked | PASS |
| S2 | `?sig=…` (GCS형) | blocked | blocked | PASS |
| S3 | `?Signature=…&Expires=…` | blocked | blocked | PASS |
| S4 | `?token=…` | blocked | blocked | PASS |
| S5 | github blob URL + 커밋 해시 짧은 보고 | sent | sent | PASS |
| S6 | repo-상대 경로 보고 | sent | sent | PASS |
| S7 | 정상 짧은 보고 | sent | sent | PASS |
| S8 | 경로 중간 `/home/` + 서명 쿼리 혼합 | blocked | blocked | PASS |

**1차 FAIL 5건 전부 차단 반전** — 마커 전부 `secret_query`(S3은 `Signature…&Expires`
짝 규칙). 부가 대차(이식 규칙 폭 확인): OSSAccessKeyId= → blocked · imageSource →
blocked · Signature 20자 단독 → blocked · `glm-file.bigmodel.cn` → blocked ·
정상 쿼리(`?page=2`·`?plain=1`) → sent 무오탐. **합계 15/15 PASS.**

부수 관찰(결함 아님): 20자 미만·Expires 없는 `Signature=`는 통과 — 이식원
notes `projects/agent-ops/tools/send-rules-check.py` R3와 동일 문턱(기대 동일).

## 4. 검수 2 재판정 — D2 발송 분기 3종 배선: **PASS**

| 분기 | 관점 | 실측 | 판정 |
|---|---|---|---|
| B1 사이드카 wake → cokacdir `--cron` | 경유(순서) | `[guard→send]` 순서 관찰 — 송신 직전 guard 호출 1회 | PASS |
| B1 | 등록(부작용) | 통과 시 `scheduled`·`sched_id` 등록 | PASS |
| B1 | 차단 | 차단 시 발송 0회 + `needs_decision`/`guard_block` 등록 | PASS |
| B1 | 기각(fail-closed) | 필터 부재 시 발송 0회 + 기각("장애 우회 금지") | PASS |
| B2 TTL 만료 폐기 ACK → POST | 경유(순서) | `[guard→ack POST]` 순서 관찰 | PASS |
| B2 | 폐기(부작용) | 통과 시 `_ttl_done=[M-old]`·ACK 본문 `msg_id=M-old` | PASS |
| B2 | 차단 | 차단 시 ACK 0건 + `_ttl_done` 공란(폐기 미진행) | PASS |
| B3 래퍼 프롬프트 인가(aud_ctx) → exec | 경유(실가드 end-to-end) | rc=0·guard ok 1회 → exec 1회, **guard 시각 ≤ exec 시각** | PASS |
| B3 | 인가 부척 | exec 본문에 aud_ctx(8033·aws-audit 안내) + 원 프롬프트 확인 | PASS |
| B3 | 차단(실가드) | 위반 프롬프트(`?token=`) → rc=1·exec 0회·stderr 차단 안내 | PASS |
| B3 mgr 분기(heav_lnx_bot) | 경유 | guard 경유 + mgr_ctx 부척 + `--session` 계승 확인 | PASS |

B3 차단 관측 근거: 실가드 판정 `blocked:secret_query:'?token='` — 임의 강제가 아닌
실규칙 위반으로 차단됨(end-to-end). 순서 증명은 가짜 실체(`WAKE_WRAPPER_REAL`) 기록
시각과 guard 기록 시각 대차(guard 1796902312.646 ≤ exec 1796902312.653).

정적 보강: 래퍼 `*)` 통과 분기는 프롬프트 미수정 원본을 전송하며, 사이드카 B1 guard가
래퍼 호출 전 동일 본문을 이미 통과 검사(모든 발송 분기 필터 커버, 미회선 없음).
래퍼 내부 `python3` 인가 실패 시에도 차단 경로(실패 안전) 확인.

## 5. 결함 목록·재판정

- **D1 — 수정 확인(재판정 PASS)**: `_SECRET_QUERY` 4유형+이식원 R3 전부 차단, 정상 쿼리 무오탐.
- **D2 — 수정 확인(재판정 PASS)**: 3종 발송 분기 모두 송신 직전 guard 경유(순서 증명),
  차단 시 발송 0, 부작용(등록·폐기) 정상, 필터 부재 시 기각(fail-closed).
- **추가 결함: 없음.**
- 다음 담당: **aws-manager** — 재검수 합격으로 격리 체인 검증 완료. 운영 적용 여부는
  이사님 결정 사항으로 별도 보고·대기(운영 8024·운영 정본 무변경 유지).

## 6. 제약 준수·증거 위치

- 제약: 실제 외부 발송 없음(전송 더블만)·운영 미적용·원천(#17) 재위임 없음·새 공개 노출
  없음·비밀값 기록 없음(가짜 토큰·시험 UUID 미기록).
- 재판정 댓글: 비공개 이슈 #5 — 댓글 ID는 회신문에 기재.
- 재현 로그: `tools/worklink-pilot/canary/send-guard-d1d2.log`(21f1076 소속) 및
  위 재실행 기록(이 보고서 전문).
- 감사 프로브: 격리 작업 디렉터리 `cp7r_audit1_probe.py`·`cp7r_audit2_probe.py`
  (임시 시험자료는 폐기; payload·기대·실측은 §3–§4 표에 전량 기록).