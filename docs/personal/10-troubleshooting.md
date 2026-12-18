# 트러블슈팅 및 설계 결정

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

각 사례는 당시 기록을 재구성한 것입니다. 실제 운영 장애와 예방적 시험을 구분하며 아래 설명은 원본 Diff 전체 인용이 아닙니다.

## TS-01 S3 무응답 (#587)
문제: 업로드 슬롯이 저장소 요청 종료까지 점유. 해결: SDK 연결 5초·유휴 15초·최대 2회. Promise 대기만 종료하는 것과 실제 요청 종료는 다릅니다. 로컬 대역 HTTP 500, DB 행 없음, 슬롯 0, 다음 201. CI 1904 통과·3 SKIP. 실제 설정 put 36.125초 단일 관측, 전체 Deadline 아님. 실제 AWS Timeout 미검증. [후속 조사 #605](https://github.com/JminAILab/CatchU/pull/605).

## TS-02 Cookie 경쟁 (#308)
이전 Refresh Set-Cookie가 새 로그인 Cookie를 덮어쓸 수 있어 JS Generation만으로 부족. 공통 Web Lock으로 Refresh·로그인 완료·Logout 직렬화, Marker 및 Generation 재검사. 실제 로컬 두 탭, 별도 실제 Google 검사. 미지원 브라우저 및 최종 실제 경쟁 전수 미검증.

## TS-03 탈퇴와 업로드 (#521)
파일 삭제 후 늦은 업로드가 완료되면 DB Cascade만으로 파일 제거 불가. 최종 회원 삭제 트랜잭션에 Prefix 재삭제 추가, 업로드 회원 잠금 및 보상 삭제와 연동. 재로그인 업로드·재삭제 실패 후 재시도·늦은 완료 3개 수정 전 실패→후 통과. 다른 회원 보존 확인. 외부 삭제는 롤백 불가, 잠금 시간 증가 가능.

## TS-04 응답 유실 (#162/#247)
초기 Share Link에서 동일 키·본문 200, 다른 본문 409. 실제 API/DB와 로컬 중계 201 유실→429→200, DB 링크 및 멱등성 각 1건. 54개 관련 시험. 현행 Publication 계약과 구분.

## TS-05 NVDA 연결 해제 (#717)
취소 자동 초점 이후 NVDA 탐색·Enter가 확인 클릭 및 DELETE로 이어짐. 내부 원인 미확정. 열 때 기존 초점 유지, 인라인 확인, 닫기·취소·Escape DELETE 0, 확인 1. 완료와 재조회 실패 분리. Web 1362 통과. 실제 Claude 및 최종 모든 음성 미검증.

## TS-06 근거 탐색 (#482/#633/#648)
강조 문장이 화면 밖에 남음. 항목·필드·범위 검증, 프리셋 전환, 자동 펼침, 독립 스크롤 및 좁은 화면 복귀. 합성 화면 좌표 3148→392~409px. 실제 AI 품질 및 터치 미검증.

## TS-07 스크롤 복원 (#671)
늦은 설명 때문에 scrollTop clamp. 원래 목표를 보존하고 상세/설명 두 단계 복원, 사용자 이동 시 중단. 신규 22·브라우저 18·전체 1256 통과. 실제 API·NVDA·터치 미검증.

## TS-08 결과 불명 (#417/#435)
이전 저장 응답 유실 후 현재 인증 거부는 이전 실패 증거가 아님. 전송 여부·현재성·거부·결과 불명 분리, 입력 유지 및 변경 자동 재전송 금지. 수정 전 4 실패, 후 전체 712 통과. 서버 결과를 항상 확정할 수 없음.

## TS-09 저장 초점 (#693)
비활성 버튼 초점이 body로 이동. 기존 요소가 유효하고 사용자 이동이 없을 때만 preventScroll 복귀. 합성 96조합 0/96→96/96, 신규 7·관련45. 실제 NVDA 미검증.

## TS-10 PDF 중복·늦은 결과 (#521/#524)
예방적 설계: 결정적 ID, schema·문맥·행 잠금·PENDING·시한 검사, 페이지와 DONE 같은 트랜잭션, 커밋 후 Receipt. 중복 DONE 재삽입 없음, 저장 실패 Receipt 없음. Exactly-once 및 Outbox 미구현.

## TS-11 삭제 초점 (#647)
NVDA 선택 상태 불일치 관측. double rAF와 200ms fallback, 중복 실행 방지. Paint 및 타이머 시각 보장 없음.

## TS-12 모바일 순서 (#657)
숫자 키보드 Enter 부재 대응 적용 버튼, pointer/blur 경쟁 조정. 모든 기기 미검증.

## TS-13 질의응답 안내 (#596)
지속 role=status, 완료/근거 없음/실패/한도 분리. 고정 응답 NVDA 청취, 실제 AI 미검증.

## TS-14 시험 환경 (#652/#702)
CRLF 정규화, Windows EPERM과 Linux CI 구분, #671 실제 문서 크기 초과 수정. 캡처 포함 6/25 실패, 제외 0/25. 화면 폭 변경 시 상태 초기화는 남음.

## 원본 근거
[#162](https://github.com/JminAILab/CatchU/pull/162), [#247](https://github.com/JminAILab/CatchU/pull/247), [#308](https://github.com/JminAILab/CatchU/pull/308), [#417](https://github.com/JminAILab/CatchU/pull/417), [#435](https://github.com/JminAILab/CatchU/pull/435), [#482](https://github.com/JminAILab/CatchU/pull/482), [#521](https://github.com/JminAILab/CatchU/pull/521), [#524](https://github.com/JminAILab/CatchU/pull/524), [#587](https://github.com/JminAILab/CatchU/pull/587), [#596](https://github.com/JminAILab/CatchU/pull/596), [#605](https://github.com/JminAILab/CatchU/pull/605), [#633](https://github.com/JminAILab/CatchU/pull/633), [#647](https://github.com/JminAILab/CatchU/pull/647), [#648](https://github.com/JminAILab/CatchU/pull/648), [#652](https://github.com/JminAILab/CatchU/pull/652), [#657](https://github.com/JminAILab/CatchU/pull/657), [#671](https://github.com/JminAILab/CatchU/pull/671), [#693](https://github.com/JminAILab/CatchU/pull/693), [#702](https://github.com/JminAILab/CatchU/pull/702), [#717](https://github.com/JminAILab/CatchU/pull/717)

코드: [`api/test/file-storage/s3-request-limits.test.cjs`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/api/test/file-storage/s3-request-limits.test.cjs) · [`web/src/lib/auth-session.ts`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/lib/auth-session.ts) · [`web/src/features/assets/detail-scroll-restore.ts`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/features/assets/detail-scroll-restore.ts) · [`web/src/lib/focus-after-save.ts`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/lib/focus-after-save.ts) · [`web/src/features/claude-connection/claude-connection-panel.tsx`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/features/claude-connection/claude-connection-panel.tsx)

[문서 목록](README.md)

## 사례별 면접용 심화 질문
| 사례 | 원인과 해결 경계 | 반례/한계 |
|---|---|---|
| TS-01 | SDK 연결/유휴 제한, 슬롯 반환 확인 | Promise.race만으로 취소 불가, 전체 deadline 아님 |
| TS-02 | JS generation과 Set-Cookie 경쟁 분리 | Web Locks 미지원, 네트워크 재전송 |
| TS-03 | 최종 DB 삭제 트랜잭션 내 prefix 재삭제 | 외부 삭제 rollback 불가 |
| TS-04 | 같은 키·본문 보존, 실제 DB 1행 | 초기 Share Link 한정 |
| TS-05 | NVDA 탐색과 DOM 초점 불일치 관측, 자동 이동 철회 | 내부 원인 미확정 |
| TS-06 | 실제 강조 위치로 이동, 독립 scroll | wheel과 touch 차이 |
| TS-07 | clamp된 위치 대신 원래 목표 유지 | 사용자 이동 판정 한계 |
| TS-08 | 현재 거부와 이전 결과 불명 분리 | 서버 조회 필요 가능 |
| TS-09 | focusin 이력 및 preventScroll | 합성 브라우저 |
| TS-10 | 상태/시한/행 잠금/commit receipt | 예방적 시험, 운영 장애 아님 |
| TS-11 | double rAF + fallback | paint 보장 아님 |
| TS-12 | pointer/blur 경쟁 | 기기별 이벤트 차이 |
| TS-13 | persistent status와 완료 조건 | 고정 응답 |
| TS-14 | 캡처 도구 영향과 제품 상태 초기화 분리 | 실제 폭 변경 상태 초기화 남음 |

## Diff 핵심 (이전 PR 분석 발췌, 주변 생략)
#587:
```typescript
export const S3_REQUEST_LIMITS = Object.freeze({
  connectionTimeoutMs: 5_000,
  socketTimeoutMs: 15_000,
  maxAttempts: 2
});
```
#521 최종 탈퇴 트랜잭션 추가 호출:
```typescript
await this.files.deletePrefix(memberPrefix(memberId));
```
#717 종료 시 복귀:
```typescript
if (before !== "idle" && phase === "idle")
  disconnectRef.current?.focus();
```
이 세 발췌는 STEP 09의 기존 Diff 분석을 재사용했다. 이번에 전체 Diff를 재조회하지 않았다. #693의 실제 현행 함수는 [접근성 문서](08-accessibility.md)에 재조회 발췌를 보존했다.

## 수정 전후 검증을 설명하는 방법
#521 회귀 3개 실패→통과, 관련56 pass/1 skip; #435 신규4 fail→전체712 pass; #693 96개 조합 body→원래 요소; #702 캡처 포함6/25 fail vs 제외0/25. 서로 다른 실행 범위의 수치를 개선율로 계산하지 않는다. 대안 비교는 사후 기술적 검토이며 당시 팀 의사결정으로 단정하지 않는다.
