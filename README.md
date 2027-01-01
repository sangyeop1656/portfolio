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

---

## 03. GROUND-LSTM — 설비 센서 시계열 이상 전조 예측 프로토타입
- **저장소**: https://github.com/sangyeop1656/GROUND-LSTM
- **기술 스택**: Python, PyTorch (LSTM), scikit-learn, pytest
- **과제**: 최근 완료된 60초 시계열 데이터를 입력으로 받아, **다음 10초 내 이상 기준 초과 / `lightning_state` L→H 전환**을 분류하는 오프라인 프로토타입
- **설계 원칙 (신뢰성·누출 방지)**
  - 기업 제공 조건(`company_provided`)과 임시 실험 가정(`experimental_assumptions`)을 설정 파일로 분리
  - `scenario_id` 기준 train/val/test(70/15/15) 분리, **train 전용 scaler fit**, 미래 보간·backward fill 금지, 상수 특징 자동 제거
  - 후보 모델 4종(`compact_16x1`, `extended_24x1`, `wider_32x1`, `stacked_32x2`) 및 임계값은 **validation 지표만으로 선정** (test·hard_test는 보고용)

### 선정 모델 성능 (`compact_16x1` · 임계값 0.65 · 가상 시계열 데이터)
| 데이터 분할 | Precision | Recall | F1 | PR-AUC |
| --- | --- | --- | --- | --- |
| Validation | 0.605 | 0.650 | **0.627** | 0.477 |
| Test | 0.628 | 0.675 | **0.651** | 0.551 |
| Hard Test (범위 외 노이즈·변화율) | 0.727 | 0.600 | **0.658** | **0.751** |

*(※ 오프라인 가상 시계열 기반 프로토타입 결과이며, 실제 낙뢰 확률이나 현장 성능으로 해석할 수 없음을 명시)*

### 데모 리플레이 결과 (가상 시나리오 3종 비교)
![GROUND-LSTM 데모 리플레이 결과](./ground-lstm-demo.png)

- **위 (`all stable`)**: 정상 구간 내내 임계값(0.65) 아래(약 0.06)를 유지해 오경보 없음
- **중간 (`ground rise then h`)**: 실제 L→H 전환(100초, 파란 선) **약 15초 전(85초경)**부터 사전 알람 감지 *(빈 구간은 사건 진행 중으로 예측 평가 제외)*
- **아래 (`transient sensor spike no h`)**: 순간 센서 튐(약 115초)에도 점수 약 0.60에서 멈춰 임계값(0.65) 미만 유지 → **노이즈 오경보 방지**

---

## 04. Fillow — AI 구매주기 안내 웹 서비스 (직접 배포)
- **배포 데모**: https://fillow-ai.vercel.app *(로그인 없이 '샘플 기록으로 체험' 가능)*
- **저장소**: https://github.com/sangyeop1656/fillow-ai
- **기술 스택**: React, Vite, FastAPI, Gemini API
- **핵심 설계**: 구매주기 계산은 규칙 기반으로 처리하고 LLM(Gemini)은 설명 생성으로 분리해, API 오류 시에도 로컬 폴백으로 서비스가 끊기지 않게 구성했습니다.

![Fillow 메인 화면](./fillow-ai-home-2027-01-01-150742-2.png)

---

## 05. LESS — AI 기반 스킨케어 웰니스 서비스 (해커톤)
- **활동**: 멋쟁이사자처럼 대학 14기 · AAC · Wellness House 웰니스 해커톤 (2026.08)
- **저장소**: [Backend (LESS_BN)](https://github.com/WELL-LESS/LESS_BN) · [Frontend (LESS_FN)](https://github.com/WELL-LESS/LESS_FN)
- **기술 스택**: Python, FastAPI, OpenAI API(`gpt-4.1-mini`, Vision · Web Search), JSON, Supabase, Flutter, OpenAPI v1
- **역할**: **AI 평가 기준 설계 · 4단계 프롬프트 파이프라인 설계 · OpenAI API 연동**
- **핵심 구현**
  - 피부과학 연구 및 다축 분류 체계를 참고해 **6개 피부 지표 → 자체 3축(O/C/D · S/R · P/N) 12유형 피부 프로필** 설계 *(※ 임상 검증 모델이 아닌 해커톤용 자체 규칙)*
  - **6개 대표 성분군** 기준, 기본 100점에서 필요 성분 부족(최대 −40)·낮은 관련성(최대 −15)·제품 간 중복(루틴 최대 −20)을 차감하는 **설명 가능한 감점형 평가 알고리즘**(`LESS_SIX_INGREDIENTS_1.0 / 1.1`) 설계
  - **4단계 LLM 파이프라인** 분리: Prompt 1(피부 프로필 분류) → Prompt 2(제품 사진 식별·웹 검색 전성분·개별 평가) → Prompt 3(전체 루틴·제거 후보) → Prompt 4(대체 제품 검색·전후 점수 비교)
  - 전성분 미확보·인식 실패 시 추측 금지 및 **`insufficient_data`** / **`VERIFY_FIRST`** 반환으로 할루시네이션 차단

<img src="./less-ai-routine.png" alt="LESS AI 루틴 분석 화면" width="280" />

---

## 수상 경력 및 학술 실적
| 일자 | 구분 | 내역 | 주관 |
| --- | --- | --- | --- |
| 2026.11 | 동상 | 캡스톤 디자인 (HATCH · 팀장) | 청주대학교 |
| 2026.08 | 특별상 | CJUPC 2026 코드트리 경진대회 | 청주대학교 SW중심대학사업단 |
| 2026.05 | 공동저자 | 한국정보처리학회 학술대회 논문 게재 | 한국정보처리학회 |
| 2026 | 장려상 | AI 멘토링 경진대회 | 한국교통대학교 |
