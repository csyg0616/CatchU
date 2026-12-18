# 기술 역량 분류

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

| 역량 | 대표 근거 | 상세 |
|---|---|---|
| 업무 모델링 | [#422](https://github.com/JminAILab/CatchU/pull/422) | [03-publication-system.md](03-publication-system.md) |
| API 계약 | [#482](https://github.com/JminAILab/CatchU/pull/482) | [04-link-access-control.md](04-link-access-control.md) |
| DB 무결성 | [#468](https://github.com/JminAILab/CatchU/pull/468) | [03-publication-system.md](03-publication-system.md) |
| 동시성·멱등성 | [#247](https://github.com/JminAILab/CatchU/pull/247) | [04-link-access-control.md](04-link-access-control.md) |
| 보안 | [#195](https://github.com/JminAILab/CatchU/pull/195) | [04-link-access-control.md](04-link-access-control.md) |
| 파일 저장소 | [#521](https://github.com/JminAILab/CatchU/pull/521) | [05-pdf-processing.md](05-pdf-processing.md) |
| 장애 대응 | [#587](https://github.com/JminAILab/CatchU/pull/587) | [10-troubleshooting.md](10-troubleshooting.md) |
| FE 아키텍처 | [#308](https://github.com/JminAILab/CatchU/pull/308) | [07-authentication-integration.md](07-authentication-integration.md) |
| 비동기 상태 | [#435](https://github.com/JminAILab/CatchU/pull/435) | [07-authentication-integration.md](07-authentication-integration.md) |
| 반응형 UI | [#648](https://github.com/JminAILab/CatchU/pull/648) | [06-recipient-experience.md](06-recipient-experience.md) |
| 접근성 | [#717](https://github.com/JminAILab/CatchU/pull/717) | [08-accessibility.md](08-accessibility.md) |
| 회귀 시험 | [#693](https://github.com/JminAILab/CatchU/pull/693) | [11-testing-and-validation.md](11-testing-and-validation.md) |
| 계약 협업 | [#524](https://github.com/JminAILab/CatchU/pull/524) | [05-pdf-processing.md](05-pdf-processing.md) |
| 설계 기록 | [#720](https://github.com/JminAILab/CatchU/pull/720) | [09-design-process.md](09-design-process.md) |

[문서 목록](README.md)

## 기술별 학습 질문과 답변 기준
| 역량 | 설명해야 할 원리 | 사례 |
|---|---|---|
| C01 업무 모델 | 원본과 발행본의 수명 분리 | JSONB Snapshot |
| C02 계약 | HTTP 상태와 업무 상태의 차이 | 201/200/409/429 |
| C03 무결성 | FK·CHECK·UNIQUE와 서비스 검증 분담 | PDF DONE iff pageCount |
| C04 동시성 | 행 잠금, RR snapshot, 멱등성 | 탈퇴·발행·링크 |
| C05 보안 | 비밀번호 검증값과 서명 Grant | 수신자 접근 |
| C06 파일 | 외부 객체와 DB의 원자성 차이 | 보상 삭제 |
| C07 신뢰성 | 연결 제한과 전체 deadline 차이 | S3 |
| C08 FE 구조 | 상태와 DOM 표현 분리 | Auth Runtime, Playback |
| C09 비동기 | generation, abort, 결과 불명 | #435 |
| C10 반응형 | 스크롤 전달 및 초점 이동 | #648 |
| C11 접근성 | DOM focus와 보조기술 탐색 차이 | #717 |
| C12 시험 | 수정 전 실패, 수정 후 통과 | #693 |
| C13 계약 협업 | 결과 schema 및 receipt | #524 |
| C14 협업 | 승인·리뷰·기록 | #720 |

학습 순서: 먼저 업무 불변 조건을 설명하고, 구현의 실패 분기를 그린 다음 실제 PR을 읽는다. 기술 이름만 암기하지 않는다. 개선 후보는 구현 경험과 분리한다.
