<!-- GitHub Profile README | HanaPark-lab -->
<a id="top"></a>

<div align="center">

<img src="assets/header.svg" width="100%" alt="Hana Park Ph.D. | Marine Life Science × Industrial R&D × Vision AI" />

<br />

[![About](https://img.shields.io/badge/ABOUT-184759?style=for-the-badge)](#about)
[![Career](https://img.shields.io/badge/CAREER-206B78?style=for-the-badge)](#career)
[![Projects](https://img.shields.io/badge/PROJECTS-288987?style=for-the-badge)](#projects)
[![Research](https://img.shields.io/badge/RESEARCH-3C8071?style=for-the-badge)](#research)
[![Skills](https://img.shields.io/badge/SKILLS-4C718C?style=for-the-badge)](#skills)
[![Contact](https://img.shields.io/badge/CONTACT-967C61?style=for-the-badge)](#contact)

</div>

<br />

<a id="about"></a>
## 🌊 About Me

> **생명과학의 문제를 정의하고, 실험으로 검증하며, 컴퓨터 비전과 AI로 해결합니다.**

김(*Pyropia*)과 병원균의 상호작용을 연구한 **생명과학 박사**입니다. 김 육상양식 기업에서 **연구소장**으로 근무하며 실험 설계, 정량 측정 기준 수립, AI 기반 이미지 분석 과제 기획·검토를 담당했습니다. 현재는 축적한 도메인 지식을 기반으로 **Vision AI 모델 개발·검증과 서비스 구현** 역량을 확장하고 있습니다.

<table>
<tr>
<td width="33%" valign="top"><b>🔬 Scientific Research</b><br /><sub>가설 수립 · 실험 설계<br />현미경 · 분자생물학 · 데이터 해석</sub></td>
<td width="33%" valign="top"><b>🏢 Industrial R&D</b><br /><sub>연구과제 기획 · 정량 측정<br />기술 검증 · 연구개발 관리</sub></td>
<td width="33%" valign="top"><b>🤖 Vision AI</b><br /><sub>데이터 품질 · 모델 평가<br />추론 파이프라인 · API</sub></td>
</tr>
</table>

<div align="right"><a href="#top"><sub>↑ Top</sub></a></div>

<br />

<a id="career"></a>
## 🏢 Professional Experience

<img src="assets/career.svg" width="100%" alt="Second Ocean — Head of R&D | Marine aquaculture, measurement design, AI project planning" />

**㈜두번째바다 기업부설연구소 · 연구소장**  
<sub>2025.06 – 2026.06 | 김 육상양식 기술 R&D</sub>

- **Biological R&D** · 김 생육·양식 실험 설계, 분석 및 측정 기준 수립
- **Vision AI Planning** · 수중 김 이미지 분할·성장 분석 과제 기획, 결과 검토 및 개선 방향 도출
- **R&D Management** · 연구 과제 운영, 데이터 수집 기준 정립, 협력 및 기술 검토

<sub>※ AI 모델 자체는 전담 개발자가 구현했으며, 저는 연구 요구사항·측정 기준 정의·결과 검토를 담당했습니다. 회사 내부 데이터와 코드는 공개하지 않습니다.</sub>

<div align="right"><a href="#top"><sub>↑ Top</sub></a></div>

<br />

<a id="projects"></a>
## 🚀 Selected Vision AI Projects

<sub>연구 도메인과 AI 개발 역량을 연결하는 대표 프로젝트입니다. 프로젝트별로 **직접 수행한 작업**과 **진행 상태**를 구분했습니다.</sub>

### 01 · Seaweed Disease Quantification

<img src="assets/project-seaweed.svg" width="100%" alt="Seaweed Disease Quantification — microscopy image annotation and infection measurement, in development" />

**김 감염률 측정기 | 개인 연구 프로젝트 · 개발 중**

- **Problem** · 감염 단계와 균사 침투·확산 정도를 현미경 이미지에서 일관되게 정량화하기 어려움
- **My Role** · 생물학적 판정 기준 정의, 자체 웹 라벨링 도구 및 정량 분석 흐름 설계
- **Stack** · `Python` `OpenCV` `Image Analysis` `Annotation`  

### 02 · Kimchi Foreign Object Detection

<img src="assets/project-kimchi.svg" width="100%" alt="Kimchi Foreign Object Detection — dataset quality and leakage-aware evaluation" />

**조각김치 이물 검출 | Vision AI 팀 프로젝트**

- **Problem** · 동일 촬영 세션 이미지가 학습·평가 데이터에 섞이는 데이터 누수 위험
- **My Role** · 촬영 세션 단위 재분할 및 독립 테스트 설계, 미검출·오검출 사례 분석
- **Stack** · `Python` `YOLO11` `Ultralytics`  

### 03 · Soybean Leaf Disease Classification API

<img src="assets/project-soybean.svg" width="100%" alt="Soybean Leaf Disease Classification API — model evaluation and serving" />

**콩잎 병해 분류 API | Vision AI 프로젝트**

- **Problem** · 병해 분류 모델의 판정 근거와 서비스 적용 가능성 검증
- **Approach** · ResNet-18 fine-tuning, Grad-CAM 분석, 저확신 판정 보류, API 서빙
- **Stack** · `PyTorch` `FastAPI` `Redis` `Celery` `PostgreSQL` `Docker`  

<details>
<summary><b>📂 Additional Projects — 다른 프로젝트 보기</b></summary>

<br />

| 프로젝트 | 주요 내용 · 역할 |
| :--- | :--- |
| [바른품](https://github.com/HanaPark-lab/bareunpum_pose_action) | YOLO Pose + Random Forest 동작 인식 · **모델 로드/검증/판정 로직** 담당 (팀) |
| [Desk Habit Coach](https://github.com/HanaPark-lab/desk-habit-coach) | 자세 기반 일상 동작 분석 · 팀 프로젝트 |
| [병뚜껑 유무 검사](https://github.com/HanaPark-lab/bottle-cap-inspection) | 영상 특징과 ROI 기반 검사 · 개인 프로젝트 |
| [Biolog Culture Platform](https://github.com/HanaPark-lab/biolog-culture-platform) | 배양 관련 플랫폼 프로젝트 |
| [이어팁 유무 검사](https://github.com/HanaPark-lab/eartip-inspection) | ROI 및 전처리 기반 검사 · 개인 프로젝트 (저장소 링크 확인 필요) |
| [바다마중](https://github.com/HanaPark-lab/badamajung) | 해양생물 탐방·관찰 기록 앱 · 개발 중 (저장소 링크 확인 필요) |

</details>

<div align="right"><a href="#top"><sub>↑ Top</sub></a></div>

<br />

<a id="research"></a>
## 🔬 Academic Research & Education

<img src="assets/research.svg" width="100%" alt="Academic Research — Pyropia–oomycete interactions, ROS signaling and host defense" />

**Ph.D. in Life Science** · Kongju National University (2026)  
**M.S. / B.S. in Life Science** · Kongju National University

김(*Pyropia*)–난균 상호작용을 중심으로 **병원균 발달·감염 메커니즘과 숙주의 세포 방어 반응**을 연구했습니다.

| 연구 축 | 핵심 질문 |
| :--- | :--- |
| **Pathogen Development** | *Pythium porphyrae*의 NADPH oxidase/ROS 신호가 발달에 미치는 영향 |
| **Pathogen Infection** | *Olpidiopsis*의 PI3K 신호와 감염·영양 전략 |
| **Host Defense** | *Pyropia*의 ROS 기반 방어 반응 및 세포사멸 |

**Selected Publications**  
- Kim YT, Kim R, Shim E, **Park H**, Klochkova TA, Kim GH (2023). *Control of oomycete pathogens during Pyropia farming and processing using calcium propionate*. **Algae** 38(1):71–80. [DOI](https://doi.org/10.4490/algae.2023.38.3.8)
- *Journal of Experimental Botany* (2022) · 공저자 (상세 서지정보 추가 예정)

**AI Training** · KH정보교육원 Vision AI 과정 (2026.07 – 현재)

<div align="right"><a href="#top"><sub>↑ Top</sub></a></div>

<br />

<a id="skills"></a>
## 🛠 Tech Stack

**AI · Computer Vision**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-13294B?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Backend · Data**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)

**Development**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

<sub>관심 분야: Scientific Image Analysis · AI for Biology · Research Automation</sub>

<div align="right"><a href="#top"><sub>↑ Top</sub></a></div>

<br />

<a id="contact"></a>
## 📬 Contact

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-HanaPark--lab-184759?style=for-the-badge&logo=github)](https://github.com/HanaPark-lab)
[![Email](https://img.shields.io/badge/Email-gksk9063%40gmail.com-288987?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gksk9063@gmail.com)

<br />

**From scientific discovery to AI-driven solutions.**

<img src="assets/footer.svg" width="100%" alt="Ocean-inspired wave footer" />

</div>
