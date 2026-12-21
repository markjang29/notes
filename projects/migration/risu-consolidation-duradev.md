# 리수 duradev 통합 완료 — 8013 → 8014 (2026-12-21, 홈서버오르카)

> 정본 기록. 오너 승인(12-21 채팅 "리수통합 스왑 진행해")으로 실행한 교통정리 결과.

## 배경

duradev에 리수 인스턴스 3세트가 병존했음(2026-12-18 리수 쪽 운영자가 WSL에서 이전 설치):

| 포트 | 정체 | 상태(12-21 기준) |
|---|---|---|
| **8014** | PocketRisu v1.12.0 fork (시스템 유닛 gmwin-pocketrisu) | **정본 — 8013 데이터 흡수 완료** |
| 8013 | 구운영 PocketRisu v1.9.0 (user 유닛 pocketrisu) | **정지·disabled**(트리·유닛 파일 제자리, 롤백 가능) |
| 6001 | haejeok-risuai 도커 스택(postgres+rustfs+risuai) | 별도 운영(리수 쪽 자체 스택) — 본 통합 무관 |

## 사전 검증(12-19)

- 저장구조 동일 확인: 둘 다 sqlite kv + `database/database.bin` 방식(8013 kv 37행 = database.bin 8.2M + dbbackup 20 + 캐릭터 이미지 15).
- 무정지 온라인 백업 → v1.12 사본 기동 실험: HTTP 200, kv 37행 무손실, 포크 테이블 3종 자동 초기화, 크래시 없음.

## 스왑 실행(12-21, 오너 승인)

1. 최종 무정지 백업: ext476 `/media/smlime21/ext476/snapshots/risu-swap-20261221/`
   (risuai-8013-final.db sha256 `2d9c0d18…`, 8014 교체 전 db `f985c270…`, 8013 save 전체)
2. 8013 정지(user 유닛 stop) → 포트 폐쇄·프로세스 종료 확인.
3. 8014 정지·DB 교체·재기동: 시스템 유닛이라 root 없이 정지 불가 → 프로세스 시그널 종료 후
   Restart=on-failure로 자동 재기동(새 pid 235929). 디스크 DB = 8013 최종본과 sha256 일치 확인.
4. 실측 판정: 8014 HTTP 200, kv 37행(= 8013 데이터 전량), database.bin·이미지 애셋 존재, 부트 로그 정상.
5. 8013 유닛 disable(유닛 파일·트리 보존 — 재enable로 롤백 가능).

## 롤백

8014 이상 시: `systemctl stop gmwin-pocketrisu`(root) 후 save/risuai.db를 스냅샷 risuai-8014-before.db로 복원.
8013 부활 시: `systemctl --user enable --now pocketrisu.service`.

## 남은 것

- 8014 포크의 데이터 조회 API는 비밀번호 잠금(설치자 = 리수 쪽 운영자) — 내용물(캐릭터·채팅) 화면 검증은 운영자 로그인 필요.
- 리수 쪽 운영자(aws-manager)에 통지 권장(8024 comm 발신은 오너 승인 후).
- haejeok 6001 도커 스택의 처치는 리수 쪽 운영자 판단.
