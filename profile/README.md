<div align="center">

# 빅데이터 기반 AI활용 앱&웹 개발자(풀스택) 취업캠프

**팀 프로젝트 저장소**

과정에서 함께 만든 팀 프로젝트를 한곳에 모아 둡니다.

</div>

---

## 과정 정보

| 훈련기관 | 훈련유형 | 훈련기간 | 훈련시간 | NCS 직무 |
|:---:|:---:|:---:|:---:|:---:|
| 메가스터디에이아이캠퍼스<br><sub>광운대학교에서 진행</sub> | K-디지털 트레이닝 | 2025.12.29 ~ 2026.12.07 | 174일 · 1,080시간 | 응용SW엔지니어링<br><sub>20010202</sub> |

---

## 팀원

<div align="center">

<table>
  <tr>
    <td align="center" width="140"><a href="https://github.com/dukyoon13"><img src="https://github.com/dukyoon13.png?size=160" width="80" height="80" alt="권덕윤"></a></td>
    <td align="center" width="140"><a href="https://github.com/ccanna95168-hash"><img src="https://github.com/ccanna95168-hash.png?size=160" width="80" height="80" alt="김세호"></a></td>
    <td align="center" width="140"><a href="https://github.com/eunbipark0223-max"><img src="https://github.com/eunbipark0223-max.png?size=160" width="80" height="80" alt="박은비"></a></td>
    <td align="center" width="140"><a href="https://github.com/syeonris72"><img src="https://github.com/syeonris72.png?size=160" width="80" height="80" alt="장수연"></a></td>
    <td align="center" width="140"><a href="https://github.com/jihye-jeon2"><img src="https://github.com/jihye-jeon2.png?size=160" width="80" height="80" alt="전지혜"></a></td>
  </tr>
  <tr>
    <td align="center" width="140"><b>권덕윤</b><br><sub><a href="https://github.com/dukyoon13">@dukyoon13</a></sub></td>
    <td align="center" width="140"><b>김세호</b><br><sub><a href="https://github.com/ccanna95168-hash">@ccanna95168-hash</a></sub></td>
    <td align="center" width="140"><b>박은비</b><br><sub><a href="https://github.com/eunbipark0223-max">@eunbipark0223-max</a></sub></td>
    <td align="center" width="140"><b>장수연</b><br><sub><a href="https://github.com/syeonris72">@syeonris72</a></sub></td>
    <td align="center" width="140"><b>전지혜</b><br><sub><a href="https://github.com/jihye-jeon2">@jihye-jeon2</a></sub></td>
  </tr>
</table>

</div>

---

## 프로젝트 한눈에 보기

