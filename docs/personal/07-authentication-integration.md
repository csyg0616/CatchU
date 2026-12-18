# 공통 인증 및 비동기 상태

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 서버와 브라우저 경계
팀 인증 서버: Access 15분, 세션 절대 7일, Refresh idle 24시간, rotation 및 재사용 시 세션 폐기. 개인 FE: Access Token 메모리, Session Generation, Ticket, LoginAttempt, SessionScope, Single Flight.

## Cookie 경쟁
JS 응답 무시만으로 Set-Cookie 적용을 막을 수 없어 Refresh·Logout·개발 로그인·Google 완료를 공통 catchu-auth-session Web Lock으로 조정. 탭 내부 Promise tail, 지원 환경 Web Locks, localStorage 난수 Marker 및 동일 Marker 로그아웃 BroadcastChannel. Lock callback 시작 후 오류를 미지원 fallback으로 재실행하지 않음. Lock 대기 상한 없음.

Refresh 특정 500 INTERNAL_ERROR 한 번 재시도, 무응답 자동 재시도 없음. GET 조건부 한 번 replay, 변경 요청 자동 replay 금지, LINK_PASSWORD 오류 제외. Google attempt sessionStorage에 state/token/next/expiresAt/sent, 요청 전 sent 기록, 중복 Map, storage 실패 시 전송 금지. 서버 OAuth는 팀원 구현.

## 업무 상태
미저장 Registry, 이전 결과 불명과 현재 인증 거부 분리. #435 수정 전 4개 실패, 수정 후 712 통과. 홈 /me 이후 CONNECTED일 때 분석 요약 조회, 실패와 미연결 구분. 429 수동 동일 키 재시도 및 재시도 가능 분석은 새 키.

## 검증 한계
#308 10/16 394/394 및 실제 로컬 API/DB 두 탭, 전환 OFF 604/604·ON 83/83 별도 판본. 실제 Google 및 HTTPS 과거 판본 확인, 최종 Google/Refresh 경쟁 전수 미검증. Web Locks 미지원 환경 보장 제한, 앱 자동 replay 금지가 네트워크 계층 재전송 금지는 아님.

근거: [#308](https://github.com/JminAILab/CatchU/pull/308), [#333](https://github.com/JminAILab/CatchU/pull/333), [#358](https://github.com/JminAILab/CatchU/pull/358), [#370](https://github.com/JminAILab/CatchU/pull/370), [#386](https://github.com/JminAILab/CatchU/pull/386), [#417](https://github.com/JminAILab/CatchU/pull/417), [#435](https://github.com/JminAILab/CatchU/pull/435), [#437](https://github.com/JminAILab/CatchU/pull/437), [#438](https://github.com/JminAILab/CatchU/pull/438), [#513](https://github.com/JminAILab/CatchU/pull/513), [#522](https://github.com/JminAILab/CatchU/pull/522)

코드: [`web/src/lib/auth-session.ts`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/lib/auth-session.ts) · [`web/src/lib/auth-refresh.ts`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/lib/auth-refresh.ts)

[문서 목록](README.md)

## 서버 계약과 Runtime 내부
팀 서버: SHA256 난수 refresh hash, 미사용 토큰 부분 UNIQUE, 행 잠금, 재사용 시 revoke commit 후 오류. 개인 FE: login/restore/logout/session absent에서 generation 변경, 동일 refresh/reauth는 유지. Ticket과 LoginAttempt로 오래된 결과 폐기. React useSyncExternalStore 및 SessionScope key로 회원 상태 분리.

```mermaid
sequenceDiagram
 participant T as Tab
 participant R as Runtime
 participant L as Web Lock
 participant A as API
 T->>R: 401 AUTH_INVALID
 R->>L: acquire common lock
 R->>R: check generation and marker
 R->>A: refresh
 A-->>R: token and cookie
 R->>L: release
 alt eligible GET
 R->>A: replay once
 else mutation
 R-->>T: no automatic replay
 end
```
Single flight는 generation별 promise identity로 정리한다. Web Lock callback 시작 후 오류는 fallback으로 다시 실행하지 않는다. marker는 token이 아닌 난수이며 불일치 시 잠금 밖 restore 한 번, 불가하면 relogin-only. BroadcastChannel은 같은 marker 로그아웃 완료만 전달한다. 특정 500 INTERNAL_ERROR 한 번 retry, 무응답 retry 없음. 401 AUTH_INVALID와 LINK_PASSWORD 오류를 구분한다.

## Google 및 업무 화면
Google attempt sessionStorage 키 catchu.auth.google-attempt, state/loginAttemptToken/next/expiresAt/sent. sent를 요청 전 기록, storage 실패 시 전송하지 않음, 동일 입력 중복 Map, 응답 유실 sent 유지. 서버 PKCE/nonce/RS256 및 600초 attempt는 팀 구현. #333 분석 200/202 응답 검사, 429 수동 동일 키, #358 연결 해제 후 기존 확인 허용, #386 retry.allowed 새 키, #438 /me→CONNECTED→summary. #417 not-sent/discarded 구분, #435 이전 결과 불명 보존. #522 build/example flag true와 런타임 absent false 구분.

## 검증 시점
10/15 cookie 경쟁 발견, 10/16 394/394 실제 로컬 두 탭, 10/29 실제 Google 및 15분 만료, 10/30 두 실제 계정, 11/3 HTTPS dev9805502 Cookie 확인. [Issue #286](https://github.com/JminAILab/CatchU/issues/286), [#251](https://github.com/JminAILab/CatchU/issues/251). 최종 Google 경쟁 미검증. Chromium 네트워크 계층 재전송 관측은 앱 replay 금지와 별개.
