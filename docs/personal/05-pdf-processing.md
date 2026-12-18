# PDF 처리 및 S3

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 업로드와 추출
20MB·50페이지·회원당 20개, 추출 시한 10분. 파일 저장 후 RC 회원 잠금 및 개수 재확인, PENDING 저장·Commit 이후 큐 등록. 실패 시 파일 보상 삭제. 팀 후속 업로드 제한과 구분합니다.
```mermaid
sequenceDiagram
 participant A as API
 participant S as Storage
 participant D as DB
 participant Q as Queue
 participant W as Worker
 A->>S: put
 A->>D: PENDING commit
 A->>Q: PdfExtract
 Q->>W: job
 W->>S: read
 W->>Q: result
 Q->>A: result
 A->>D: lock validate pages and commit
 A-->>Q: receipt
```
Schema 2 및 결정적 ID, 페이지 순서·NUL 금지·readable과 비어 있지 않은 텍스트 일치·60,000 코드 포인트 검사. Worker 자식 프로세스와 watchdog, Linux RLIMIT_AS. 결과는 PENDING·문맥·시한 확인 후 페이지와 상태 동일 트랜잭션. 중복 DONE은 재삽입하지 않으며 DB 실패 시 Receipt 없음. Exactly-once 전달 보장 아님.

## 파일 생명주기
발행 사본은 원본과 별도 Key. 복사 후 원본 재검증, 페이지 INSERT SELECT 개수 검사, DB 실패 시 보상 삭제. 수신자 RR 접근 판정 후 S3 stream, no-store/nosniff/inline document.pdf, 전체 200 응답(부분 Range 미지원).

탈퇴는 세션·링크 차단, 파일 및 자격 증명 정리, 최종 회원 삭제와 Prefix 재삭제. 이전 외부 삭제는 DB 롤백으로 복원되지 않음.

## 장애 및 검증
#587 연결 5초, 소켓 유휴 15초, 최대 시도 2. 시험 1초/300ms, 실제 설정 무응답 로컬 put 36.125초 단일 관측. HTTP 500, DB 행 없음, 슬롯 0, 다음 201. 실제 AWS Timeout 미검증. #521 로컬 DB/Queue/Worker 통합, 탈퇴 회귀 3개 수정 후 통과. #605·#654 실제 S3 과거 판본과 팀 버킷 조회, 추가 설정 Compose 및 간접 확인 구분. #651 이후 새 PDF 실제 S3 추출 미검증.

근거: [#486](https://github.com/JminAILab/CatchU/pull/486), [#490](https://github.com/JminAILab/CatchU/pull/490), [#521](https://github.com/JminAILab/CatchU/pull/521), [#524](https://github.com/JminAILab/CatchU/pull/524), [#587](https://github.com/JminAILab/CatchU/pull/587), [#605](https://github.com/JminAILab/CatchU/pull/605), [#654](https://github.com/JminAILab/CatchU/pull/654)

[문서 목록](README.md)

## Entity 재조회 및 제약
[PdfMaterial Entity](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/api/src/materials/pdf-material.entity.ts) 실제 발췌:
```typescript
export const PDF_EXTRACTION_STATES = ['PENDING', 'DONE', 'FAILED'] as const;
export const PDF_PAGE_LIMIT = 50;
```
```typescript
@Check(`("extraction_state" = 'DONE') = ("page_count" IS NOT NULL)`)
@Check(`("extraction_state" = 'FAILED') = ("extraction_failure_code" IS NOT NULL)`)
```
| 컬럼 | 타입 |
|---|---|
| pdfMaterialId/memberId | UUID PK/FK |
| title/storageKey | text |
| fileSizeBytes/pageCount | integer, pageCount nullable |
| extractionState/extractionFailureCode | varchar, failure nullable |
| extractionDeadlineAt/createdAt/updatedAt | timestamptz |
실패 코드 ENCRYPTED, UNREADABLE_FILE, PAGE_LIMIT_EXCEEDED, TEXT_LIMIT_EXCEEDED, DEADLINE_EXCEEDED. 마지막 코드는 API 시한 판정. 20MB·20개·제목100 상한은 API, DB는 양수 크기와 제목 최소 길이 등을 검사한다.

## 결과 적용 상태 머신
```mermaid
stateDiagram-v2
 [*] --> PENDING
 PENDING --> DONE: valid result and commit
 PENDING --> FAILED: failure or deadline
 DONE --> DONE: duplicate ignored
 FAILED --> FAILED: late result ignored
```
Worker는 spawn 자식 프로세스, Linux RLIMIT_AS, watchdog으로 추출을 격리한다. 페이지 순차 번호, NUL 금지, readable iff nonempty text, 총 60000 코드 포인트를 검사한다. API 행 잠금 후 문맥과 시한을 확인하며 페이지 INSERT와 DONE을 함께 커밋한다. 저장 실패 시 receipt를 보내지 않는다. 작업 ID가 중복 전달 자체를 막는 것은 아니다.

## 업로드 및 탈퇴 경합
팀 후속 #574 제한은 전체8·회원2, 5회/10분. 파일 put 후 회원 FOR UPDATE 및 개수 재검사, PENDING commit 후 dispatch. dispatch 대기 제한은 작업 취소 보장이 아니다. 탈퇴는 세션/링크 차단→prefix 삭제→vault 정리→회원 삭제 및 prefix 재삭제. 외부 삭제는 DB rollback으로 복원되지 않는다.

## 검증 판본과 실패
#521 초기 API 1793 pass/2 fail/38 skip, Web1019, Worker2701. EPERM Windows와 TS7016 multer 선언 문제 구분, 후자 직접 참조 수정. 최종 091a1bef CI [43129984509](https://github.com/JminAILab/CatchU/actions/runs/43129984509). #587 CI [43994004093](https://github.com/JminAILab/CatchU/actions/runs/43994004093) 1904 pass/3 skip. 실제 S3 11/19 main007c06fa, 팀 버킷 조회; 11/25 dev738d65ae 추가 설정 Compose, main4e0d6b76 발행 간접 확인. 실제 AWS timeout은 미검증.
