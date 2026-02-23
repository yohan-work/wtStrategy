# WORK.md - Team Board (Dummy Data)

> Sprint/Week: 2026-W09
> Last Updated: 2026-02-23 09:30 KST
> Team: Atlas Web Team
> Team Goal: "결제 안정화 + 검색 품질 개선 + 접근성 빠른 수정"
> Release Target: 2026-02-27 (Fri) 18:00 KST

---

## Team Members
- @Yohan (Frontend / Release coordination)
- @Yohan2 (Backend / Search API)
- @Yohan3 (Frontend / QA & Accessibility)
- @Yohan4 (Infra / CI-CD support)

---

## Shipping This Week (이번 주 배포 대상)
- [ ] 결제 실패 재시도 로직 추가 — @Yohan2
  - Priority: P1
  - PR: #842 (Draft)
  - QA Owner: @Yohan3
  - Risk: PG 응답코드 케이스 누락 가능성

- [ ] 검색 오타 허용 개선(초성/유사어) — @Yohan2
  - Priority: P1
  - PR: -
  - Depends on: 검색 사전 최신본

- [ ] 주문 완료 페이지 접근성 라벨 보강 — @Yohan
  - Priority: P2
  - PR: #851
  - Scope: aria-label / role / focus 이동

- [ ] 관리자 필터 UI 반응속도 개선 — @Yohan3
  - Priority: P2
  - PR: #849
  - Notes: 디바운스 300ms 적용 예정

---

## In Progress (진행 중)
- [ ] 주문 상세 API 응답 구조 통일 — @Yohan2
  - Status: 구현 70%
  - PR: #846
  - 메모: null 필드 처리 규칙 백엔드/프론트 합의 필요

- [ ] 결제 오류 로그 대시보드 컬럼 정리 — @Yohan
  - Status: 구현 60%
  - PR: #844
  - 메모: timestamp timezone 표시 방식 확인 중

- [ ] 스모크 테스트 체크리스트 업데이트 — @Yohan3
  - Status: 문서 초안 완료
  - Link: `/docs/release-smoke-checklist.md` (dummy)
  - 메모: 모바일 결제 플로우 항목 추가 예정

---

## Blocked (막힘 / 의사결정 필요)
- [ ] PG사 샌드박스 계정 권한 부족 — @Yohan2
  - Since: 2026-02-22
  - Blocked by: 외부사 권한 승인 대기
  - 영향도: 결제 실패 재시도 QA 불가
  - Next Action: 2/24 10:00 재문의, 회신 없으면 임시 Mock QA 진행

- [ ] 검색 사전 최신본 미전달 — @Yohan / @Yohan2
  - Since: 2026-02-21
  - Blocked by: 데이터팀
  - 영향도: 검색 개선 정확도 검증 지연
  - Next Action: 오늘 14:00 슬랙 리마인드

- [ ] 운영 배포 창구 승인 대기 — @Yohan4
  - Since: 2026-02-23
  - Blocked by: 운영팀 배포 윈도우 확정 필요
  - 영향도: 금요일 18:00 배포 시간 변동 가능
  - Next Action: 11:00 운영팀 sync

---

## Next Up (다음 우선순위)
- 주문 취소 로그 추적 이벤트 추가
- 검색 결과 empty-state 개인화 문구 테스트
- 에러 코드 매핑 문서 정리 (`ERROR_CODE_MAP.md`)
- 관리자 페이지 테이블 정렬 상태 유지

---

## Shipped (완료 / 배포됨)
- [x] 로그인 실패 에러 메시지 통일 — @Yohan3 (2026-02-20 / PR #833)
- [x] 비밀번호 재설정 메일 템플릿 문구 수정 — @Yohan (2026-02-20 / PR #835)
- [x] 검색 결과 empty-state 문구 개선 — @Yohan2 (2026-02-21 / PR #838)
- [x] 결제 오류 토스트 중복 노출 방지 — @Yohan (2026-02-22 / PR #840)

---

## QA Focus (이번 주 QA 집중 포인트)
- 결제 실패 → 재시도 → 성공 전환 시 토스트/로딩 상태
- 모바일 Safari 주문 완료 페이지 포커스 이동
- 검색 오타 입력 시 응답 속도 및 결과 품질
- 관리자 필터 조건 변경 시 API 중복 호출 여부

---

## Decisions (결정 사항)
- 2026-02-23: 이번 주는 신규 기능보다 안정화 우선 (P1/P2만 배포)
- 2026-02-23: UI polish는 hotfix가 아닌 다음 배포로 이월
- 2026-02-23: PG QA 막힘 지속 시 Mock 기반 선검증 후 실제 QA 재확인

---

## Team Rules (운영 규칙)
1. 회의 시작 전 각자 3분 동안 문서 업데이트
2. 진행률 퍼센트보다 "무엇이 남았는지"를 적기
3. 막힌 항목은 `Blocked`로 옮기고 영향도 기록
4. 완료 기준은 "PR 머지 + 배포(or 배포 승인 완료)"
5. 회의에서는 문서 낭독보다 의사결정 중심으로 진행

---

## Standup Script (시뮬레이션용)
- 어제 한 일:
- 오늘 할 일:
- 막힌 점:
- 도움이 필요한 사람: