# QA · 출시 체크리스트 — BunnyRunning

`D11-QA` · v1.1 · `Draft` · QA 테스터

## 1. 목적
출시 판정 기준입니다.

## 2. 버그 등급
| 등급 | 기준 | 출시 조건 |
|---|---|---|
| 치명 | 진행 불가 · 크래시 · 광고가 화면을 막아 조작 불가 | 0건 |
| 높음 | 규칙이 의도와 다름 | 0건 목표 |
| 보통 · 낮음 | 불편 · 보기 문제 | 목록 관리 |

## 3. 테스트 케이스
| TC ID | 확인 방법 | 기대 결과 | 관련 | 등급 |
|---|---|---|---|---|
| `TC_001` | 최고 점수 갱신 후 앱 종료 · 재실행 | BEST 유지 | [S-02](common_needFix.md) | 높음 |
| `TC_002` | 두 판 연속 플레이 | 떠오르는 숫자가 +1부터 다시 시작 | [S-05](common_needFix.md) | 보통 |
| `TC_003` | 씬 이동 버튼 5번 연타 | 한 번만 이동 | [S-04](common_needFix.md) | 높음 |
| `TC_004` | 당근 버튼 연타 | 0.4초 간격으로만 나감 | [S-03](common_needFix.md) | 높음 |
| `TC_005` | 공중에서 점프 3번 | 2번째까지만 점프 | [S-06](common_needFix.md) | 높음 |
| `TC_006` | 발판 끝을 지난 직후 점프 | 점프 됨 (코요테 타임) | [S-16](common_needFix.md) | 보통 |
| `TC_007` | 앱 켜고 첫 2판 사망 | 전면 광고 없음 | [S-17](common_needFix.md) | 높음 |
| `TC_008` | 3번째 사망 | 전면 광고 1번, 닫으면 게임오버 창 | [S-01](common_needFix.md) | 치명 |
| `TC_009` | 배너 표시 중 플레이 | 점프 · 공격 버튼이 가려지지 않음 | [Business Model](planner_Monetization.md) §4 | 치명 |
| `TC_010` | 비행기 모드에서 게임오버 | 광고 없이 진행, 이어하기 버튼 비활성 | [Business Model](planner_Monetization.md) §7 | 보통 |
| `TC_011` | 출시 빌드에서 광고 ID 확인 | 테스트 ID(`ait-ad-test-*`) 없음 | [REQ_111](planner_Requirements.md) | 치명 |
| `TC_012` | 게임오버 → 다시 시작 30번 | 크래시 · 느려짐 없음 (오브젝트 풀) | [밸런스](planner_Balance.md) §4 | 치명 |

## 4. 환경 기준 (정할 것 → [F-08](common_needFix.md#8-정할-것))
| 항목 | 제안 |
|---|---|
| 실행 환경 | itch.io WebGL (Chrome·Safari) |
| 목표 FPS | 60 (WebGL), 최소 30 |
| 로딩 시간 | 첫 실행 5초 안 (빌드 용량 · 압축 설정 확인) |
| 화면 | 가로 고정 (`LandscapeMode`), 노치 · 홈 바 영역에 버튼 없음 |

## 5. 출시 준비
| 항목 | itch.io · Game Jolt | 상태 |
|---|---|---|
| 입점 · 계정 | 개인 계정 가능 | 대기 |
| 소개 이미지 | ✅ `StoreImages/` 있음 | 일부 |
| 광고 ID | 광고 없는 빌드 | 대기 |
| 개인정보처리방침 | 광고 · 로그가 없으면 간단하게 | 대기 |
| 라이선스 표기 | 라이선스 확인 | 대기 ([F-03](common_needFix.md)) |

## 6. 출시 판정
- [ ] 치명 버그 0
- [ ] [리소스](designer_Resources.md) 라이선스 전부 확인
- [ ] [사업화 · 법무](owner_Legal.md) 전 항목 완료
- [ ] 개발용 패키지 제거 확인 ([F-06](common_needFix.md))
