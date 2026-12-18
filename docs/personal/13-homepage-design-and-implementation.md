# 홈페이지 디자인 및 구현

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 설계 및 구조
기존 소개 첫 구현은 leechaeah. 11/15 손그림과 AI 활용 11~60 HTML 검토본, #642 제품 구현. #676 디자인 자료만, #684 등 공통 스타일 후속 적용, #702 PC 홈. 모바일 전면 적용 보류.

![시안 비교](https://raw.githubusercontent.com/JminAILab/CatchU/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/docs/design/2026-12-07-work-design-records/home-intro-design/images/intro-11-vs-60.jpg)

```mermaid
flowchart TD
 R[LandingRoot] --> M[mountLanding]
 M --> S[Scope]
 M --> H[Hero Player / DemoClock]
 M --> C[Story Controller]
 M --> P[Recipient Controller]
 H --> V[SceneRenderer]
 C --> V
 P --> V
 V --> T[PointerPath]
 C --> F[Viewport Fit]
 P --> F
```
Scope 역순 cleanup, 예외 격리, frame 중복 예약 방지. DemoClock 7장면 51600ms, 최대3회 154800ms 활성 시간, inView/visible/ready/reduced/failed/done 조건. Story 13단계, Recipient 6단계, scroll은 단계 선택(시간 scrub 아님), 28px hysteresis/120ms settle, dt cap100ms. Segment 시간 선형 매핑. Viewport Fit: header offset, gutter 8 또는16, available=max(0,H-header-2g), deficit=max(0,required-available). 숨은 target 대기, 내부 스크롤, Reduced Motion 정적 결과. JS 비활성 정적 대체와 스크립트 다운로드 실패는 다름.

## 회원 홈
760px 이상 PC, 계정→다음 행동→미리보기→이용 방법. 기존 업무 상태 유지. 조회 실패와 미연결 분리. 미리보기 가시성 및 탭 비활성 정지. 폭 경계에서 펼침 초기화 한계.

![회원 홈](https://raw.githubusercontent.com/JminAILab/CatchU/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/docs/design/2026-12-07-work-design-records/home-intro-design/images/home-after-702.png)

## 검증
#642 1175 통과, desktop/mobile 19/19(에뮬레이션 포함), 실제 기기 전수 아님. #702 실제 탭19/20(17ms 차이), 모의20/20, 캡처 포함6/25 실패 vs 제외0/25. 12/7 팀장 Mac Safari 별도 확인. #676 로고 중복 제거 3853612→83592 bytes(97.8%), intro Base64→WOFF2 3033531→289953 bytes(90.44%): 시안 파일 크기이지 운영 속도 아님. 실제 FPS/LCP 미측정.

근거: [#642](https://github.com/JminAILab/CatchU/pull/642), [#652](https://github.com/JminAILab/CatchU/pull/652), [#659](https://github.com/JminAILab/CatchU/pull/659), [#676](https://github.com/JminAILab/CatchU/pull/676), [#684](https://github.com/JminAILab/CatchU/pull/684), [#702](https://github.com/JminAILab/CatchU/pull/702), [#703](https://github.com/JminAILab/CatchU/pull/703), [#704](https://github.com/JminAILab/CatchU/pull/704), [#720](https://github.com/JminAILab/CatchU/pull/720)

시험: [`web/test/landing.test.mjs`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/test/landing.test.mjs) · [`web/test/home-pc.test.mjs`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/test/home-pc.test.mjs)

[문서 목록](README.md)

## 실제 함수 발췌 (고정 판본 재조회)
[demo-clock.ts](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/features/landing/playback/demo-clock.ts):
```typescript
get running() {
  return this.inView && this.visible && this.ready && !this.reduced && !this.failed && !this.done;
}
advance(ms: number) {
  if (this.running) this.elapsed = Math.min(this.duration * HERO_REPEATS, this.elapsed + Math.max(0, ms));
}
```
[viewport-fit.ts](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/features/landing/playback/viewport-fit.ts):
```typescript
export function planFit(height: number, header: number, required: number, gutter: number): FitPlan {
  const available = Math.max(0, height - header - 2 * gutter);
  return { top: header + Math.max(gutter, (height - header - required) / 2), available, deficit: Math.max(0, required - available), fit: required <= available };
}
```
## 엔진 내부 (STEP06-1 분석 재구성)
| 모듈 | 알고리즘 |
|---|---|
| Scope | 역순 disposer, 개별 예외 격리, frame handle 중복 방지 |
| DemoClock | durations [6000,8000,8500,6000,7000,9600,6500], 합51600, 최대154800 활성 ms |
| SceneRenderer | stamp summary:scene:completed, data-from inclusive/until exclusive, Array.from typing(코드 포인트) |
| PointerPath | anchor 정규화, smoothstep, 이동/클릭/hold/dwell, resize invalidate |
| HeroPlayer | 가시 높이 min(stage*.55,viewport*.58), 폭 .75, entrance720ms, first tick 2500ms 검사 |
| Story/Recipient | 단계 선택 hysteresis28px/settle120ms, dt cap100ms, target 가시성 대기 |
| Gallery | .02px/ms modulo, 수동 pause 유지 |
| Viewport | width<=760 또는 height<=700 gutter8, 그 외16; header ResizeObserver |

Story 13단계(4/3/2/4), Recipient 6단계. Segment=[scene,from,to,duration], mapStep 선형 매핑; scroll은 단계 선택이지 시간 scrub 아님. 모바일 unit clamp400~520(H*.65), recipient desktop260~310(H*.36). readableRect는 작은 대상 전체 노출, 큰 대상은 가용 높이의 .6 이상 겹침을 사용한다. 실제 Controller 전체 복원 알고리즘은 이번에 재조회하지 않았다.

## 회원 홈 미리보기
6 figure 중 3개 재생, 수동 선택 우선, 자동 가시성 .5 이상, 기존 active와 차이 .2 미만이면 유지. userPaused와 manual 분리. reduced motion에서는 수동만. useCarryMainFocus는 PC 경계 전환 후 body에 초점이 있을 때 같은 역할 요소로 전달한다. 펼침 상태는 폭 변경 시 초기화될 수 있다. IntersectionObserver 부재 시 자동 재생 보장 없음.

## 시안과 제품의 차이
#676 docs-only 29파일, 로컬 START.html, 합성 auth/save/publish, localStorage/IndexedDB. 로고 중복 및 Base64 제거는 시안 파일 크기 개선. #684 PC>=760 17px, 공통 글꼴·브랜드·Google G. #702 PC 홈, 기존 상태/API 유지. #704 reducedPick 공통화. #687 팀원 제품 흐름 반영은 개인 신규 구현으로 집계하지 않는다. #642 44파일 +8538/-3293은 PR 전체 변경량이지 수기 코드량 아님.

## 시험 조건
Clock 7000ms→scene1 local1000, hidden/offscreen 60000ms 추가해도 불변, cap 3회. planFit 두 경계 예시는 [검증 문서](11-testing-and-validation.md). 실제 JS 다운로드 실패 시 정적 대체 보장 없음, 첫 tick 검사는 지속 watchdog 아님. 실제 FPS/LCP, 전체 모바일 실기기 미측정.
