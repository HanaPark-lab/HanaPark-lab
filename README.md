<div align="center">

<img src="profile-header.svg" width="100%" alt="Hana Park, Ph.D. · Scientific Research × Industrial R&D × AI"/>

[About](#about-me) · [Experience](#professional-experience) · [Projects](#vision-ai-projects) · [Research](#academic-research) · [Skills](#technical-skills) · [Contact](#contact)

</div>

## About Me

해양생명과학을 전공한 생명과학 박사입니다. 김 육상양식 기업의 연구소장으로 근무하며 양식 기술 연구, 정량적 생육 분석, Vision AI 기반 이미지 분석 과제를 기획하고 관리했습니다.
지금은 연구 경험을 바탕으로 컴퓨터 비전 모델 개발, 데이터 품질 관리, 모델 검증과 AI 서비스 구축으로 역량을 넓히고 있습니다.

| Core Expertise | 핵심 역량 |
| :--- | :--- |
| **Scientific Research** | 실험 설계 · 가설 검증 · 생물학적 데이터 분석 |
| **Industrial R&D** | 연구개발 기획 · 측정 기준 수립 · 기술 검증 |
| **Vision AI** | 데이터 품질 관리 · 모델 학습 및 평가 · 오류 분석 |
| **AI Engineering** | 추론 파이프라인 · API · 모델 서빙 |

<br/>

## Professional Experience

### ㈜두번째바다 기업부설연구소 · 연구소장
**2025.06 ~ 2026.06**

| 분야 | 주요 업무 |
| :--- | :--- |
| **Biological R&D** | 김 육상양식 기술 연구, 생육 조건 검토, 실험 설계 및 결과 분석 |
| **Vision AI Planning** | 수중 김 이미지 분할 및 성장 예측 과제 기획, 측정 기준 정의, 모델 결과 검토 |
| **Data-driven Aquaculture** | 수질 · 영상 모니터링 시스템 기획, 데이터 수집 기준 정의, 오염 원인 분석 |
| **R&D Management** | 연구개발 방향 설정, 과제 관리, 기술 검토 및 협업 |

<img src="card-01-rnd.svg" width="100%" alt="수중 김 이미지 분할 및 성장 예측 과제"/>

- **본인 역할:** 생물학적 측정 기준 수립, 개발 결과 검토, 학습 데이터 보강 및 개선 방향 제시
- **팀 개발:** 배경 · 김 · 기준 마커 분할 → 김 길이 자동 계산 → 성장 곡선 예측
- **모니터링:** 수질 센서와 카메라 영상 통합 대시보드 기획 및 관리, 기록 주기와 측정 항목 정의

<sub>AI 모델 구현은 담당 개발자와 팀원이 수행했습니다. 회사 코드 · 데이터 · 사진은 공개하지 않습니다.</sub>

<br/>

## Vision AI Projects

<img src="card-02-kimchi.svg" width="100%" alt="조각김치 이물 검출"/>

| 구분 | 내용 |
| :--- | :--- |
| **Problem** | 동일 촬영 세션의 이미지가 학습 · 평가 데이터에 혼재 |
| **Approach** | 촬영 세션 단위 재분할 및 독립 테스트 설계 |
| **My Contribution** | 데이터 누수 분석, 테스트 평가 제어 코드, 미검출 유형 분석 |
| **Result** | 데이터 누수 방지 및 독립 평가 체계 구축 |
| **Tech Stack** | `Python` `YOLO11` `Ultralytics` |

<img src="card-03-soybean.svg" width="100%" alt="콩잎 병해 분류 API"/>

| 구분 | 내용 |
| :--- | :--- |
| **Problem** | 병해 이미지 분류와 모델 결과의 신뢰성 확보 |
| **Approach** | ResNet-18 fine-tuning, Grad-CAM, 저확신 판정 보류 |
| **My Contribution** | 모델 학습 · 평가 및 API 기반 서빙 구현 |
| **Result** | Docker Compose 기반 분석 서비스 구성 |
| **Tech Stack** | `PyTorch` `Grad-CAM` `FastAPI` `Redis` `Celery` `PostgreSQL` `Docker` |

<img src="card-04-infection.svg" width="100%" alt="김 감염률 측정기"/>

| 구분 | 내용 |
| :--- | :--- |
| **Problem** | 현미경 이미지의 감염 단계 및 균사 침투 정도를 수작업으로 평가 |
| **Approach** | 자체 이미지 라벨링 도구 및 정량 분석 파이프라인 설계 |
| **My Contribution** | 생물학적 판정 기준 정의 및 분석 도구 개발 |
| **Status** | 개인 연구 프로젝트 · 개발 중 |
| **Tech Stack** | `Python` `OpenCV` `Segmentation` |

<details>
<summary><b>Additional Projects</b></summary>
<br/>

| 프로젝트 | 내용 |
| :--- | :--- |
| [바른품](https://github.com/HanaPark-lab/bareunpum_pose_action) | YOLO Pose · Random Forest 기반 육아 동작 분류. 팀 프로젝트, 모델 로드 · 검증 · 판정 로직 담당 |
| [Desk Habit Coach](https://github.com/HanaPark-lab/desk-habit-coach) | 영상 기반 책상 앞 활동 분석 및 생활 습관 기록. 팀 프로젝트 |
| 병뚜껑 유무 검사 | 실패 사례 분석 기반 엣지 방향 특징 및 자동 ROI 설계. 개인 프로젝트 |
| [이어팁 유무 검사](https://github.com/HanaPark-lab/eartip-inspection) | 전처리 비교 및 ROI 재설계. 개인 프로젝트 |
| [바다마중](https://github.com/HanaPark-lab/badamajung) | 해양생물 관찰 · 탐방 기록 앱. 개인 프로젝트, 개발 중 |

</details>

<br/>

## Academic Research

### Marine Algal Pathology & Cellular Signaling

김(*Pyropia*)과 난균의 상호작용을 중심으로 병원균의 발달 · 감염 기작과 숙주의 방어 반응을 연구했습니다.

| 연구 주제 | 주요 내용 |
| :--- | :--- |
| **Pathogen Development** | *Pythium porphyrae*의 NADPH oxidase 및 ROS 신호와 병원균 발달 연구 |
| **Pathogen Infection** | *Olpidiopsis*의 PI3K 신호, 감염 및 영양 획득 전략 연구 |
| **Host Defense** | 김의 ROS 기반 방어 반응 및 프로그램된 세포사멸 연구 |

**Methods** &nbsp; `Experimental Design` `Microscopy` `Molecular Biology` `Gene Expression Analysis` `Quantitative Analysis`

### Publications

- Kim YT, Kim R, Shim E, **Park H**, Klochkova TA, Kim GH (2023). Control of oomycete pathogens during *Pyropia* farming and processing using calcium propionate. *Algae* 38(1): 71–80. [DOI](https://doi.org/10.4490/algae.2023.38.3.8)
- *Journal of Experimental Botany* (2022), 공저자

### Education & Training

| 기간 | 기관 | 학위 및 교육 |
| :--- | :--- | :--- |
| 2026.07 ~ 현재 | KH정보교육원 | Vision AI 과정 |
| 2022.03 ~ 2026.02 | 공주대학교 | 생명과학 박사 |

<sub>석사 · 학사: 공주대학교 생명과학</sub>

<br/>

## Technical Skills

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=yolo&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

| 분야 | 기술 |
| :--- | :--- |
| **Data Analysis** | Python, NumPy, Pandas, Matplotlib |
| **AI & Vision** | Object Detection, Segmentation, Pose Estimation, Model Evaluation |
| **Backend** | FastAPI, Django, REST API |
| **Database & Task Queue** | PostgreSQL, SQLite, Redis, Celery |
| **Development** | Docker, Linux, Git, GitHub |

### Certifications

- ADsP (데이터분석 준전문가) · 취득
- 리눅스마스터 2급 · 1차 합격, 2차 준비 중

<br/>

## Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-gksk9063%40gmail.com-196977?style=flat-square&logo=gmail&logoColor=white)](mailto:gksk9063@gmail.com) [![GitHub](https://img.shields.io/badge/GitHub-HanaPark--lab-123C50?style=flat-square&logo=github)](https://github.com/HanaPark-lab)

<img src="profile-footer.svg" width="100%" alt="footer wave"/>

</div>
