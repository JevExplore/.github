<p align="center">
  <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/jeve-logo.svg" alt="JevE 로고" width="120">
</p>

<h1 align="center">JevE</h1>

<p align="center">자유롭게 적은 프로젝트 이력을 표준 코드로 정규화하고 <br>인재 지식 그래프에서 문장으로 사람을 찾는 서비스</p>

<p align="center"><sub>엔티티 정규화 Agent와 관계형 인재 지식 그래프 (결정 모델(Jev) 기반) · 2026.11.02 ~ 2026.12.18</sub></p>

<p align="center">
  <img src="https://img.shields.io/badge/React%2019-61DAFB?style=flat&amp;logoColor=black&amp;logo=react" alt="React 19" height="20">
  <img src="https://img.shields.io/badge/Spring%20Boot%204.1-6DB33F?style=flat&amp;logoColor=white&amp;logo=springboot" alt="Spring Boot 4.1" height="20">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&amp;logoColor=white&amp;logo=fastapi" alt="FastAPI" height="20">
  <img src="https://img.shields.io/badge/Neo4j%205.26-4581C3?style=flat&amp;logoColor=white&amp;logo=neo4j" alt="Neo4j 5.26" height="20">
  <img src="https://img.shields.io/badge/PostgreSQL%2018-4169E1?style=flat&amp;logoColor=white&amp;logo=postgresql" alt="PostgreSQL 18" height="20">
  <br>
  <img src="https://img.shields.io/badge/Redis%207.2-FF4438?style=flat&amp;logoColor=white&amp;logo=redis" alt="Redis 7.2" height="20">
  <img src="https://img.shields.io/badge/Jev%20(System%20One)-1F2937?style=flat&amp;logoColor=white" alt="Jev" height="20">
  <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat&amp;logoColor=white" alt="OpenAI API" height="20">
  <img src="https://img.shields.io/badge/Amazon%20EKS-FF9900?style=flat&amp;logoColor=white&amp;logo=amazoneks" alt="Amazon EKS" height="20">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&amp;logoColor=white&amp;logo=githubactions" alt="GitHub Actions" height="20">
</p>

<div align="center">

| <a href="https://github.com/uemy6unoh"><img src="https://github.com/uemy6unoh.png?size=120" width="88" alt="김영환"></a> | <a href="https://github.com/cres17"><img src="https://github.com/cres17.png?size=120" width="88" alt="문준석"></a> | <a href="https://github.com/sehyun001212"><img src="https://github.com/sehyun001212.png?size=120" width="88" alt="박세현"></a> | <a href="https://github.com/S-Gihun"><img src="https://github.com/S-Gihun.png?size=120" width="88" alt="손기훈"></a> | <a href="https://github.com/YunhuiHwang"><img src="https://github.com/YunhuiHwang.png?size=120" width="88" alt="황윤희"></a> |
|:---:|:---:|:---:|:---:|:---:|
| **김영환**<br><a href="https://github.com/uemy6unoh">@uemy6unoh</a> | **문준석**<br><a href="https://github.com/cres17">@cres17</a> | **박세현**<br><a href="https://github.com/sehyun001212">@sehyun001212</a> | **손기훈**<br><a href="https://github.com/S-Gihun">@S-Gihun</a> | **황윤희**<br><a href="https://github.com/YunhuiHwang">@YunhuiHwang</a> |
| PM · AI/Data<br><sub>정규화 파이프라인<br>가상 데이터 생성</sub> | TL · Infra · BE<br><sub>시스템 아키텍처<br>클라우드 인프라</sub> | AI/Data · BE<br><sub>자연어 질문 분해<br>고객사·프로젝트·기술 정규화</sub> | FE · BE · Data<br><sub>기반 설계, 정규화<br>화면 설계</sub> | AI/Data · BE<br><sub>Neo4j 모델링·적재<br>그래프 질의 처리</sub> |

</div>


