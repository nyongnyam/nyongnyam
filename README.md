<div align="center"> <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:fff700,100:ffb300&height=260&section=header&text=Hi!%20I'm%20Hyukjun&fontColor=ffffff&fontSize=40&fontAlignY=35&desc=Data%20and%20AI%20Engineering&descAlignY=55&descSize=18&animation=fadeIn" /> </div>

## 👋 About Me

데이터를 모으고, 다듬고, 쓸모 있는 형태로 만드는 일을 좋아하는 **최혁준**입니다.
ETL 파이프라인과 데이터 분석에서 출발해, 지금은 그 데이터를 LLM·RAG 서비스로 연결하는 AI 엔지니어링을 공부하고 있습니다.

- 📊 공공데이터로 실제 문제를 다루는 프로젝트를 주로 만듭니다
- 🔧 수집 → 적재 → 분석 → 서비스까지 한 흐름으로 직접 구현해 보는 것을 좋아합니다
- 📜 ADsP · SQLD

<br>

## 📌 Projects

### 🚇 교통약자 대상 지하철 편의시설 검색 서비스
> RAG 기반 도메인 지식 서비스 · 개인 프로젝트 (SSAFY AI 코어 프로젝트)

- **기간:** 2026.10
- **소개:** 서울 지하철역의 승강기·편의시설 정보를 교통약자가 자연어로 검색할 수 있는 서비스
- **주요 내용**
  - 지하철역 편의시설 데이터와 승강기 가동현황 등 실시간 데이터를 결합한 RAG 검색
  - 공공데이터 수집부터 검색, 응답 생성까지 전체 구현
- **Repo:** [nyongnyam/subwayllmservice](https://github.com/nyongnyam/subwayllmservice)

---

### 🧭 공공데이터 연동 RAG 기반 로컬 sLLM 여행 플래너
> LangGraph · RAG · 개인 프로젝트

- **기간:** 2026.06 ~ 2026.07
- **주요 내용**
  - TourAPI로 지역별·카테고리별 여행 정보를 수집하는 데이터 파이프라인 구축
  - LangGraph Supervisor–Worker 구조의 일정 생성 에이전트 설계
  - 로컬 sLLM(Qwen2.5-3B-Instruct) 서빙, bge-m3 임베딩 + ChromaDB 기반 RAG
  - 로컬 하드웨어 한계로 범위를 제주로 좁히고, 한계점을 README에 정리
- **Repo:** [nyongnyam/travel-rag-agent](https://github.com/nyongnyam/travel-rag-agent)

---

### 🚕 NYC 택시 운행 기록 기반 기사 수익 최적화 대시보드
> Python · PostgreSQL · Airflow · Tableau · 개인 프로젝트

- **기간:** 2026.01 ~ 2026.04
- **주요 내용**
  - NYC Yellow Taxi 데이터 ETL 파이프라인 구축 (pandas, 대량 백필은 PySpark)
  - Apache Airflow로 매월 자동 실행 스케줄 구성
  - 결측률·이상 요금·적재 행 수 자동 품질 검사 및 로그 생성
  - 중복 적재 방지, 이미 받은 파일 재다운로드를 막는 캐싱으로 병목 개선
  - 분석 목적별 뷰 설계 후 Tableau로 시간대·요일·거리별 수익 인사이트 도출
  - 파이프라인 전체 Docker 컨테이너화
- **Repo:** [nyongnyam/NYC_Taxi](https://github.com/nyongnyam/NYC_Taxi)

---

### 🎓 Danchive
> 졸업 작품 전시회 플랫폼 · 팀 프로젝트

- **기간:** 2025.08 ~ 2025.12
- **소개:** 기존 졸업 작품 전시회보다 운영자 입장의 편의성을 높인 전시회 플랫폼
- **역할:** 프론트엔드, UI/UX 디자인, CI/CD
- **Repo:** [nyongnyam/Danchive](https://github.com/nyongnyam/Danchive)

---

### 🚦 교통사고 사망자 데이터 기반 사고 유형 및 원인 분석
> Jupyter · Gradio · 개인 프로젝트

- **기간:** 2021.12
- **주요 내용**
  - TAAS 교통사고 사망자 데이터(2012~2020) 분석 및 시각화
  - Gradio + Plotly 웹 대시보드, 지도 기반 사고 위치 시각화
  - 데이터 엔지니어링에 관심을 갖게 된 첫 프로젝트
- **Repo:** [nyongnyam/Traffic_Accident_Fatality](https://github.com/nyongnyam/Traffic_Accident_Fatality)

<br>

## 🛠️ Tech Stack

**Language**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"> <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white">

**Data Engineering**

<img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white"> <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">

**AI / LLM**

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white">

**Visualization & Tools**

<img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white"> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"> <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"> <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black">

<br>

## 📅 Timeline

| 기간 | 내용 |
|:--|:--|
| 2026.07 ~ | **SSAFY 16기** (AI 트랙) |
| 2020.03 ~ 2026.02 | **단국대학교 소프트웨어학과** |
| 2021.12 ~ 2022.02 | Project MOD |
| 2021.12 ~ 2022.01 | 단국대학교 AI Academy |

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ffb300,100:fff700&height=100&section=footer" />

</div>
