<div align="center">

# 빅데이터 기반 AI활용 앱&웹 개발자(풀스택)

</div>

## ℹ️ 정보

| 훈련기관 | 훈련유형 | 훈련기간 | NCS 직무 |
|:---:|:---:|:---:|:---:|
| 메가스터디AI캠퍼스 | K-디지털 트레이닝 | 2025.12.29 ~ 2026.12.07 (174일 · 1,080시간) | 응용SW엔지니어링 |

## 👥 팀원

<div align="center">

<table>
  <tr>
    <td align="center" width="120"><a href="https://github.com/dukyoon13"><img src="https://github.com/dukyoon13.png?size=160" width="80" height="80" alt="권덕윤"><br><b>권덕윤</b></a></td>
    <td align="center" width="120"><a href="https://github.com/ccanna95168-hash"><img src="https://github.com/ccanna95168-hash.png?size=160" width="80" height="80" alt="김세호"><br><b>김세호</b></a></td>
    <td align="center" width="120"><a href="https://github.com/eunbipark0223-max"><img src="https://github.com/eunbipark0223-max.png?size=160" width="80" height="80" alt="박은비"><br><b>박은비</b></a></td>
    <td align="center" width="120"><a href="https://github.com/syeonris72"><img src="https://github.com/syeonris72.png?size=160" width="80" height="80" alt="장수연"><br><b>장수연</b></a></td>
    <td align="center" width="120"><a href="https://github.com/jihye-jeon2"><img src="https://github.com/jihye-jeon2.png?size=160" width="80" height="80" alt="전지혜"><br><b>전지혜</b></a></td>
  </tr>
</table>

</div>

## 📍 프로젝트 개요

🔗 [프로젝트 일정 및 관리](https://kwu-kdt-ai.github.io/)
<br>
🔗 [프로젝트 Notion](https://pitch-stocking-a41.notion.site/AI-4408f1a411a480cf9c95ebf91dfa8c40?source=copy_link)

| 프로젝트 | 프로젝트 소개 | 상태 |
|---|---|:---:|
| [sleep_detector](https://github.com/eunbipark0223-max/sleep_detector) | 상용차 운전자 졸음 감지 및 능동형 안전 대응 서비스 | 진행 중 |
| [seoul_bike](https://github.com/kwu-kdt-ai/seoul_bike) | 서울시 따릉이 데이터 분석 및 대여소 배치 예측 웹 서비스 | 진행 중 |

<!--
새 프로젝트를 추가할 때:
1. 위 표에 한 줄을 추가합니다. (상태 예: 완료 / 진행 중 / 보관)
2. 아래 "프로젝트 소개"에 같은 형식으로 "### [서비스 이름](레포 링크)" 섹션을 추가합니다.
-->

## 📢 프로젝트 소개

### [sleep_detector](https://github.com/eunbipark0223-max/sleep_detector)

> 스마트폰 카메라 1차 분석 + 서버 AI 2차 판정으로 운전자의 졸음 감지 후 단계별 경고 · 음성 퀴즈 · 휴게 안내 · 관리자 긴급 대응으로 졸음운전 사고 예방

- **기간**: 2026.10.12 ~ 2026.11.26 (6주)<br>
- **구성**: 기사 앱 · API 서버 · 관리자 웹<br>
- **기술**: Flutter · ML Kit · FastAPI · PyTorch · Gemini · ChromaDB

<details>
<summary><b>📁 프로젝트 배경</b></summary>
  
- 졸음운전 사고 100건당 사망자 13.4명 (과속의 1.9배)
- 사업용 화물차 사망률은 자가용의 2.8배
- 휴게 규정(2시간 운전 후 15분 휴식)을 확인할 수단 부재

</details>

<details>
<summary><b>📁 핵심 기능</b></summary>
  
- **2단계 졸음 판정**: 폰 ML Kit 1차 판정 → 서버 EAR + CNN(ResNet18) 2차 판정
- **단계별 경고**: 졸음 횟수에 따라 1~3단계 경고, 음성 퀴즈 · 졸음쉼터 안내 · 휴식 타이머
- **AI 보고서 · 챗봇**: Gemini · RAG(법령 근거) 기반 관리자 보고서와 규정 도우미
- **관리자 관제**: 실시간 관제 · 긴급 알림 · 조치 완료 시 앱 경고 해제

</details>

<details>
<summary><b>📁 프로젝트 성과</b></summary>

<table>
  <tbody>
    <tr>
      <td align="left">눈 판정 정확도</td>
      <td align="center"><b>94.2%</b></td>
    </tr>
    <tr>
      <td align="left">평균 경고 지연</td>
      <td align="center"><b>0.21초</b></td>
    </tr>
    <tr>
      <td align="left">RAG 정답률</td>
      <td align="center"><b>16% → 94%</b></td>
    </tr>
    <tr>
      <td align="left">서버 전송량</td>
      <td align="center"><b>90% 감소</b></td>
    </tr>
  </tbody>
</table>

</details>

### [seoul_bike](https://github.com/kwu-kdt-ai/seoul_bike)

> 서울시 공공자전거 따릉이의 수요 예측 및 관리자 · 기사 · 일반 회원 맞춤형 대시보드와 재배치 최적화 운영 지원 서비스

- **기간**: 2026.07.06 ~ 2026.08.03<br>
- **구성**: 수요 예측 파이프라인 · 회원/기사/관리자 웹<br>
- **기술**: FastAPI · scikit-learn · MLflow · Kakao Maps

<details>
<summary><b>📁 프로젝트 배경</b></summary>
  
- 특정 시간대 · 지역에서 따릉이가 바닥나거나 넘쳐 나는 현상 반복
- **분석 지역**: 마포구 · 강서구(마곡) · 송파구 · 영등포구(여의도)

</details>

<details>
<summary><b>📁 핵심 기능</b></summary>
  
- **수요 예측**: 대여소별 다음 1시간 대여 · 반납 수요 예측 (MLflow 챔피언 모델)
- **재배치 지원**: AI 추천 재배치 지시서, 기사용 경로 지도(카카오내비 연동)
- **회원 기능**: QR 대여 · 반납, 고장 신고, 탄소 저감량 시각화
- **관리자 대시보드**: Sankey · 히트맵 등 데이터 분석 화면

</details>

<details>
<summary><b>📁 프로젝트 성과</b></summary>

<table>
  <tbody>
    <tr>
      <td align="left">최종 모델</td>
      <td align="center"><b>Custom Stacking</b></td>
    </tr>
    <tr>
      <td align="left">대여 수요 RMSLE</td>
      <td align="center"><b>0.489</b></td>
    </tr>
    <tr>
      <td align="left">반납 수요 RMSLE</td>
      <td align="center"><b>0.471</b></td>
    </tr>
    <tr>
      <td align="left">대여 수요 MAE</td>
      <td align="center"><b>1.41대</b></td>
    </tr>
  </tbody>
</table>

</details>

## ⚒️ 기술 스택

| 분야 | 기술 |
|:---:|---|
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Frontend · Mobile** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Kakao Maps](https://img.shields.io/badge/Kakao_Maps-FFCD00?style=flat-square&logo=kakao&logoColor=black) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![ML Kit](https://img.shields.io/badge/ML_Kit-4285F4?style=flat-square&logo=google&logoColor=white) |
| **AI · ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![W&B](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black) |
| **LLM · RAG** | ![Gemini](https://img.shields.io/badge/Gemini-4264D2?style=flat-square&logo=googlegemini&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square&logoColor=white) |
| **DevOps · Infra** | ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