| 프로젝트 | 한 줄 소개 | 주요 기술 | 상태 |
|---|---|---|:---:|
| [졸음 가드](https://github.com/eunbipark0223-max/sleep_detector) | 상용차 운전자 졸음 감지 · 안전 대응 | Flutter · FastAPI · PyTorch · Gemini | 완료 |
| [따릉이 수요 예측 · 재배치 지원](https://github.com/kwu-kdt-ai/seoul_bike) | 서울시 공공자전거 데이터 분석 웹 서비스 | FastAPI · scikit-learn · MLflow · Kakao Maps | 완료 |

<!--
새 프로젝트를 추가할 때:
1. 위 표에 한 줄을 추가합니다. (상태 예: 완료 / 진행 중 / 보관)
2. 아래 "프로젝트 소개"에 같은 형식으로 "### [서비스 이름](레포 링크)" 섹션을 추가합니다.
-->

---

## 프로젝트 소개

### [졸음 가드](https://github.com/eunbipark0223-max/sleep_detector)

> 스마트폰 카메라 1차 분석 + 서버 AI 2차 판정으로 운전자의 졸음을 감지하고, 단계별 경고 · 음성 퀴즈 · 휴게 안내 · 관리자 긴급 대응으로 졸음운전 사고를 예방하는 서비스

| 레포 | 구성 | 기술 |
|:---:|:---:|:---:|
| [sleep_detector](https://github.com/eunbipark0223-max/sleep_detector)<br><sub>2026.10.12 ~ 2026.11.26 (6주)</sub> | 기사 앱 · API 서버 · 관리자 웹 | Flutter · ML Kit · FastAPI · PyTorch · Gemini · ChromaDB |

**배경**

- 졸음운전은 사고 100건당 사망자 13.4명으로, 과속의 1.9배
- 사업용 화물차 사망률이 자가용의 2.8배
- 휴게 규정(2시간 운전 후 15분 휴식)을 지키는지 확인할 수단이 없음

**핵심 기능**

- **2단계 졸음 판정**: 폰 ML Kit 1차 판정(눈 감김 · 고개 숙임) → 서버 EAR + CNN(ResNet18) 2차 판정
- **단계별 경고**: 10분 내 졸음 횟수에 따라 1~3단계 즉시 경고, 2단계에서 음성 퀴즈 · 졸음쉼터 안내 · 15분 휴식 타이머
- **AI 보고서 · 챗봇**: Gemini LLM · RAG(법령 근거) · Agent 기반 관리자 보고서와 규정 도우미 챗봇
- **관리자 관제**: 실시간 관제 · 3단계 긴급 알림 · [조치완료]로 앱 경고 단계 해제

**성과**

| 눈 판정 정확도 | 평균 경고 지연 | RAG 도입 후 정답률 | 서버 전송량 |
|:---:|:---:|:---:|:---:|
| **94.2%** | **0.21초** | **16% → 94%** | **90% 감소** |

<br>

### [따릉이 수요 예측 · 재배치 지원](https://github.com/kwu-kdt-ai/seoul_bike)

> 따릉이 대여소별 수요를 예측하고, 관리자 · 기사 · 일반 회원 맞춤형 대시보드로 자전거 재배치를 지원하는 웹 서비스

| 레포 | 구성 | 기술 |
|:---:|:---:|:---:|
| [seoul_bike](https://github.com/kwu-kdt-ai/seoul_bike) | 수요 예측 파이프라인 · 회원/기사/관리자 웹 | FastAPI · scikit-learn · MLflow · Kakao Maps |

**배경**

- 특정 시간대 · 지역에서 따릉이가 바닥나거나 넘쳐 나는 현상이 반복됨
- **데이터**: 2024년 따릉이 대여/반납 이력 약 2,820만 행 + 기상 · 인구 · 인프라 외부 데이터
- **분석 지역**: 마포구 · 강서구(마곡) · 송파구 · 영등포구(여의도)

**핵심 기능**

- **수요 예측**: MLflow 챔피언 모델로 대여소별 다음 1시간 대여 · 반납 수요 예측
- **재배치 지원**: AI 추천 기반 재배치 지시서 발송, 기사용 경로 지도(카카오내비 연동)
- **회원 기능**: QR 스캔 대여 · 반납, 고장 신고, 탄소 저감량 시각화
- **관리자 대시보드**: Sankey · 히트맵 등 데이터 분석 화면

**성과**

| 최종 모델 | 대여 수요 RMSLE | 반납 수요 RMSLE | 대여 수요 MAE |
|:---:|:---:|:---:|:---:|
| **Custom Stacking** | **0.489** | **0.471** | **1.41대** |

---

## 기술 스택

| 분야 | 기술 |
|---|---|
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![Kakao Maps](https://img.shields.io/badge/Kakao_Maps-FFCD00?style=flat-square&logo=kakao&logoColor=black) |
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![ML Kit](https://img.shields.io/badge/ML_Kit-4285F4?style=flat-square&logo=google&logoColor=white) |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **AI / ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white) |
| **LLM / RAG** | ![Gemini](https://img.shields.io/badge/Gemini-4264D2?style=flat-square&logo=googlegemini&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square&logoColor=white) |
| **MLOps** | ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![W&B](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black) |
| **Infra** | ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) |

---

<div align="center">

Contact: kwukdtai@gmail.com

</div>
