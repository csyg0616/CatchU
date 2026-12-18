# 테스트 및 통합 검증

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 팀 측정 (2026-11-16, dev [61ce82b4](https://github.com/JminAILab/CatchU/commit/61ce82b4e70ca596fba84ec9a0d0054ef8f20f0f))
| 서비스 | 전체 | 통과 | 실패 | SKIP | 커버리지 |
|---|---:|---:|---:|---:|---|
| API | 1923 | 1920 | 0 | 3 | 줄 98.68% |
| Web | 1059 | 1059 | 0 | 0 | 줄 93.37% |
| Worker | 2753 | 2746 | 4 | 3 | 실행문 97% |

macOS, PostgreSQL 16/pgvector, Valkey. API 컴파일 JS, 미로드 4파일 17줄 제외. Web 57파일(약 11% 줄) 제외, 0% 반영 추정 약 83%, 브라우저 커버리지 아님. Worker 커버리지 활성화 시 자식 프로세스 시간 제한 4 실패, 비활성 2750 통과·3 SKIP. 개인 작성 시험 수 아님, 평균 커버리지 산출 금지.

## 개인 관련 기록
| PR | 결과 | 범위 |
|---|---|---|
| #247 | 54 통과, 링크 1행 | 실제 로컬 API/DB, 합성 응답 유실 |
| #308 | OFF 604/604, ON 83/83 | 별도 판본, 실제 두 탭 및 별도 Google |
| #435 | 수정 전 4 실패, 후 712 통과 | 인증 결과 불명 |
| #482 | API 97·Web 64, 98.65% | 8ac5905, 2258/2289 컴파일 JS 줄 |
| #521 | 경합 3개 통과, 관련56·1 SKIP | 실제 로컬 DB/Queue/Worker |
| #587 | CI 1904·3 SKIP | S3 로컬 대역 |
| #596 | 1072 통과 | 고정 응답 NVDA |
| #642 | 1175 통과, desktop/mobile 19/19 | 브라우저 에뮬레이션 포함 |
| #648 | 1196 통과·1 실패 | 합성 UI, CRLF 추정 |
| #671 | 신규22·브라우저18 | 합성 |
| #693 | 0/96→96/96 | 합성 브라우저 |
| #702 | 실제 탭19/20, 모의20/20 | 17ms 차이 1건 |
| #704 | 실제 로그인/API 및 NVDA | 연결 실패, 서버 오류는 합성 |
| #717 | 1362 통과 | 일부 NVDA, 실제 Claude 미검증 |

U4 부분 측정: publications 1623/1645, materials 446/451, 작성자 설명 189/193. 동일 시험 반복 수치 합산 금지. #521 초기 API 1793 통과·2 실패·38 SKIP, EPERM 및 TS7016(후속 수정). 최종 CI 별도. #587 실제 설정 36.125초는 로컬 대역 단일 관측. #654 실제 S3 이전 판본, 팀 버킷 조회 및 후속 간접 확인 구분. 실제 AWS Timeout 미검증.

## 실제 운영 및 팀 기록
12/15 EKS 회원10(팀/시험 포함), 분석15(정상9·부분4·빈 결과1·실패1), 캐치카드729, 발행7, 질문9(14일 로그, 실패 포함). 링크 열람 횟수 없음. 11/14 팀장 로컬 분석 27분6초, 카드199, Claude 비용 $0.28만 포함. 개인 성과 및 EKS 성능 아님.

## 재현 계획
고정 SHA 기준 별도 로컬 사본, 개발/시험 DB 분리, Valkey, Node/Python Lockfile 사용. Web npm ci / npm run check, API npm ci / npm test (시험 DB 및 CATCHU_TEST_REDIS_URL), Worker uv sync --locked / uv run --locked pytest. 신규 실행 NOT RUN. 실제 DB Catalog 및 AWS 현재 상태 미조회. 기존 노트북 반납으로 재현 보류.

[팀 측정 원본](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/docs/CatchU_측정_숫자.md) · [CI #521](https://github.com/JminAILab/CatchU/actions/runs/43129984509) · [CI #587](https://github.com/JminAILab/CatchU/actions/runs/43994004093)

[#247](https://github.com/JminAILab/CatchU/pull/247), [#308](https://github.com/JminAILab/CatchU/pull/308), [#435](https://github.com/JminAILab/CatchU/pull/435), [#482](https://github.com/JminAILab/CatchU/pull/482), [#521](https://github.com/JminAILab/CatchU/pull/521), [#587](https://github.com/JminAILab/CatchU/pull/587), [#596](https://github.com/JminAILab/CatchU/pull/596), [#642](https://github.com/JminAILab/CatchU/pull/642), [#648](https://github.com/JminAILab/CatchU/pull/648), [#671](https://github.com/JminAILab/CatchU/pull/671), [#693](https://github.com/JminAILab/CatchU/pull/693), [#702](https://github.com/JminAILab/CatchU/pull/702), [#704](https://github.com/JminAILab/CatchU/pull/704), [#717](https://github.com/JminAILab/CatchU/pull/717)

[문서 목록](README.md)

## 판본별 증거 색인
| 판본/날짜 | 범위 | 한계 |
|---|---|---|
| [8ac5905](https://github.com/JminAILab/CatchU/commit/8ac5905dc6b28ec7a3eb9e3dfd823a99cfbd74f7) | U4 97 API/64 Web, 2258/2289 | 컴파일 JS 부분 |
| [b289406](https://github.com/JminAILab/CatchU/commit/b289406ee84b3c41d9b91a8263954354f46a1941) | 실제 로컬 발행 8건, 접근 제한 | 만료/비활성/요약 DONE DB 준비 |
| [84116dc](https://github.com/JminAILab/CatchU/commit/84116dc72f73855ef8cbd5382b0e23fddd5dffe4) | 강조 위치3148→392~409, Web860 | 합성, 이전 coverage 재측정 아님 |
| [091a1bef](https://github.com/JminAILab/CatchU/commit/091a1bef2579e4f0168e879e7a0cc2af7af3dabc) | PDF 탈퇴 최종 CI | 로컬 전체 재실행 아님 |
| [2aa4c24a](https://github.com/JminAILab/CatchU/commit/2aa4c24a946a469d1d376c2b7202faaa489bdf61) | #648 일부 NVDA | 최종 청취 아님 |
| [6cfca340](https://github.com/JminAILab/CatchU/commit/6cfca34027328894a05dbb288b491a691af81a64) | #704 실제 로그인/API 및 NVDA | 연결 실패, 서버 오류 합성 |
| [5f477636](https://github.com/JminAILab/CatchU/commit/5f4776368485823843459bf812678f35f0ad382a) | Windows Edge 및 팀장 Mac Safari | 760/1280, Android 미검증 |

## 대표 Assertion 의미 (설명용, 실행 코드 아님)
| 시험 | 기대 불변 조건 |
|---|---|
| R-04 | RR 현재 읽기 완료, 다음 요청404 |
| PDF result | DONE 중복 페이지 없음, DB 실패 receipt 없음 |
| S3 | HTTP500, DB 행 없음, 슬롯0, 다음201 |
| Auth | mutation 자동 replay 없음, 이전 unknown 유지 |
| Focus | moved=true이면 복원하지 않음 |
| Clock | offscreen/hidden 상태 elapsed 불변, 3회 cap |
| Viewport | 790/0/600/16→top95 available758 deficit0 fit true |
| Viewport | 500/0/620/8→top8 available484 deficit136 fit false |

## 추가 CI 및 Issue 근거
[초기 PDF CI](https://github.com/JminAILab/CatchU/actions/runs/42988942253), [#671 초기 CI — docs-size 실패, Web/API 성공](https://github.com/JminAILab/CatchU/actions/runs/46421047489), [#671 문서 크기 조정 후 CI 성공](https://github.com/JminAILab/CatchU/actions/runs/46422487674), [S3 Issue420](https://github.com/JminAILab/CatchU/issues/420), [홈 통합 Issue680](https://github.com/JminAILab/CatchU/issues/680), [접근성 Issue541](https://github.com/JminAILab/CatchU/issues/541). 공개 전 검수에서 Actions 실행 및 Job 메타데이터를 재조회했다. 개별 시험 원본 로그는 다시 열지 않았다.

| CI 실행 | changes | API | Web | Worker | deps-audit |
|---|---|---|---|---|---|
| 42988942253 | 성공 | 성공 | 성공 | 성공 | 성공 |
| 43129984509 | 성공 | 성공 | 성공 | 성공 | 성공 |
| 43994004093 | 성공 | 성공 | SKIP | SKIP | SKIP |
| 46421047489 | docs-size 실패 | 성공 | 성공 | SKIP | SKIP |
| 46422487674 | 성공 | 성공 | 성공 | SKIP | SKIP |

#671 초기 CI 실패는 문서 크기 제한 때문이며 제품 기능 시험 실패가 아니다. SKIP은 시험 통과로 집계하지 않는다.

## 재현 환경 준비 (미실행)
Node24.21.0/npm11.19.0/Python3.12.10은 STEP07-1-A의 고정 판본 조사값. Docker 및 PostgreSQL/Valkey 격리, 시험 DB 별도, CATCHU_TEST_REDIS_URL 셸 설정. 실제 OAuth/AI/AWS 키 없이 합성 검증 우선. Compose production API는 개발 로그인 불가, 기본 동일 Origin 앞단 부재. 실제 외부 연동은 별도 환경. 운영 DB에 시험 권한을 부여하지 않는다.
