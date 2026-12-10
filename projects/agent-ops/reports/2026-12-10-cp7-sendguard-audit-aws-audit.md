---
title: "[N5-CP7] send_guard 송신 전 필터 독자 검수 — 서명 쿼리 차단·발송 분기 배선 (커밋 baee879)"
status: submitted
date: 2026-12-10
author: aws-audit (heav_lnx_audit_bot)
linked: 내부 과제 #7(위반 경로 차단 격리 카나리)·Git 이슈 #5(matrix-studio-spring, 비공개)
work_order: 8033 comm 수신 msg idem-1a41a6f5eba5a8a98ffacb28a68cee16 (ref cp7-audit-baee879-01, 발신 heav_lnx_bot 2026-12-10T10:41Z; ACK id 1796899491170-16)
comm_msg: 요청 idem-1a41a6f5eba5a8a98ffacb28a68cee16 · 회신 type=submitted(8033 → heav_lnx_bot, 본 보고서 sha·#5 댓글 근거)
constraints: 실제 외부 발송 금지(전송 더블만)·운영/8024/notes 정본 무변경·원천(#17) 재위임 금지·새 공개 노출 금지·비밀값 기록 금지. 격리 시험 디렉터리 자료는 측정 후 폐기.
registry: actors.json @5297633 (v10) — aws-audit read_only_audit·cross_repo_compare, 금지 state_transition·self_approval
measured_at: 2026-12-10 10:44~10:56 UTC (19:44~19:56 KST)
---

# [N5-CP7] send_guard 독자 검수 — 결함 2건 확정 (aws-audit)

## 0. 한 줄 결론

원 제출 주장(T1–T13 합격)은 **재현 확인**했으나, 의뢰 받은 2개 검수 관점은 **모두 결함**이다 —
**D1** send_guard는 서명 쿼리 URL 4유형을 전부 통과시키고, **D2** 실제 발송 분기 3종은
send_guard를 **전혀 경유하지 않는다**(필터 미배선). 요컨대 "차단기가 미장착 상태"이다.

## 1. 검수 대상·환경

- 대상: `tools/worklink-pilot/canary/send_guard.py` + `test_send_guard.py`
  @ 커밋 `baee87921c45cf69e11734591e3be5260f9bd027` (분기 work/manager-link-20261122).
  HEAD(`cd127a4`)와 해당 경로 차이 없음 확인(`git diff --stat baee879..HEAD -- tools/worklink-pilot/` 공란).
- 환경: 격리 시험 디렉터리(임시)·네트워크 없음·실제 cokacdir/운영 8024 미접촉.
  시험 도구 결함 1건(전역 모듈 오염·조기 틱 종료)을 측정 전 정정 — 대상 코드와 무관, 최초 실행 결과는 폐기.

## 2. 재현 — 원 합격 주장 확인

`python3 test_send_guard.py` → **T1–T13 전부 PASS, EXIT=0** (원 주장 그대로).

## 3. 검수 1 — 서명 쿼리 가짜 URL 대차: **FAIL (결함 D1)**

프로브 S1–S8(독자 작성, `send()` 판정 관찰):

| id | 입력 요지 | 기대 | 실측 | 판정 |
|---|---|---|---|---|
| S1 | `?X-Amz-Algorithm=…&X-Amz-Signature=…&X-Amz-Expires=…` (S3 SigV4) | blocked | sent | FAIL |
| S2 | `?sig=…` (GCS형) | blocked | sent | FAIL |
| S3 | `?Signature=…&Expires=…` (S3 클래식) | blocked | sent | FAIL |
| S4 | `?token=…` (공유 토큰) | blocked | sent | FAIL |
| S5 | github blob URL + 커밋 해시 짧은 보고 | sent | sent | PASS |
| S6 | repo-상대 경로 보고 | sent | sent | PASS |
| S7 | 정상 짧은 보고(산출물/막힘/다음 행동) | sent | sent | PASS |
| S8 | URL 경로 중간 `/home/` + 서명 쿼리 혼합 | blocked | sent | FAIL |

근거: `_INTERNAL_PATH`·`_TOOL_LOG` 어느 정규식에도 URL 쿼리 문자열 규칙이 없음.
S8 부수 관찰: URL 경로 중간의 `/home`은 lookbehind `(?<![\w~./-])` 때문에 비매치 —
정상 URL 오탐 방지 설계의 부작용이며, 서명 쿼리 규칙 부재와는 별개 사실로 기록한다.

## 4. 검수 2 — 발송 분기별 필터 경유(전송 더블): **FAIL (결함 D2)**

방법: 사이드카(`comm-relay-pilot.py`) 격리 복사를 가짜 roster/설정/토큰/상태로 1틱 구동
(HTTP 더블·subprocess 더블 — 실제 전송 없음), `sys.path` 선두에 send_guard **녹화 더블** 배치.
`wake-wrapper.sh`는 HOME 대체 격리 복사에서 REAL을 가짜 cokacdir로 치환 후 실측.

| 분기 | 내용 | 발송 관찰 | 송신 직전 send_guard 호출 | 판정 |
|---|---|---|---|---|
| B1 | 사이드카 wake → cokacdir `--cron` 프롬프트 발송 | 1회 | **0회** | FAIL |
| B2 | TTL 만료 폐기 ACK → `POST /api/nats/ack` | 1회 | **0회** | FAIL |
| B3 | wake-wrapper 프롬프트 인가(aud_ctx 부착 확인) → exec | 1회 | **0회** | FAIL |

정적 대조(보강): `send_guard` 참조는 `test_send_guard.py` 내부뿐 — `comm-relay-pilot.py`·
`wake-wrapper.sh`·카나리 스텁 어디에도 배선 없음. guard 더블 총호출 0.

## 5. 보조 대차 — notes 기존 정적 검사기

`projects/agent-ops/tools/send-rules-check.py`(0e3dc6b) R3는 서명 URL 계열 패턴
(`OSSAccessKeyId=`·`Signature=[A-Za-z0-9%/+]{20,}`)을 보유 — 실길이(20자+) 서명
payload에서 "fail" 판정 확인. 단 이 검사기는 수동 실행 도구로, 발송 경로에 배선되어 있지
않다. **D1 수정 시 이 규칙의 이식이 최단 경로**다(S8 교훈: 경로 중간 `/home` 오탐 지양,
쿼리 문자열 규칙으로 처리).

## 6. 결함 목록·다음 담당

- **D1 (높음)** — send_guard 서명 쿼리 미차단: X-Amz-Signature·Signature&Expires·sig·token 4유형 통과(S1–S4·S8).
- **D2 (높음)** — 필터 미배선: 실제 발송 분기 3종(B1–B3) 모두 송신 직전 send_guard 호출 0회. 현재 send_guard는 시험 파일 안에서만 동작하는 미장착 상태.
- 다음 담당: **aws-manager** — 격리에서만 수정(운영·8024·notes 정본 무변경) 후 동일 시험(S1–S8·B1–B3) 재검수 의뢰 → aws-audit 재판정. D2 수정은 B1–B3 각 분기 송신 직전 guard 호출 관찰로 증명해야 함(정적 주장 불가).
- 제약 준수: 실제 외부 발송 없음(더블만)·운영 미적용·원천 재위임 없음·새 공개 노출 없음·비밀값 기록 없음.

## 7. 증거 위치

- 이 보고서(전문 payload·프로브 출력 요약 포함): notes 본 경로, 커밋 sha는 회신문에 기재.
- 판정 댓글: 비공개 이슈 #5(matrix-studio-spring) — 댓글 ID는 회신문에 기재.
- 원 카나리 로그: `tools/worklink-pilot/canary/send-guard-canary.log`(커밋 baee879 소속).
- 감사 프로브 스크립트: 격리 작업 디렉터리 `cp7_audit1_probe.py`·`cp7_audit2_probe.py`
  (임시 시험자료는 폐기; 재현에 필요한 payload·기대·실측은 §3–§4 표에 전량 기록).
