<div align="center">

**빅데이터 기반 AI활용 앱&웹 개발자(풀스택) 과정 팀 프로젝트 저장소**

</div>

---

## 📌 Projects

### 😴 [sleep_detector](https://github.com/eunbipark0223-max/sleep_detector) — AI 기반 상용차 운전자 졸음 감지 및 능동형 안전 대응 서비스

> 스마트폰 카메라 1차 분석 + 서버 AI 2차 판정으로 운전자의 졸음을 감지하고, 단계별 경고 · 음성 퀴즈 · 휴게 안내 · 관리자 긴급 대응으로 졸음운전 사고를 예방하는 서비스

- **기간**: 2026.10.12 ~ 2026.11.26 (6주)
- **문제**: 사고 100건당 사망자 13.4명(과속의 1.9배)인 졸음운전, 자가용 대비 2.8배 높은 사업용 화물차 사망률, 휴게 규정(2시간 운전 후 15분 휴식) 확인 수단 부재
- **구성**: 기사 앱(Flutter) · API 서버(FastAPI) · 관리자 웹
- **핵심 기능**
  - 폰 ML Kit 1차 판정(눈 감김 · 고개 숙임) → 서버 EAR + CNN(ResNet18) 2차 판정
  - 10분 내 졸음 횟수 기반 규칙형 1~3단계 즉시 경고, 2단계 음성 퀴즈 · 졸음쉼터 안내 · 15분 휴식 타이머
  - Gemini LLM · RAG(법령 근거) · Agent 기반 관리자 보고서, RAG 규정 도우미 챗봇
  - 관리자 웹 실시간 관제 · 3단계 긴급 알림 · [조치완료]로 앱 단계 해제
- **성과**: 눈 판정 정확도 94.2% · 평균 경고 지연 0.21초 · RAG 도입 후 정답률 16% → 94% · 서버 전송량 90% 감소

### 🚲 [seoul_bike](https://github.com/kwukdtai/seoul_bike) — 서울시 따릉이 데이터 분석 및 대여소 배치 예측

> 따릉이 대여소별 수요를 예측하고, 관리자·기사·일반 회원 맞춤형 대시보드로 자전거 재배치를 지원하는 웹 서비스

- **문제**: 특정 시간대·지역에서 반복되는 따릉이 고갈 및 과포화 현상
- **데이터**: 2024년 따릉이 대여/반납 이력 약 2,820만 행 + 기상·인구·인프라 외부 데이터
- **분석 지역**: 마포구 · 강서구(마곡) · 송파구 · 영등포구(여의도)
- **핵심 기능**
  - MLflow 챔피언 모델 기반 대여소별 다음 1시간 대여·반납 수요 예측
  - AI 추천 기반 재배치 지시서 발송 및 기사용 경로 지도(카카오내비 연동)
  - QR 스캔 대여·반납, 고장 신고, 탄소 저감량 시각화
  - Sankey · 히트맵 등 관리자용 데이터 분석 대시보드

---

## 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white) |
| **ML / MLOps** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat&logo=google&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white) ![W&B](https://img.shields.io/badge/W%26B-FFBE00?style=flat&logo=weightsandbiases&logoColor=black) |
| **LLM / RAG** | ![Gemini](https://img.shields.io/badge/Gemini-4264D2?style=flat&logo=googlegemini&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat&logoColor=white) |
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white) ![ML Kit](https://img.shields.io/badge/ML_Kit-4285F4?style=flat&logo=google&logoColor=white) |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Kakao Maps](https://img.shields.io/badge/Kakao_Maps-FFCD00?style=flat&logo=kakao&logoColor=black) |
| **Infra / Auth** | ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat&logo=railway&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black) |

---

## 👥 Members

| 이름 | GitHub |
|---|---|
| 권덕윤 | [@dukyoon13](https://github.com/dukyoon13) |
| 김세호 | [@ccanna95168-hash](https://github.com/ccanna95168-hash) |
| 박은비 | [@eunbipark0223-max](https://github.com/eunbipark0223-max) |
| 장수연 | [@syeonris72](https://github.com/syeonris72) |
| 전지혜 | [@jihye-jeon2](https://github.com/jihye-jeon2) |

---

<div align="center">

📫 Contact: kwukdtai@gmail.com

</div>
