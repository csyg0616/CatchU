# 발행 Snapshot 및 트랜잭션

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 설계
Publication과 Published Item을 분리하고 JSONB Snapshot 및 PDF 사본을 저장합니다. 원본 삭제·변경과 독립적이며 발행본 자체 삭제나 회원 탈퇴까지 막는 불변 저장소는 아닙니다. 발행 만료 2160시간, 프리셋 1~5, 펼친 항목 최대 20, 텍스트 60,000 코드 포인트 제한. 작성자 설명 0~4000 코드 포인트, 공백만이면 null. 텍스트 제목 1~100, 본문 1~20000.

```mermaid
sequenceDiagram
 participant A as API
 participant S as S3
 participant D as PostgreSQL
 participant Q as AiRun
 A->>S: PDF copy before transaction
 A->>D: BEGIN READ COMMITTED
 A->>D: member and quota check
 A->>D: lock sources and recheck
 A->>D: insert snapshot pages and index
 A->>D: COMMIT
 A->>Q: EMBED and BASE_SUMMARY
```
Catch 잠금은 정렬된 순서, Text/PDF는 FOR SHARE. 사용량과 색인 Writer를 같은 트랜잭션에 포함합니다. DB 실패 시 복사 파일 보상 삭제를 시도하며 외부 원자성은 없습니다. 큐 등록 실패가 이미 성공한 발행을 취소하지 않습니다. Outbox 미구현.

소유자 목록 RR cursor, 중지 RC FOR UPDATE, 삭제는 파일 Prefix 정리 실패 시 DB 행 유지. 수신자 RR read-only에서 접근과 자료 조회를 같은 Snapshot으로 처리합니다.

## 검증
#482 8ac5905 API 97·Web 64 통과, 2258/2289 줄(98.65%) 부분 측정. b289406 실제 로컬 API/DB 및 합성 자료. 현재 발행에 초기 Share Link 멱등성 계약을 그대로 적용한다고 주장하지 않습니다.

근거: [#422](https://github.com/JminAILab/CatchU/pull/422), [#461](https://github.com/JminAILab/CatchU/pull/461), [#468](https://github.com/JminAILab/CatchU/pull/468), [#474](https://github.com/JminAILab/CatchU/pull/474), [#478](https://github.com/JminAILab/CatchU/pull/478), [#482](https://github.com/JminAILab/CatchU/pull/482)

[문서 목록](README.md)

## 고정 판본 Entity 재조회 결과
[publication.entity.ts](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/api/src/publications/publication.entity.ts)에서 다음 실제 선언을 확인했다.
```typescript
export const PUBLICATION_TTL_HOURS = 2160;
```
| Entity | 컬럼 및 제약 |
|---|---|
| Publication | publicationId UUID PK, memberId UUID FK, title text, linkTokenReference text UNIQUE, passwordProtectionReference nullable text, publishedAt/expiresAt timestamptz, stoppedAt nullable timestamptz |
| PublishedItem | publishedItemId UUID PK, publicationId FK, position integer, itemKind varchar, sourceId UUID (FK 없음), title text, snapshot JSONB, pdfCopyKey nullable text, presetOrdinal integer, presetName text |

실제 decorator 발췌:
```typescript
@Unique(['publicationId', 'position'])
@Unique(['publicationId', 'publishedItemId'])
@Check('"position" >= 1')
@Check('"preset_ordinal" BETWEEN 1 AND 5')
@Check(`("item_kind" = 'PDF_MATERIAL') = ("pdf_copy_key" IS NOT NULL)`)
```
제목 상한·항목 수 상한은 API 정책이다. 상태는 stoppedAt/expiresAt으로 계산하며 별도 상태 컬럼이 아니다. 토큰 원문은 URL 외 응답·로그에서 제외한다. 프리셋 이름 일치는 서비스 검증이다.

## 트랜잭션 상세 (이전 분석 기반 의사코드)
```text
rate limit → consent → expand presets (1~5, flattened <=20)
prepare token/password verification and PDF copies outside transaction
BEGIN READ COMMITTED
  check member; consume daily BASE_SUMMARY allowance
  lock catches in ascending order; text/PDF FOR SHARE
  recheck ownership, public state, PDF DONE, total text <=60000 codepoints
  insert publication/items/pages; index writer with same manager
COMMIT
on DB failure: compensate copied files
postcommit: enqueue EMBED_PUBLICATION and BASE_SUMMARY
```
큐 등록 실패는 이미 커밋한 발행을 취소하지 않는다. 삭제는 외부 prefix 정리 실패 시 DB 행을 유지하는 정책이다. 목록 RR cursor는 microsecond 정밀도 고려. 작성자 설명 0~4000 코드 포인트, 공백만이면 null; 텍스트 제목 1~100, 본문 1~20000.

## 시험 불변 조건
| 조건 | 기대 |
|---|---|
| 원본 변경·삭제 | 발행 사본 유지 |
| 원본 상태 경합 | 잠금 후 재검사에서 거부 |
| DB 저장 실패 | 사용량 및 발행 데이터 롤백, 파일 보상 시도 |
| 큐 등록 실패 | 발행 유지 |
| 발행 중지 경합 | 현재 RR 읽기 완료 가능, 다음 404 |

#422 모델, #461 작성자 설명/텍스트, #468 발행, #474/#478 계약, #482 통합. #494/#533 팀장 후속 통합. U4 시험 97+64, 98.65%는 8ac5905 부분 측정이다.
