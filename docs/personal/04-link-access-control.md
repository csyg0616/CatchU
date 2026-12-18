# 공유 링크 및 접근 제어

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 초기 Share Link (10월)
새 키 201, 동일 키·본문 200, 동일 키·다른 본문 409. 링크와 멱등성 기록 같은 트랜잭션, 실패 키 재사용 가능. #247 실제 로컬 API/DB와 응답 유실 중계: 201 → 429 → 200, 링크 및 멱등성 행 각각 1건, 관련 54개 통과. 현재 Publication과 별개입니다.

## 현행 접근
32바이트 난수 Base64URL 43자 토큰, 형식 불일치 시 DB 조회 전 거부. scrypt 검증, HMAC g1 Grant, 최대 2시간 또는 발행 만료 중 이른 시각. X-Link-Grant 헤더 사용, 개별 Grant 폐기 없음. 중지·만료·삭제는 이후 요청 404, 내부 회원 행 부재는 500.

주소 실패 10회/15분 및 차단 15분, 링크 실패 30회/15분 정책. 주소별 대기 제한 3, HashGate 실행 2·대기 20, 포화 429. 링크 실패와 진행 예약을 함께 계산하며 해시 중 DB 트랜잭션을 유지하지 않습니다. 늦은 성공도 차단 여부 재확인. HTTP 취소가 즉시 해시 슬롯을 반환하지 않습니다. 프로세스 내부 제한기로 분산 보장 없음.

읽기 RR에서 현재 요청은 중지 전 Snapshot을 완료할 수 있고 다음 요청은 404. 브라우저 Grant는 sessionStorage 기반, 최신 결정만 채택.

근거: [#162](https://github.com/JminAILab/CatchU/pull/162), [#194](https://github.com/JminAILab/CatchU/pull/194), [#195](https://github.com/JminAILab/CatchU/pull/195), [#225](https://github.com/JminAILab/CatchU/pull/225), [#247](https://github.com/JminAILab/CatchU/pull/247), [#259](https://github.com/JminAILab/CatchU/pull/259), [#332](https://github.com/JminAILab/CatchU/pull/332), [#482](https://github.com/JminAILab/CatchU/pull/482)

[문서 목록](README.md)

## Unlock 처리 순서 (설명용)
```mermaid
sequenceDiagram
 participant R as Recipient
 participant A as API
 participant L as Limiter
 participant D as DB
 R->>A: Unlock
 A->>D: 접근 상태 검사
 A->>L: 주소 큐 및 링크 예약
 A->>D: 상태 재검사
 A->>L: HashGate scrypt
 A->>L: 실패 기록 또는 성공 재검사
 A-->>R: Grant 또는 오류
 R->>A: X-Link-Grant
 A->>D: RR 접근 및 자료 조회
```
토큰은 32바이트 base64url 43자 형식 검사 후 DB 조회. Grant g1 서명 검증, 만료는 발행 만료와 2시간 중 이른 값. 비밀번호 없는 링크 unlock은 400. 주소별 promise tail과 링크 실패+진행 예약을 함께 계산한다. HashGate는 FIFO, 실행2·대기20. 주소 pending3, 제한기 최대10000 항목. HTTP 취소만으로 실행 중 해시 슬롯을 반환하지 않는다.

## 역사적 멱등성 및 팀 변경
초기 #162 동일 키·본문 200, 다른 본문 409, 실패 롤백 시 키 재사용. #184 팀 공통 advisory lock, #236 팀 scrypt N32768/r8/p3 및 제한 정책 변경. #247 실제 로컬 DB 응답 유실 201→429→200, 링크/기록 각1. 현재 발행에 동일 계약을 일반화하지 않는다.

## 시험 설계
잘못된 토큰 형식은 DB 조회 없이 거부, 만료·중지·삭제 404, 회원 행 부재 내부 오류 500. 진행 중 읽기와 다음 요청을 구분한다. Grant 개별 폐기 및 분산 제한기 미구현. 관련 recipient API 8, unlock policy 29 시험은 이전 분석의 범위이며 신규 실행하지 않았다.
