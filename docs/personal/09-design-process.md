# 기획 및 설계 과정

> csyg0616 · CatchU 개인 기술 포트폴리오 · 2026.08–12
> 기준 소스: [`0d5214eb`](https://github.com/JminAILab/CatchU/tree/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1) · 과거 검증은 각 판본 기준. 신규 시험 미실행.

## 초기 설계
9/2 구직자 와이어프레임 35개 직접 작성, 9/4 팀 의견 11개, 유지14·수정20·삭제1·신규2 제안. 9/7 B안 베이스 선정 후 제품 정의 및 요구사항 우선으로 변경. 관계·팔로잉 등 미채택 기능은 구현 성과가 아닙니다.

![공유 구성 수정 전](https://raw.githubusercontent.com/JminAILab/CatchU/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/docs/design/2026-12-07-work-design-records/early-wireframes/images/figma-before-a08-01-share.png)

![공유 구성 수정 후](https://raw.githubusercontent.com/JminAILab/CatchU/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/docs/design/2026-12-07-work-design-records/early-wireframes/images/figma-after-a08-01-share.png)

9/14~23 공유 링크·관리·수신자 글 와이어프레임. 홈·분석 첫 글 와이어프레임은 leechaeah, 개인 인계 후 보완. 10월 초기 Share Link, 11월 Publication·PDF로 확장. 팀장 문제 정의·배치 결정과 개인 구현 구분.

## 소개 및 홈
11/15 손그림, 11~60 검토본은 AI 도구 활용. 번호는 사용자 시험 횟수가 아님. 기존 소개 첫 구현은 leechaeah. #642 시연 엔진, #676 디자인 검토 자료(제품 코드 아님), 승인된 PC 및 공통 변경 후속 적용. 모바일 전면 적용 보류.

![손그림](https://raw.githubusercontent.com/JminAILab/CatchU/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/docs/design/2026-12-07-work-design-records/home-intro-design/images/sketch-2026-11-15-1.jpg)

![시안 비교](https://raw.githubusercontent.com/JminAILab/CatchU/0d5214eb3c1577ca6a4bd9ae82f70cf12884fab1/docs/design/2026-12-07-work-design-records/home-intro-design/images/intro-11-vs-60.jpg)

#720 문서 6개·이미지 26장 보존. 일부 비교 캡처는 12/7 재생성, 합성 자료 사용. 공개 권한 불명 멘토링 원본 제외. 사용자 전환율 미측정.

근거: [#33](https://github.com/JminAILab/CatchU/pull/33), [#38](https://github.com/JminAILab/CatchU/pull/38), [#57](https://github.com/JminAILab/CatchU/pull/57), [#67](https://github.com/JminAILab/CatchU/pull/67), [#71](https://github.com/JminAILab/CatchU/pull/71), [#642](https://github.com/JminAILab/CatchU/pull/642), [#676](https://github.com/JminAILab/CatchU/pull/676), [#702](https://github.com/JminAILab/CatchU/pull/702), [#720](https://github.com/JminAILab/CatchU/pull/720)

[문서 목록](README.md)

## 설계 결정과 귀속
| 시점 | 기록 | 주의 |
|---|---|---|
| 9/2~4 | 인증 GitHub→Google, 홈/프로필 구분, 카드 모달, 공유 자료 선택 | Google 결정자·이유 미확인 |
| 9/7 | B안 선정 후 요구사항 우선 | 전체 채택 아님 |
| 9/14~23 | 공유 링크 발행·관리·수신자 글 와이어프레임 | 홈 첫 판 leechaeah |
| 11/14~24 | 소개 11~60 검토본 | AI 도구, 사용자 시험 50회 아님 |
| 11/29~12/2 | 영상 대안 검토 | 최종 제품 미채택, 발표 사용 미확인 |
| 12/2 | #676 HTML 시안 공유 | 제품 코드 아님 |
| 12/7 | #720 기록 보존 | 일부 캡처 재생성 |

소개 화면은 좌측 설명/우측 시연, 모바일 설명 후 시연, 강제 wheel navigation 제외. 60번 모바일 footer 390x700에서 709→484px 기록(시안). 홈 D 선택은 작성자 확인, 정확한 결정 이유 미확인. 파란 도토리 로고 팀장 결정 기록, 글꼴 선택 이유 미확인. PC 우선 및 Android 보류와 Mac Safari 팀 검증을 구분한다.

원본 기록: [early-wireframes](https://github.com/JminAILab/CatchU/tree/dev/docs/design/2026-12-07-work-design-records/early-wireframes), [home-intro-design](https://github.com/JminAILab/CatchU/tree/dev/docs/design/2026-12-07-work-design-records/home-intro-design), [recipient-screen](https://github.com/JminAILab/CatchU/tree/dev/docs/design/2026-12-07-work-design-records/recipient-screen).
