# 시스템 아키텍처 및 ERD

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 실행 경계
```mermaid
flowchart TD
 B[Browser] --> ALB[WAF / ALB]
 ALB --> WEB[Next.js]
 ALB --> API[NestJS]
 API --> DB[(PostgreSQL / pgvector)]
 API --> S3[(S3)]
 API --> Q[Valkey / BullMQ]
 Q --> W[Python analysis and PDF worker]
 W --> S3
 W --> Q
 Q --> API
 Q --> AI[API internal AiRun worker]
 AI --> DB
```
브라우저가 API를 직접 호출합니다. Python Worker는 DB에 직접 쓰지 않으며 FastAPI는 상태 확인용입니다. 분석·PDF 큐와 API 내부 ai-run 큐를 구분합니다. ai-run은 EMBED_PUBLICATION, BASE_SUMMARY, JD_SUMMARY를 처리하며 프로세스당 concurrency 1, attempts 1, 등록 대기 5초입니다.

## 주요 물리 관계 (전체 Catalog 아님)
```mermaid
erDiagram
 MEMBER_ACCOUNT ||--o{ PUBLICATION : owns
 PUBLICATION ||--o{ PUBLISHED_ITEM : contains
 PUBLISHED_ITEM ||--o{ PUBLISHED_PDF_PAGE : contains
 MEMBER_ACCOUNT ||--o{ PDF_MATERIAL : owns
 PDF_MATERIAL ||--o{ PDF_PAGE_TEXT : extracts
 PUBLICATION ||--o{ PUBLISHED_CHUNK : indexes
 MEMBER_ACCOUNT ||--o{ ANALYSIS_REQUEST : submits
 ANALYSIS_REQUEST ||--o{ ANALYSIS_ATTEMPT : executes
 CATCH_ASSET ||--o{ COMMIT_ASSIGNMENT : assigns
 JD ||--o{ JD_SUMMARY_RUN : runs
 PUBLICATION ||--o{ JD_SUMMARY_RUN : targets
 JD_SUMMARY_RUN ||--o{ JD_SUMMARY_RESULT : contains
 MCP_CONNECTION ||--o| MCP_ACCESS_TOKEN : grants
```
| 제약 | 의미 |
|---|---|
| analysis_request(current_attempt_id, request_id) | 동일 요청의 시도 참조, 지연 FK |
| analysis_request(consent_id, request_id, member_id, repository_id) | 동의 문맥 일치, 지연 FK |
| retry_of_request_id, member_id, repository_id | 이전 요청의 회원·저장소 일치 |
| commit_assignment PK(member_id, github_repository_id, commit_sha) | 중복 소속 방지 |
| commit_assignment(catch_id, member_id) | 캐치카드 소유자 일치 |
| published_chunk(publication_id, published_item_id) | 발행 항목 문맥 일치 |
| jd_summary_run(member_id, jd_id) | JD 소유권 |
| mcp_access_token(member_id, mcp_client_id) | 연결 문맥 |

Published Item의 원본 ID에는 원본 FK가 없습니다. 회원·발행 삭제 Cascade와 외부 파일 삭제는 별도입니다. TypeORM synchronize 및 migrationsRun을 끄고 별도 Migration을 적용합니다.

## 배포
팀장 담당 EKS 구성은 Web RollingUpdate, API Recreate 및 단일 실행 전제, Worker 큐 소비입니다. NetworkPolicy 기본 차단 후 DNS·DB·Queue·필요 HTTPS를 허용하며 Worker DB 직접 접근은 허용하지 않습니다. S3 API 읽기/쓰기/삭제/목록, Worker 읽기만; Pod Identity, Gateway Endpoint 사용. 실제 AWS 현재 상태는 조회하지 않았습니다. CI는 changes/web/api/worker/deps-audit 및 이미지·배포 검사로 구분됩니다. 이미지 롤백은 DB 복원과 다릅니다.

## 업무 시퀀스
발행: 원본 확인 → PDF 복사 → DB 잠금·재검증·Snapshot·색인 저장 → Commit → AI 큐. 접근: 토큰 검사 → 필요시 Unlock → Grant → RR 읽기. PDF: 파일 저장 → PENDING → 큐 → Worker → 결과 검증·페이지 저장 → Receipt. 인증: 현재성 검사·공통 Lock → Refresh → GET 조건부 재조회. 상세는 각 문서 참조.

