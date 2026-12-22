## 김윤지 (Yoon)

AI 엔지니어를 목표로 하고 있습니다.
**학습 때 점수가 좋던 모델이 운영 카메라 앞에서 전혀 다르게 동작하는 일을 몇 번 겪고 나서, 모델을 바꾸기 전에 데이터와 평가부터 다시 보는 편입니다.**

모델을 학습하고 평가하는 일부터, 그 모델이 쓸 데이터 파이프라인과 결과를 보여 줄 화면·서버까지 직접 만들어 운영에 올려 봤습니다.
학부 연구생으로 LangChain 기반 의료 AI 에이전트와 RAG 챗봇을 만들었고,
인턴으로 일하면서는 운영 중인 CCTV 관제 시스템에 비전 모델과 VLM 판독을 붙이고, 학습 데이터 수집 플랫폼과 관제 시스템의 화면·서버를 만들었습니다.
모델과 데이터는 Python으로, 서비스는 TypeScript와 Go로 만듭니다.
설계 아이디어를 적극적으로 제안하고, 구현에는 AI 코딩 도구를 활용합니다.

📂 [포트폴리오](https://github.com/tommyoon0827/portfolio) · 📝 [velog](https://velog.io/@rosyoon/posts)

---

### 주요 프로젝트

**LLM · RAG · 에이전트**

| 프로젝트 | 무엇을 | 결과 |
|---|---|---|
| [VLM 2차 판독](https://github.com/tommyoon0827/portfolio/tree/main/vlm-weapon-verification) | 운영 CCTV의 흉기 탐지를 사내 VLM(Gemma 4 31B)으로 다시 확인해 심각도 4단계 부여, 장면 설명 자동 작성 | 사무실 오탐 218건 판독. 진짜 칼을 놓치던 원인을 저장 단계에서 찾아 원본 녹화로 프레임 6/6 회수 |
| [소아과 사전 문진 AI 에이전트](https://github.com/tommyoon0827/portfolio/tree/main/pediatric-previsit-agent) · [코드](https://github.com/tommyoon0827/Pediatric_previsit_ai_agent) | LangChain + GPT-4o-mini 문진 에이전트 메인 개발. 답변마다 LLM이 진료 시 주의가 필요한지 판단, 보호자 눈높이로 답하는 RAG(ChromaDB) 육아 상담 챗봇, 의료진용 요약과 PDF 리포트 | 실제 소아청소년과 문진 자료 기반, 한국어·영어 두 버전. LLM 안내를 병원 기준 80건으로 평가. 임상 60건에서 재현율 93.3%·오경보 6.7%, 따로 집계한 생활습관 20건은 재현율 50%·오경보 10% |
| [쓰레기 분류·분리배출 안내 챗봇](https://github.com/tommyoon0827/portfolio/tree/main/waste-classification-app) · [코드](https://github.com/tommyoon0827/CapstoneDesign) | 3인 팀 데이터 담당. 15종 분류 데이터셋 약 14,600장 구축(약 1만 장 직접 재분류), 지역별 배출 기준을 ChromaDB에 인덱싱하고 이미지 분류(EfficientNet-b0)와 LLM을 잇는 멀티모달 구조 설계 | 한림대 캡스톤 디자인 경진대회 동상, 이를 발전시켜 춘천시 생성형 AI 아이디어 경진대회 장려상 (43개 팀) |

**ML · 비전 · 데이터**

| 프로젝트 | 무엇을 | 결과 |
|---|---|---|
| [걷기·서기 판정](https://github.com/tommyoon0827/portfolio/tree/main/walk-stand-classification) | 사람의 걷기/서기를 프레임 간 이동량으로 판정 | 라이브 영상으로 다시 재니 서기 재현율 96% → 31%. 전용 모델을 빼고 균형 정확도 75.5% (기저 50%), 추가 연산 없음. 지금은 운영 중단 |
| [화분·야구방망이 탐지](https://github.com/tommyoon0827/portfolio/tree/main/potbat-detection) | 방망이 공개 데이터가 거의 없는 2클래스 경량 탐지 모델 (YOLO12n) | 미탐률 44% → 14%, 범용 탐지 성능 손실 없음 |
| [라벨링 도구](https://github.com/tommyoon0827/portfolio/tree/main/cctv-labeling-tool) | 영상→프레임→YOLO 데이터셋 자동화 + 검수 모드 | 걷기·서기 판정·화분 탐지 두 모델의 학습·검수 데이터를 생산 |
| [학습 데이터 수집](https://github.com/tommyoon0827/portfolio/tree/main/training-dataset-collection) | 모델 배포 플랫폼에 재학습 데이터 수집·자동 검사·검수·릴리스 기능 추가 | YARA 규칙 작동률 0.2% → 93.9%, 정상 파일 26,768개에서 오탐 0건 |

CCTV 쪽 모델(걷기·서기 판정, 화분 탐지, VLM 판독)은 기존 흉기 탐지를 건드리지 않는 게 조건이었습니다.
확장 슬롯과 읽기 전용 경로만 써서 붙였고, 문제가 생겨도 기존 탐지는 계속 돌아가게 격리했습니다.

**서비스 · 플랫폼 개발**

**CCTV 관제 시스템 재작성** (2026.07~08) · [화면·설계 보기 →](https://github.com/tommyoon0827/portfolio/tree/main/cctv-control-system)

위 모델들이 올라가는 기존 PHP 관제 시스템을 대체하려고, 화면부터 서버까지 Vue 3 + Go로 새로 만들었습니다.
화면 41개·API 115개를 혼자 개발했고, 실제 서버에 설치해 사무실 CCTV로 동작을 확인했습니다.

**산업 설비 부품·취약점 관제 플랫폼** (2026.09~12) · [화면·설계 보기 →](https://github.com/tommyoon0827/portfolio/tree/main/component-security-monitoring)

기존 로그 수집 플랫폼(Nuxt + Go)에 부품 목록 수집·비교·새 부품 탐지와 취약점·암호 관리를 붙였습니다.
MR 81건을 병합했고, 개발 PC에서 초당 5,000건을 60초 동안 받아 유실 0건을 확인했습니다.

---

### 경력

| 기간 | 소속 | 역할 |
|---|---|---|
| 2026.07 ~ present | 시큐어시스템즈 | AI Vision Engineer (인턴): 운영 CCTV 관제 시스템에 걷기·서기 판정·객체 탐지·VLM 재판독 투입, 평가 하네스와 학습 데이터 파이프라인 구축 |
| 2025.10 ~ 2026.03 | DASH Lab | 학부 연구생 · AI Agent Developer: 소아과 문진 지원 에이전트 개발 주도, 응급실 트리아지·병원 추천 프로토타입 1인 개발 |
| 2025.03 ~ 2025.08 | APC Lab | 학부 연구생 · Deep Learning Researcher: 화학정보학 기반 딥러닝 모델 연구, LLM 챗봇 개발 |
| 2025.01 ~ 2025.02 | Claion | AI Developer Intern: 최신 AI 트렌드 분석 및 비즈니스 모델 적용 프로세스 연구 |
| 2024.07 | ZIOVISION | 데이터 라벨링 인턴: 비전 모델 학습 데이터 정제·수집 |

---

### 수상 & 활동

- 한림대 현장실습학기제 우수 수기 공모전 대상, 한림대학교 (2026.11)
- 춘천시 생성형 AI 아이디어 경진대회 장려상, 춘천시 (2025.07) · 캡스톤 프로젝트를 발전시킨 분리배출 안내 RAG 챗봇
- 교양 교과목 개발 공모전 총장상(우수상), 한림대학교 (2025.11) · 프롬프트 엔지니어링 방법론 교양 설계
- 한림대학교 캡스톤 디자인 경진대회 동상, 한림대학교 (2025.03~06) · 쓰레기 분류·재활용 가이드 앱 개발
- Solverton New York (Impact Track), 미국 뉴욕 해외연수 (2026.01~02) · 뉴욕 현지 인터뷰를 바탕으로 RAG 기반 유학생 도우미 「Global Campus AI」 기획·영어 발표
- 학사경고자 멘토링 프로그램 멘토, 한림대학교 (2025.03~06) · 학사경고 후배 1:1 학습 전략 지도

---

### 스택

**LLM** `LangChain` `OpenAI API (GPT-4o-mini)` `RAG · ChromaDB` `Prompt Engineering` `Streamlit`  
**ML · Vision** `PyTorch` `Ultralytics YOLO` `EfficientNet` `OpenCV`  
**Language · Data** `Python` `R` `Pydantic` `Data Pipeline · QC`  
**Web · Backend** `TypeScript` `Vue 3` `Nuxt` `Go` `PostgreSQL` `MariaDB` `OpenSearch`
