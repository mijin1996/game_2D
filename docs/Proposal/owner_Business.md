# 사업 검토 — BunnyRunning

`D01-BIZ` · v1.1 · `Draft` · 대표

## 1. 목적
출시 타당성과 사업 조건을 검토합니다. 사업계획서와 정부지원사업 신청서 작성에 활용합니다.
게임 내용은 [컨셉](planner_Concept.md)에, 정해야 할 것은 [needFix](common_needFix.md) 8절에 있습니다. 이 문서의 숫자는 **목표 · 가정**입니다.

## 2. 한 장 요약
| 항목 | 내용 | 상태 |
|---|---|---|
| 게임 이름 | BunnyRunning | 확정 (상표 확인 필요 → [사업화 · 법무](owner_Legal.md)) |
| 한 줄 정의 | 누르는 시간만큼 뛰어오르는 토끼가 발판을 건너고 당근으로 달팽이를 물리치는 2D 무한 러너 | 확정 ([컨셉](planner_Concept.md)) |
| 최종 방향 | 한 손 · **30 ~ 45초** 고회전 기록 도전, "아깝다, 한 판 더" | needFix §7 결정 |
| 장르 | 하이퍼 ~ 하이브리드 캐주얼 러너 | 확정 |
| 플랫폼 · 유통 | itch.io · Game Jolt — 소개 자료 있음 (`StoreImages/`) | 채널 우선순위 결정 → [F-01](common_needFix.md#8-정할-것) |
| 타깃 | 한 손으로 틈틈이 즐기는 모바일 캐주얼 유저, 광고 기반 무료 게임 이용자 | 확정 |
| 수익 모델 | 광고 (배너 · 전면 · 보상형 이어하기) → [Business Model](planner_Monetization.md) | 확정 방향 |

## 3. 유통 채널 비교
| 채널 | 수익 | 장점 | 확인할 것 |
|---|---|---|---|
| itch.io · Game Jolt | 무료 배포 · 후원 | 빠른 공개 · 피드백 | 광고 SDK가 동작하지 않음 → 광고 없는 빌드 따로 |
| Google Play · App Store | 광고 네트워크 · 인앱결제 | 가장 큰 시장 | 광고 SDK 교체 필요 |

## 4. 경쟁작 비교
> 유형으로 적었음. 실제 경쟁작 3개 선정 및 작성 필요 (담당: 대표, 협업: 기획자) → [F-02](common_needFix.md#8-정할-것)

| 유형 | 보통의 Business Model | 이 게임의 차별점 |
|---|---|---|
| 수집형 러너 (쿠키런 류) | 캐릭터 · 펫 판매 | **점프 높이 조절 + 던지는 공격**, 30초짜리 짧은 판 |
| 원버튼 하이퍼 캐주얼 러너 | 광고 | 공격이 있어 피하기 · 처치를 고름 |

## 5. 목표 지표 (KPI) — 가정
| 지표 | 목표 (예시값) | 확인 방법 |
|---|---|---|
| 한 판 평균 시간 | 30 ~ 45초 | [로그](planner_Analytics.md) `evt_run_end.play_sec` (needFix [S-14](common_needFix.md)) |
| 하루 1인당 판 수 | 8판 | `evt_run_start` |
| D1 재접속률 | 25% | `evt_session_start` |
| 전면 광고 노출 / DAU | 2회 | `evt_ad_show` |
| 보상형 이어하기 시청률 | 판의 15% | `evt_ad_reward` |

## 6. 개략 예산 (1인 개발)
| 항목 | 내용 |
|---|---|
| 인건비 | 1인 (기획 · 개발 겸임) |
| 에셋 | 무료 · 구매 에셋 → [리소스](designer_Resources.md) 라이선스 확인 |
| 유통 | itch.io · Game Jolt 무료 |
| 서버 | 없음 (기록은 기기 저장) |
| 사업자 · 법무 | [사업화 · 법무](owner_Legal.md) |

## 7. 개략 일정
**[타임라인] 출시까지 (제안)**
```mermaid
gantt
  title 출시까지 (제안)
  dateFormat YYYY-MM-DD
  axisFormat %m/%d
  section 개발
  기록 루프 정상화 (우선순위 1) :a1, 2026-11-24, 7d
  레벨업 체감 · 달팽이 점수 (우선순위 2) :a2, after a1, 10d
  광고 연결 · 이어하기 (우선순위 3) :a3, after a2, 7d
  section 출시 준비
  로그 · QA · 출시 자료 :b1, after a3, 10d
  사업자 · 입점 신청 :b2, 2026-12-08, 21d
  section 출시
  출시 :milestone, m1, after b1, 0d
```

## 8. 리스크와 대응
| 리스크 | 영향 | 대응 |
|---|---|---|
| 광고가 실제로 호출되지 않음 ([S-01](common_needFix.md)) | 출시해도 매출 0 | REQ 우선순위 3 → 출시 전 Must |
| 5단 점프로 낙사가 거의 없음 ([S-06](common_needFix.md)) | 긴장감 · 재도전 동기 약함 | 2단 점프 + 코요테 타임 ([S-16](common_needFix.md)) |
| 광고 피로 | 짧은 판 × 잦은 광고 = 이탈 | 첫 1 ~ 2판 광고 없음 ([S-17](common_needFix.md)) |
| 개발용 패키지가 빌드에 포함 (OpenAI · MCP 플러그인) | 빌드 용량 · 보안 | 출시 빌드에서 제거 ([F-06](common_needFix.md)) |

## 9. 결정 (Gate P0 → P1)
- [ ] 1차 유통 채널 확정 ([F-01](common_needFix.md))
- [ ] 경쟁작 3개 ([F-02](common_needFix.md))
- [ ] 출시 목표일 ([F-13](common_needFix.md))
