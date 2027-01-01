# portfolio
AI 응용·소프트웨어 개발 포트폴리오

## 01. HATCH — AI 기반 팀원 매칭·협업 관리 앱
- **역할**: 팀장 · 서비스 기획 및 설계 · AI 성능 평가 기준 설계 및 검증 · Google Play 출시(AAB 빌드·서명)
- **성과**: 캡스톤 디자인 동상 · Google Play 스토어 정식 배포 완료

### 설계 다이어그램

#### 1. 정보구조도 (IA)
![HATCH 정보구조도](./hatch-ia.png)
- [피그마에서 크게 보기](https://www.figma.com/design/1bu6zSSOUwTqMcWiDWXQtc/%EC%A0%95%EB%B3%B4%EA%B5%AC%EC%A1%B0%EB%8F%84?t=IlxhguDwFS7EKPYz-1)

#### 2. 유저 플로우 (핵심 AI 기능)
![HATCH AI 유저 플로우](./hatch-userflow-ai-core-2.png)
- [전체 10개 플로우 피그마에서 크게 보기](https://www.figma.com/design/qq0ILs6MPUginm2tiOS9R2/%EC%9C%A0%EC%A0%80%ED%94%8C%EB%A1%9C%EC%9A%B0?node-id=0-1&p=f&t=IlxhguDwFS7EKPYz-0)

#### 3. 스윔레인 다이어그램 (사용자 · 시스템 · AI 협업 흐름)
![HATCH 스윔레인 다이어그램](./hatch-swimlane.png)
- [피그마에서 크게 보기](https://www.figma.com/design/diD6iiu4b1TgK6xwOzIwed/%EC%8A%A4%EC%9C%94-%EB%A0%88%EC%9D%B8-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8?t=IlxhguDwFS7EKPYz-0)

### 프로젝트 포스터
![HATCH 프로젝트 포스터](./hatch-poster.png)
*(※ 후보 모델을 직접 비교·평가한 결과, 성능이 더 우수했던 팀원 모델(Mistral 7B)을 최종 채택했습니다.)*

### AI 성능 평가 결과 (평가 기준 설계 및 검증)
| 평가 항목 | 검증 대상 | 주요 수치 |
| --- | --- | --- |
| 팀원 평가 (행동 근거 추출) | 대화 90건 | 역량 종류 일치 **86.67%** · 완전 일치 **63.33%** · JSON 유효율 **100%** |
| 대화 요약 | 대화 500건 | 의미 유사도(Soft F1) **0.6907** · JSON·출력 구조 준수율 **100%** |

---

## 02. TCN 기반 스마트 바이오 공정 이상 탐지 (공동저자 논문)
- **학술대회**: 한국정보처리학회 학술대회논문집 제33권 1호 (2026.05, 483~485쪽)
- **데이터**: 실제 바이오 설비 냉각 시스템 22개월 · 온도 센서 6종
- **접근**: Isolation Forest(상위 0.5%, 20분 연속 확정 이상 라벨) → TCN(과거 120분 시계열) 2단계 구조
- **성과**: ROC-AUC **0.9988** · AP **0.971** · Precision **0.9479** · Recall **0.9101** · F1-score **0.9286**

![TCN 기반 스마트 바이오 공정 이상 탐지 포스터](./bio-tcn-poster.png)