[발행](03-publication-system.md) · [PDF](05-pdf-processing.md) · [인증](07-authentication-integration.md)

[문서 목록](README.md)

## 업무별 ERD 보완 (주요 관계, 전체 Catalog 아님)
```mermaid
erDiagram
 MEMBER_ACCOUNT ||--o{ AUTH_SESSION : owns
 AUTH_SESSION ||--o{ SESSION_REFRESH_TOKEN : rotates
 MEMBER_ACCOUNT ||--o{ REPOSITORY_REGISTRATION : registers
 REPOSITORY_REGISTRATION ||--o{ ANALYSIS_REQUEST : targets
 ANALYSIS_REQUEST ||--o{ ANALYSIS_ATTEMPT : executes
 ANALYSIS_REQUEST ||--|| ANALYSIS_CONSENT : requires
 ANALYSIS_ATTEMPT ||--o{ RESULT_APPLICATION_RECORD : applies
 MEMBER_ACCOUNT ||--o{ CATCH_ASSET : owns
 CATCH_ASSET ||--o{ CATCH_EVIDENCE : contains
 CATCH_ASSET ||--o{ COMMIT_ASSIGNMENT : assigns
```
```mermaid
erDiagram
 MEMBER_ACCOUNT ||--o{ PRESET : owns
 PRESET ||--o{ PRESET_ITEM : contains
 CATCH_ASSET o|--o{ PRESET_ITEM : references
 TEXT_MATERIAL o|--o{ PRESET_ITEM : references
 PDF_MATERIAL o|--o{ PRESET_ITEM : references
 PUBLICATION ||--o| PUBLICATION_INDEX : indexes
 PUBLISHED_ITEM ||--o{ PUBLISHED_CHUNK : chunks
 PUBLICATION ||--o| BASE_SUMMARY : summarizes
 JD ||--o{ JD_SUMMARY_RUN : runs
 PUBLICATION ||--o{ JD_SUMMARY_RUN : targets
 JD_SUMMARY_RUN ||--o{ JD_SUMMARY_RESULT : contains
 MCP_CLIENT ||--o{ MCP_CONNECTION : connects
 MCP_CONNECTION ||--o| MCP_ACCESS_TOKEN : grants
```
| 제약 | 의미 |
|---|---|
| commit_assignment PK(member_id, github_repository_id, commit_sha) | 회원·저장소·commit 중복 소속 방지 |
| (catch_id, member_id) → catch_asset(catch_id, owner_id) | 소유권 일치 |
| (publication_id, published_item_id) → published_item | 근거 chunk의 발행 소속 일치 |
| 분석 current_attempt 및 consent 복합 FK | 요청 문맥 일치, 일부 지연 검사 |
| preset_item 원본 3종 중 정확히 하나 | 다형 참조 제약 |

위 팀 모델은 STEP 07-A의 분석 기록을 재구성했다. 실제 Migration 전체를 이번에 다시 대조하지 않았다. Entity의 필드 이름만으로 FK를 추정하지 않는다.

## 배포와 큐 경계
| 큐 | 소비자 | 결과 |
|---|---|---|
| analysis-requests | Python | ProcessingEvent/Result |
| pdf-extraction-requests | Python | PdfExtractionResult |
| worker-messages | API | 업무 상태 반영 |
| ai-run | API 내부 | embedding/base/JD summary |

EKS Web RollingUpdate, API Recreate 및 단일 실행 전제. Worker DB 직접 연결 금지. WAF/Ingress 내부 경로 차단, API와 Worker S3 권한 분리(Pod Identity, Worker 읽기 전용). 배포 기록은 실제 현재 AWS 조회가 아니다. CI changes/web/api/worker/deps-audit, main 이미지 검사 및 ARM64 검사, ECR 등록, Migration 후 교체. 이미지 롤백과 DB 복구는 별개.

## Migration 확인 절차 (미실행)
```sql
SELECT conrelid::regclass, conname, pg_get_constraintdef(oid), condeferrable, condeferred
FROM pg_constraint WHERE connamespace = 'public'::regnamespace;
```
실제 DB Catalog와 대조해야 완전한 물리 ERD를 확정할 수 있다. synchronize와 migrationsRun은 false인 구성으로 별도 Migration 실행을 사용한다.
