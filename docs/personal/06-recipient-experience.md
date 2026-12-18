# 수신자 근거 탐색

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 상태 및 근거 이동
recipient-store는 generation/abort로 오래된 조회를 차단. 404 unavailable, 401 password, 갱신 실패 시 기존 자료 유지. Grant sessionStorage, 429 수동 재시도. snapshot-jump는 프리셋·항목·필드·UTF-16 범위 및 notice sequence 관리. 범위 오류는 항목 이동으로 대체. 새 근거는 접힌 영역을 열고 같은 근거의 수동 접기는 존중. ResizeObserver로 높이 측정, 숨겨진 요소 제외.

## 반응형
1200px 이상 자료와 AI 독립 영역. Wheel delta 정규화, EDGE_GAP 12, 페이지와 내부 스크롤 전달. 좁은 화면은 원래 근거 버튼 또는 slot으로 복귀. focus preventScroll, flushSync, scrollIntoView, RAF 및 600ms settle, 사용자 입력 시 취소. DOM 순서 AI 요약→자료→Q&A→JD. AI 검색·생성 및 JD 서버는 팀원 구현.

## 검증
#482 강조 위치 약 3148px→392~409px 합성 브라우저. #648 21 폭 변경, 22 초점 전달, 20 불필요 이동 방지, 16 상태 보존 조건 검사. 일부 NVDA 이전 판본, 최종 직접 청취·실제 AI·터치 미검증. 로컬 전체 1196 통과/1 실패, CRLF 추정 미확정, CI 통과.

근거: [#368](https://github.com/JminAILab/CatchU/pull/368), [#482](https://github.com/JminAILab/CatchU/pull/482), [#611](https://github.com/JminAILab/CatchU/pull/611), [#633](https://github.com/JminAILab/CatchU/pull/633), [#648](https://github.com/JminAILab/CatchU/pull/648), [#656](https://github.com/JminAILab/CatchU/pull/656), [#688](https://github.com/JminAILab/CatchU/pull/688), [#696](https://github.com/JminAILab/CatchU/pull/696)

코드: [`web/src/features/recipient/recipient-workspace.ts`](https://github.com/JminAILab/CatchU/blob/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/web/src/features/recipient/recipient-workspace.ts)

[문서 목록](README.md)

## 함수 및 상태 책임 (이전 코드 분석)
| 모듈 | 책임 |
|---|---|
| recipient-store.ts | generation, AbortController, 최신 grant, retryAt |
| snapshot-jump.ts | preset/target/notice sequence, UTF-16 범위 검사 |
| fold-text.tsx | p/li line height, ResizeObserver, 새 강조 자동 펼침 |
| recipient-workspace.ts | WIDE_QUERY1200, EDGE_GAP12, wheelPixels line40, 복귀 reducer |

```mermaid
sequenceDiagram
 participant U as Recipient
 participant J as Snapshot Jump
 participant V as View
 participant D as DOM
 U->>J: EvidenceLocation
 J->>J: validate item and range
 J->>V: preset and target
 V->>V: unfold if new highlight
 V->>D: render highlight
 J->>D: focus and scroll
 U->>V: return on narrow layout
 V->>D: original button or slot
```
잘못된 범위는 항목 이동만 수행한다. 같은 근거의 수동 접기 상태는 유지한다. 강조 위치는 queueMicrotask 이후 DOM에서 찾는다. 넓은 화면에서는 자료 칸 스크롤, 좁은 화면에서는 복귀 버튼을 제공한다. focus preventScroll→flushSync→scrollIntoView 순서와 RAF/600ms settle, 사용자 입력 시 취소. DOM 순서는 AI 요약→자료→Q&A→JD로 시각 배치와 다를 수 있다.

## 검증 및 한계
#633 생성문 12→6줄, 작성자 설명18→12줄 접기; 실제 텍스트를 자르는 대신 높이를 제한한다. #648 합성 11자료·6질문, 폭 변경21, 초점 전달22, 불필요 이동 방지20, 상태 보존16 조건. 실제 AI 품질과 모바일 터치 미검증. #688 760px 이상 PC 스타일은 1200px workspace 경계와 별개.