구성원 프로필에 자유롭게 적은 프로젝트 이력을 회사 표준 코드로 정규화하고, 그 결과로 만든 인재 지식 그래프에서 "신한은행 app 프로젝트 할 건데, 프론트 맡을 만한 사람"처럼 문장으로 사람을 찾는 서비스입니다. 답에는 그 사람이 왜 맞는지 보여주는 프로젝트·기술·고객사 경로가 함께 나옵니다.

[소개 영상](#소개-영상) · [문제](#문제) · [화면](#화면) · [구성](#구성) · [정규화](#정규화) · [검색](#검색) · [결과](#결과) · [저장소](#저장소)

## 소개 영상

https://github.com/user-attachments/assets/0a824d3e-3a44-43c6-853a-66e18f1096be

제각각 적힌 이력이 정규화되어 그래프로 연결되고, 문장으로 사람을 찾기까지의 과정을 1분 38초로 담았습니다. 영상 속 인물과 이력은 모두 가상 데이터입니다.

## 문제

- 프로필 이력을 사람마다 자유롭게 적어서 같은 프로젝트, 고객사, 기술도 표기가 제각각입니다. 고객사가 비어 있거나 오타가 섞인 이력도 있습니다.
- 같은 프로젝트인지 판정할 기준이 없어 HR 담당자가 이력을 직접 읽고 고쳐 왔습니다.
- "누구와 같이 일했는지", "어느 고객사 일을 오래 했는지" 같은 관계로 사람을 찾기 어렵고, 추천 근거도 확인하기 어렵습니다.
- 이력 전체를 LLM에 넣어 찾으면 부를 때마다 답이 달라지고, 질문 하나에 시간과 비용이 많이 듭니다.

JevE는 이력을 먼저 표준 코드로 정리해 그래프로 만들고, 질문도 같은 코드로 바꿔 그래프에서 찾습니다. LLM은 질문을 나누는 데만 쓰고, 사람을 고르는 일은 그래프 조회가 합니다.

## 화면

<p align="center">
  <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/user-flow.png" alt="User1 인재 검색, User2 정규화 검토 흐름" width="1120">
</p>

인재를 찾는 담당자(User1)는 문장으로 묻고 관계 그래프로 결과를 봅니다. 데이터 관리자(User2)는 정규화가 확신하지 못한 이력을 검토하고 표준 목록과 별칭 사전을 관리합니다.

<div align="center">

| 검색 홈 | 검색 결과 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/screen-search-home.png" alt="검색 홈" width="440"> | <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/screen-result-free.png" alt="검색 결과 관계 그래프" width="440"> |
| **인물 상세** | **2.5D 층 보기** |
| <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/screen-person-detail.png" alt="인물 상세와 AI 3줄 요약" width="440"> | <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/screen-result-layer.png" alt="2.5D 층 보기" width="440"> |
| **관리자 홈** | **검토 대기** |
| <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/screen-admin-home.png" alt="관리자 홈" width="440"> | <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/screen-review.png" alt="검토 대기" width="440"> |

</div>

화면의 인물과 이력은 모두 가상 데이터입니다.

## 구성

<p align="center">
  <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/architecture.png" alt="전체 기술 아키텍처" width="1120">
</p>

모든 서비스는 AWS EKS 한 네임스페이스에 올라가 있습니다. 화면과 API 서버만 밖에서 들어올 수 있고, Python 서버(정규화, 검색 에이전트)는 API 서버가 내부 토큰을 붙여 부릅니다. 표준 목록·사전·확정 이력의 원본은 RDS 하나이고, Neo4j는 RDS에서 만든 파생본입니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/cicd.png" alt="CI/CD 흐름" width="1120">
</p>

PR마다 레포별 CI 테스트를 돌리고, `main`에 머지하면 GitHub Actions가 이미지를 빌드해 EKS에 배포합니다. AWS 권한은 OIDC 임시 권한으로 받고, 이미지 태그는 덮어쓸 수 없게 커밋마다 새로 붙입니다.

## 정규화

<p align="center">
  <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/data-flow.png" alt="데이터 관리 흐름" width="1120">
</p>

정규화 워커는 S3의 원본 프로필을 30초마다 확인해 바뀐 이력 행만 다시 판정합니다. 이력 한 건을 **고객사→프로젝트, 기술, 역할** 세 갈래로 나눠 병렬로 처리합니다.

1. 사전에 그대로 있는 표기는 바로 확정합니다.
2. 사전에 없는 표기는 결정 모델 Jev에 보기를 주고 고르게 합니다.
3. Jev가 고른 보기의 확률이 **0.85 이상**일 때만 자동 확정하고, 나머지는 후보와 확률을 붙여 User2 검토 카드로 넘깁니다.
4. User2가 승인하면서 그 표기를 별칭 사전에 등록하면, 같은 표기가 걸린 이력도 다시 판정합니다.

확정된 이력은 5분마다 그래프에 반영됩니다. 바뀐 사람만 고치고, 하루에 한 번은 전체를 다시 적재합니다.

## 검색

<p align="center">
  <img src="https://raw.githubusercontent.com/JevExplore/.github/main/profile/assets/search-flow.png" alt="인재 검색 흐름" width="1120">
</p>

1. **질문 분해**: LLM이 질문을 조건 블록(참여, 기술 보유, 함께 일함, 입사 시기 등 8종)과 답 모양(사람, 인원, 순위, 집계)으로 나눕니다.
2. **코드 매칭**: 질문 속 표현을 별칭 사전과 표준 목록으로 코드에 맞추고, 애매한 표현만 Jev에 묻습니다. 목록에 없는 프로젝트 표현은 임베딩으로 후보를 추린 뒤 Jev가 고릅니다.
3. **조회**: 조건 블록은 코드가 Cypher로 바꿔 Neo4j에서 조회합니다. 블록으로 담기 어려운 질문만 LLM이 Cypher를 쓰고, 실행 전에 쓰기 구문과 코드값을 검사합니다.
4. **근거**: 결과 인물마다 조건을 만족한 실제 그래프 경로를 함께 돌려줍니다.

"그중에 Java 해본 사람"처럼 이어 물으면 앞 조건을 유지한 채 범위를 좁힙니다.

## 결과

### 검색 방식 비교

현업에서 쓰는 Hybrid RAG(BM25 + 벡터로 후보를 고르고 LLM이 한 명씩 판정)를 같은 데이터, 같은 클러스터 자원으로 구현해 질문 40개를 3회씩 비교했습니다.

<div align="center">

| 지표 (3회 평균) | JevE (정규화 + GraphDB) | Hybrid RAG |
|:---:|:---:|:---:|
| Macro F1 | **0.961** | 0.693 |
| 완전 일치율 | **80.8%** | 21.7% |
| 3회 결과 동일 | **39 / 40** | 23 / 40 |
| 응답 시간 중앙값 | **2.61초** | 14.92초 |
| 1,000질문당 LLM 비용 | **약 $1.7** | 약 $243 |

</div>

### 판정기 비교

Jev를 범용 LLM으로 바꿔도 되는지 이력 4,300행(옆 키 오타 2%)에서 3회씩 비교했습니다.

<div align="center">

| | 일반 프롬프팅 | Structured Outputs (최종판) | Jev |
|:---:|:---:|:---:|:---:|
| 검토 없이 잘못 들어간 오류 (회당) | 81.3건 | 1.3건 | **1.0건** |
| 검토 카드 수 흔들림 | ±12장 | ±65장 | **±5장** |
| 행당 처리 시간 | 1.21초 | 1.22초 | **0.33초** |

</div>

### 정규화

<div align="center">

| 항목 | 목표 | 결과 |
|:---:|:---:|:---:|
| 기간 해석 | 정답과 일치 | 4,300행 모두 일치 |
| 고객사 빈칸 보완 (150행) | 오분류 1% 이하 | 142행 자동 확정, 모두 정답 |
| 자동 확정 오분류 | 1% 이하 | 1건 |
| 사람 검토 전환율 | 10% 이하 | 운영 구간 14.0%, 전체 20.3% (미달) |

</div>

## 저장소

<div align="center">

| 저장소 | 맡은 일 | 기술 |
|:---:|:---:|:---:|
| **jeve-client** | 검색 화면, 관리자 화면, 관계 그래프 | <img src="https://img.shields.io/badge/React%2019-61DAFB?style=flat&amp;logoColor=black&amp;logo=react" alt="React 19" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&amp;logoColor=white&amp;logo=typescript" alt="TypeScript" height="20"> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat&amp;logoColor=white&amp;logo=vite" alt="Vite" height="20"> <img src="https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat&amp;logoColor=white&amp;logo=reactquery" alt="TanStack Query" height="20"> <img src="https://img.shields.io/badge/Cytoscape.js-F7DF1E?style=flat&amp;logoColor=black" alt="Cytoscape.js" height="20"> <img src="https://img.shields.io/badge/three.js-000000?style=flat&amp;logoColor=white&amp;logo=threedotjs" alt="three.js" height="20"> <img src="https://img.shields.io/badge/Nginx-009639?style=flat&amp;logoColor=white&amp;logo=nginx" alt="Nginx" height="20"> |
| **jeve-server** | 로그인·권한, 표준 목록·사전 관리, 검색·검토 중계, 질문 기록 | <img src="https://img.shields.io/badge/Java%2021-ED8B00?style=flat&amp;logoColor=white&amp;logo=openjdk" alt="Java 21" height="20"> <img src="https://img.shields.io/badge/Spring%20Boot%204.1-6DB33F?style=flat&amp;logoColor=white&amp;logo=springboot" alt="Spring Boot 4.1" height="20"> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat&amp;logoColor=white&amp;logo=springsecurity" alt="Spring Security" height="20"> <img src="https://img.shields.io/badge/PostgreSQL%2018-4169E1?style=flat&amp;logoColor=white&amp;logo=postgresql" alt="PostgreSQL 18" height="20"> <img src="https://img.shields.io/badge/Redis%207.2-FF4438?style=flat&amp;logoColor=white&amp;logo=redis" alt="Redis 7.2" height="20"> <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat&amp;logoColor=white&amp;logo=flyway" alt="Flyway" height="20"> |
| **jeve-jev** | 프로필 이력 정규화 워커, 검토 API | <img src="https://img.shields.io/badge/Python%203.12-3776AB?style=flat&amp;logoColor=white&amp;logo=python" alt="Python 3.12" height="20"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&amp;logoColor=white&amp;logo=fastapi" alt="FastAPI" height="20"> <img src="https://img.shields.io/badge/Jev-1F2937?style=flat&amp;logoColor=white" alt="Jev" height="20"> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat&amp;logoColor=white" alt="OpenAI" height="20"> <img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=flat&amp;logoColor=white&amp;logo=amazons3" alt="Amazon S3" height="20"> |
| **jeve-graphdb** | Neo4j 그래프 적재, 검색 에이전트 | <img src="https://img.shields.io/badge/Python%203.11-3776AB?style=flat&amp;logoColor=white&amp;logo=python" alt="Python 3.11" height="20"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&amp;logoColor=white&amp;logo=fastapi" alt="FastAPI" height="20"> <img src="https://img.shields.io/badge/Neo4j%205.26-4581C3?style=flat&amp;logoColor=white&amp;logo=neo4j" alt="Neo4j 5.26" height="20"> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat&amp;logoColor=white" alt="OpenAI" height="20"> <img src="https://img.shields.io/badge/Jev-1F2937?style=flat&amp;logoColor=white" alt="Jev" height="20"> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat&amp;logoColor=white&amp;logo=redis" alt="Redis" height="20"> |
| **jeve-agent** | 비교 실험 (Hybrid RAG, Structured Outputs) | <img src="https://img.shields.io/badge/Python%203.12-3776AB?style=flat&amp;logoColor=white&amp;logo=python" alt="Python 3.12" height="20"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&amp;logoColor=white&amp;logo=fastapi" alt="FastAPI" height="20"> <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat&amp;logoColor=white&amp;logo=postgresql" alt="pgvector" height="20"> <img src="https://img.shields.io/badge/BM25%20%2B%20RRF-555555?style=flat&amp;logoColor=white" alt="BM25 + RRF" height="20"> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat&amp;logoColor=white" alt="OpenAI" height="20"> |

</div>

코드 저장소는 비공개입니다.
