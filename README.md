# CatchU — Full-stack Engineering Portfolio

**GitHub 작업 기록에서 면접관에게 전달할 근거 자료까지**

CatchU는 GitHub 작업 기록을 캐치카드로 구성하고 지원자가 선택한 자료를 발행하는 채용 자료 서비스입니다. 캐치카드는 판단을 증명하지 않으며 판단은 면접에서 확인합니다.

저는 **발행 Snapshot·공유 링크 접근 제어·PDF 비동기 처리·수신자 근거 탐색**을 담당했습니다. 공통 인증 FE, 홈페이지 및 접근성도 개선했습니다.

2026.08–12 · 4인 팀 · csyg0616 · 인공지능사관학교 파이널 프로젝트

[원본 팀 저장소](https://github.com/JminAILab/CatchU) · [개인 기여](docs/personal/01-contributions.md) · [아키텍처](docs/personal/02-architecture.md) · [트러블슈팅](docs/personal/10-troubleshooting.md)

## 핵심 검증
| 항목 | 결과 |
|---|---|
| 발행·자료 관리(U4) 관련 API 부분 줄 커버리지 | **98.65%** (2258/2289, 컴파일 JS, [8ac5905](https://github.com/JminAILab/CatchU/commit/8ac5905dc6b28ec7a3eb9e3dfd823a99cfbd74f7)) |
| 관련 자동 시험 | 발행·수신자 열람 관련 API 97개·Web 64개 통과 (#482) |
| PDF 통합 | 실제 로컬 PostgreSQL·Queue·Python Worker |
| 탈퇴 경합 | 수정 전 실패한 회귀 3개 수정 후 통과 |
| 저장 처리 후 키보드 초점 복원 | 합성 브라우저 0/96→96/96 |

개발 당시 기록이며 개인 작성 시험 수나 최신 판본 재실행 결과가 아닙니다.

## 핵심 구현
| 영역 | 설계 및 구현 | 근거 |
|---|---|---|
| 발행 | JSONB Snapshot, 원본 잠금, 색인 트랜잭션 연동 | [#468](https://github.com/JminAILab/CatchU/pull/468) |
| 접근 | 난수 Token, scrypt, HMAC Grant, Repeatable Read 기반 조회 | [#482](https://github.com/JminAILab/CatchU/pull/482) |
| PDF | 업로드→큐→추출→결과 저장→발행 사본→stream | [#521](https://github.com/JminAILab/CatchU/pull/521) |
| 인증 | Single Flight, Web Locks, Generation, 세션 변경 감지 Marker | [#308](https://github.com/JminAILab/CatchU/pull/308) |
| 수신자 | UTF-16 근거 강조, 자동 펼침, 반응형 복귀 | [#648](https://github.com/JminAILab/CatchU/pull/648) |
| 소개·홈 | DemoClock, SceneRenderer, Viewport Fit | [#642](https://github.com/JminAILab/CatchU/pull/642) |
| 접근성 | NVDA, 초점, Live Region | [#717](https://github.com/JminAILab/CatchU/pull/717) |

## 대표 트러블슈팅
- **탈퇴와 PDF 업로드 경합:** 최종 회원 삭제 트랜잭션에 Prefix 재삭제, 회귀 3개 통과. DB 롤백은 외부 삭제를 복원하지 않음.
- **S3 무응답:** 연결 5초·유휴 15초·최대 2회, 로컬 대역에서 슬롯 반환 및 다음 201 확인. 전체 요청 Deadline 아님, 실제 AWS Timeout 미검증.
- **다중 탭 Cookie 경쟁:** JS 응답 무시만으로 부족해 쿠키 변경 요청 공통 Web Lock 적용. 미지원 환경 한계.
- **초기 링크 응답 유실:** 동일 키·본문 재시도 201 유실→429→200, DB 링크 1건. 현행 Publication과 별개.
- **NVDA 연결 해제:** 초기 자동 초점 철회, 취소 DELETE 없음 확인. 내부 원인 미확정.

[14개 사례 상세](docs/personal/10-troubleshooting.md)

## 제품 및 설계
![회원 홈 구현, 합성 API 기록](docs/design/2026-12-07-work-design-records/home-intro-design/images/home-after-702.png)

![수신자 설계안과 구현 비교](docs/design/2026-12-07-work-design-records/recipient-screen/images/c3-proposal-vs-build.png)

![소개 시안 발전](docs/design/2026-12-07-work-design-records/home-intro-design/images/intro-11-vs-60.jpg)

시안 비교는 제품 적용 전체를 의미하지 않습니다. [설계 과정](docs/personal/09-design-process.md)

## 기술 스택 및 시스템
Next.js · React · TypeScript · NestJS · TypeORM · PostgreSQL · BullMQ · Valkey · Python · S3. AWS EKS/RDS/ECR 및 GitHub Actions는 팀 기반입니다.

```mermaid
flowchart TD
 B[Browser] --> L[WAF / ALB]
 L --> W[Next.js]
 L --> A[NestJS API]
 A --> P[Publication / Access / Materials]
 P --> D[(PostgreSQL)]
 P --> S[(S3)]
 P --> Q[Valkey / BullMQ]
 Q --> PW[Python PDF worker]
 PW --> S
 PW --> Q
 Q --> A
 Q --> AW[Team analysis worker]
 Q --> AI[API internal AiRun worker]
 AI --> D
 classDef personal fill:#dbeafe,stroke:#2563eb,color:#172554
 class P,PW personal
```
파란색은 개인 주요 백엔드·Worker 영역. 브라우저가 API 직접 호출, Python Worker는 결과 메시지를 API에 전달. AI 후속 작업은 API 내부 AiRun. [전체 아키텍처](docs/personal/02-architecture.md)

## 팀 및 개발 방식
| 팀원 | 주요 영역 |
|---|---|
| ljm0850 | 분석·AI·색인·AWS·CI/CD |
| yeongyeon1802 | 회원·GitHub 연결·분석 상태·MCP |
| csyg0616 | 발행·링크·PDF·수신자·홈·인증 FE·접근성 |
| leechaeah | 캐치카드 확인·공개·저장소 등록·JD |

AI-DLC 승인 및 AI 코딩 도구를 활용했습니다. 개인 담당은 설계·구현·검토·검증 책임이며 모든 코드의 수기 작성이나 팀 기능의 단독 구현을 뜻하지 않습니다.

## 상세 문서
[개인 문서 진입점](docs/personal/README.md)

| 문서 |
|---|
| [개인 기여 및 담당 범위](docs/personal/01-contributions.md) |
| [시스템 아키텍처](docs/personal/02-architecture.md) |
| [발행 시스템](docs/personal/03-publication-system.md) |
| [공유 링크 접근 제어](docs/personal/04-link-access-control.md) |
| [PDF 처리 및 S3](docs/personal/05-pdf-processing.md) |
| [수신자 근거 탐색](docs/personal/06-recipient-experience.md) |
| [공통 인증](docs/personal/07-authentication-integration.md) |
| [웹 접근성](docs/personal/08-accessibility.md) |
| [기획 및 설계](docs/personal/09-design-process.md) |
| [트러블슈팅](docs/personal/10-troubleshooting.md) |
| [테스트 및 검증](docs/personal/11-testing-and-validation.md) |
| [개발 회고](docs/personal/12-retrospective.md) |
| [홈페이지 구현](docs/personal/13-homepage-design-and-implementation.md) |
| [전체 수행 내역](docs/personal/00-contribution-master.md) |
| [기술 역량 분류](docs/personal/00-competency-classification.md) |

## 검증 한계 및 출처
과거 시험·CI·브라우저 기록 기반이며 신규 테스트는 보류했습니다. 분산 트랜잭션·Exactly-once·전체 WCAG 준수·운영 성능 개선을 주장하지 않습니다. [팀 README 보존본](README.team.md) · [기준 소스](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1). 기존 팀 코드·저작자 및 적용되는 공개 조건을 유지합니다.

## 저작권 및 공개 범위
이 저장소는 CatchU 팀 프로젝트의 개인 포트폴리오용 Fork입니다. 기존 팀 코드와 팀원의 기여 및 저작자 정보를 유지합니다. 개인 문서 추가는 원본 팀 코드에 대한 독점적 저작권이나 별도의 오픈소스 라이선스 부여를 의미하지 않습니다. [원본 팀 저장소](https://github.com/JminAILab/CatchU)와 [팀 README](README.team.md)를 함께 참고해 주세요.
