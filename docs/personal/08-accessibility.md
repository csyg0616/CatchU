# 웹 접근성

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 검증 원칙
정적 ARIA 시험, DOM 초점, NVDA 직접 청취, 실제 API 연동을 분리합니다. 전체 WCAG 준수 인증은 아닙니다.

| PR | 개선 및 검증 | 한계 |
|---|---|---|
| #596 | persistent role=status, 정상/근거 없음/실패/한도 구분, NVDA 고정 응답 | 실제 AI 미검증 |
| #647 | double rAF + 200ms fallback, 초점 유실 시 복귀 | Paint 및 타이머 시각 보장 없음 |
| #657 | 숫자 입력 적용 버튼, pointer/blur 경쟁 | 모든 모바일 기기 미검증 |
| #664/#668 | reload ticket, 사용자 입력 감지, 의미 있는 초점 대상 | 일부 합성 NVDA |
| #671 | 두 단계 스크롤 복원, 사용자 이동 존중 | 실제 터치·API 미검증 |
| #693 | 저장 전 초점 기록, 이동 이력 확인, preventScroll | 합성 96/96, 실제 NVDA 미검증 |
| #717 | 연결 해제 열 때 초점 유지, 취소 DELETE 0 | NVDA 내부 원인 미확정 |
| #704 | 제목 이후 일회성 안내, 실제 로그인/API 및 연결 실패 청취 | 서버 오류는 합성 |
| #659/#703 | 제목 구조, aria-current 중복 갱신 제한 | 전체 보조기술 미검증 |
| #437/#513 | sticky 여백, 모달 내부 재인증 안내 | native dialog 기반은 팀 구현 |

#717 초기 취소 버튼 자동 초점 이후 NVDA 탐색과 Enter가 확인 클릭으로 이어짐. 설계 철회 후 인라인 그룹, 취소·Escape·같은 버튼 닫기, 완료와 조회 실패 분리. 최종 전체 Web 1362 통과; 최종 청취는 닫기 중심, 실제 Claude 별도 팀 검증.

#693 2×2×2×4×3=96 조합, 수정 전 body 96건→수정 후 원래 요소 96건. 사용자 이동 시 복귀하지 않음. #671 신규 22·브라우저 18 통과, 원래 목표 scrollTop을 clamp 값으로 대체하지 않음.

근거: [#437](https://github.com/JminAILab/CatchU/pull/437), [#513](https://github.com/JminAILab/CatchU/pull/513), [#596](https://github.com/JminAILab/CatchU/pull/596), [#647](https://github.com/JminAILab/CatchU/pull/647), [#657](https://github.com/JminAILab/CatchU/pull/657), [#659](https://github.com/JminAILab/CatchU/pull/659), [#664](https://github.com/JminAILab/CatchU/pull/664), [#668](https://github.com/JminAILab/CatchU/pull/668), [#671](https://github.com/JminAILab/CatchU/pull/671), [#693](https://github.com/JminAILab/CatchU/pull/693), [#696](https://github.com/JminAILab/CatchU/pull/696), [#703](https://github.com/JminAILab/CatchU/pull/703), [#704](https://github.com/JminAILab/CatchU/pull/704), [#717](https://github.com/JminAILab/CatchU/pull/717)

[문서 목록](README.md)

## 실제 초점 함수 재조회
[focus-after-save.ts](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/lib/focus-after-save.ts) 발췌:
```typescript
if (!held || moved || !held.isConnected || held.disabled) return null;
const active = doc.activeElement as ActiveLike | null;
const lost = active === null || active === doc.body || active.isConnected === false
  || (active !== held && active.contains?.(held as never) === true);
if (!lost) return null;
held.focus({ preventScroll: true });
return held;
```
useFocusAfterSave는 saving 중 focusin capture listener로 이동 이력을 보존하고 종료 시 제거한다. 단순히 현재 body인지 검사하면 중간에 다른 버튼으로 이동했다가 다시 body로 빠진 경우를 놓친다.

## 접근성 검증 상세
| 사례 | 구현/관측 | 제한 |
|---|---|---|
| #535/#538/#540 | 재인증, 잘못된 비밀번호 복귀, GitHub 새 탭 후 복귀 | 합성 발행본 |
| #542/#596 | 고정 stream에서 완료 누락→persistent status, 정상만 완료 | 실제 AI 아님 |
| #647 | 5/5 선택 상태 불일치, double rAF+200ms fallback | 원인 미확정, paint 보장 없음 |
| #657 | 숫자 키보드 적용 버튼, pointerup 후 최대500ms click 대기 | 모든 기기 미검증 |
| #664/#668 | reloadTicket, watchUserInput, keepSwitchInView | loading 중복 안내 미해결 |
| #671 | 원래 목표 보존, 1px 허용, 설명 도착 후 조건부 복원 | 터치/스크롤바 미검증 |
| #693 | 96 조합, 특수16, 인증4, 신규7 관련45 | 합성 브라우저 |
| #717 | 초기 자동 초점 철회, DELETE 0/1, 완료와 조회 분리 | 최종 전체 청취 아님 |
| #704 | h1 focus 후300ms 일회성 안내, 실제 API 성공/연결 실패 | 서버 오류 합성 |

NVDA Windows11 Chrome157 NVDA2026.2 기록. #717 내부 원인 미확정이며 종료 시 초점 복귀에 별도 사용자 이동 guard가 없는 한계. #659 inactive 제목/설명은 1px clip, active demo만 노출. #703 aria-current 변경 시에만 갱신. 전체 WCAG 준수 주장 금지.
