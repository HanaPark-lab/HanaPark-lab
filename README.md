<a id="top"></a>

<div align="center">

<img src="profile-header.svg" width="100%" alt="Hana Park, Ph.D. in Life Science · Industrial R&D × Computer Vision × Applied AI"/>

<br/>

[![About](https://img.shields.io/badge/About-123C50?style=for-the-badge)](#-about-me)
[![Career](https://img.shields.io/badge/Career-196977?style=for-the-badge)](#-career)
[![Projects](https://img.shields.io/badge/Projects-258C91?style=for-the-badge)](#-projects)
[![Research](https://img.shields.io/badge/Research-3B9B91?style=for-the-badge)](#-research)
[![Contact](https://img.shields.io/badge/Contact-18647B?style=for-the-badge)](#-contact)

</div>

<br/>

## 🌊 About Me

> 김(해조류) 병해를 연구하던 생명과학 박사가, 사진으로 재고 판단하는 Vision AI를 공부하고 있습니다.

<table>
<tr>
<td width="33%" valign="top">

**🔬 Scientific Research**

김과 병원균을 직접 키우고, 현미경 관찰과 유전자 발현 분석으로 숙주–병원체 상호작용을 연구했습니다.

</td>
<td width="33%" valign="top">

**🧭 Industrial R&D**

김 육상양식 회사의 연구소장으로 배양 실험, 과제 기획, 측정 기준 정의와 결과 검토를 맡았습니다.

</td>
<td width="33%" valign="top">

**🤖 Vision AI**

팀 프로젝트에서 데이터 나누기, 평가, 틀린 결과 분석을 주로 맡고, 모델을 API로 서빙해 봤습니다.

</td>
</tr>
</table>

<br/>

## 🏢 Career

<table>
<tr><th width="150">기간</th><th>소속 · 역할</th><th>한 일</th></tr>
<tr><td>2026.07 ~</td><td><b>KH정보교육원</b><br/>Vision AI 과정</td><td>객체 검출 · 분류 · 평가 · 서빙 팀 프로젝트</td></tr>
<tr><td>2025.06 ~ 2026.06</td><td><b>두번째바다 기업부설연구소</b><br/>연구소장</td><td>김 육상양식 배양 조건 실험 · AI 과제 기획 · 국책과제 실무 · 팀 운영</td></tr>
<tr><td>2022.03 ~ 2026.02</td><td><b>공주대학교</b><br/>생명과학 박사</td><td>김 병해, 숙주–병원체 상호작용, ROS 신호 연구</td></tr>
</table>

<details>
<summary><b>연구소장으로 한 일 자세히 보기</b></summary>
<br/>

<table>
<tr><td width="110" nowrap><b>배양 조건</b></td><td>실험실 조건을 큰 수조로 옮겼을 때 성장이 느린 원인을 짚고, 비성장률 지표를 더해 조건끼리 비교할 수 있게 했습니다.</td></tr>
<tr><td width="110" nowrap><b>오염 원인</b></td><td>센서 수질 기록과 오염 정도를 비교해 pH 변화를 오염의 조기 신호로 쓰기로 했습니다.</td></tr>
<tr><td width="110" nowrap><b>배지 비용</b></td><td>배지 성분별 단가를 따져 비싼 성분을 대체할 수 있는지 실험으로 확인했습니다.</td></tr>
<tr><td width="110" nowrap><b>AI 과제</b></td><td>수조 김 사진 분할 · 성장 예측, 실시간 수질 · 영상 대시보드 과제를 기획하고 결과를 검토했습니다. 개발은 AI 담당자와 팀원들이 맡았습니다.</td></tr>
<tr><td width="110" nowrap><b>운영</b></td><td>국책과제 목표 관리와 보고, 연구 데이터 정리 규칙과 주간 회의 운영</td></tr>
</table>

<sub>회사 프로젝트라 코드와 데이터, 사진은 올리지 않았습니다.</sub>

</details>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<br/>

## 🚀 Projects

<img src="featured-01.svg" width="100%" alt="조각김치 이물검출, 6인 팀에서 평가 담당"/>

<table>
<tr><td width="96" nowrap><b>기간</b></td><td>2026.10 · 6인 팀 · 내 역할 <b>평가 · 실패 분석</b></td></tr>
<tr><td width="96" nowrap><b>문제</b></td><td>같은 촬영 세트의 사진이 학습과 평가 데이터에 함께 들어가 점수가 실제보다 좋게 나왔습니다.</td></tr>
<tr><td width="96" nowrap><b>수행</b></td><td>촬영 묶음 단위로 데이터를 다시 나누고, 테스트는 마지막에 한 번만 보도록 코드로 막았습니다. 모델이 놓친 이물의 유형을 정리해 다음 실험의 근거로 썼습니다.</td></tr>
<tr><td width="96" nowrap><b>기술</b></td><td><code>YOLO11</code> <code>Ultralytics</code> <code>Python</code></td></tr>
</table>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<br/>

<img src="featured-02.svg" width="100%" alt="콩잎 병해 분류 API, 혼자 진행"/>

<table>
<tr><td width="96" nowrap><b>기간</b></td><td>2026.11 · 개인</td></tr>
<tr><td width="96" nowrap><b>문제</b></td><td>병든 잎을 정상으로 판정하는 실수가 가장 위험하다고 봤습니다.</td></tr>
<tr><td width="96" nowrap><b>수행</b></td><td>ResNet-18을 fine-tuning하고 Grad-CAM으로 모델이 병반을 보고 판단하는지 확인했습니다. 확신이 낮은 판정은 보류하도록 했습니다.</td></tr>
<tr><td width="96" nowrap><b>서비스</b></td><td>FastAPI → Redis → Celery → PostgreSQL을 Docker Compose로 묶어 띄웠습니다.</td></tr>
<tr><td width="96" nowrap><b>기술</b></td><td><code>PyTorch</code> <code>ResNet-18</code> <code>Grad-CAM</code> <code>FastAPI</code> <code>Celery</code> <code>Docker</code></td></tr>
</table>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<br/>

<img src="featured-03.svg" width="100%" alt="김 감염률 측정기, 박사 연구에서 시작한 개인 프로젝트"/>

<table>
<tr><td width="96" nowrap><b>기간</b></td><td>2026.11 ~ 진행 중 · 개인</td></tr>
<tr><td width="96" nowrap><b>문제</b></td><td>박사 과정 때 현미경으로 김의 감염 정도를 눈으로 매겨서, 사람마다 판단이 달랐습니다.</td></tr>
<tr><td width="96" nowrap><b>수행</b></td><td>감염 단계와 균사 침투 정도를 사진으로 재는 분석 도구를 만들고 있습니다.</td></tr>
<tr><td width="96" nowrap><b>기술</b></td><td><code>Python</code> <code>OpenCV</code> <code>Segmentation</code></td></tr>
</table>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

#### 🗂 그 밖의 프로젝트

| 프로젝트 | 내용 | 형태 |
| :--- | :--- | :-: |
| [바른품](https://github.com/HanaPark-lab/bareunpum_pose_action) | YOLO Pose 관절 특징과 Random Forest로 육아 동작을 분류 · 모델 로드 · 검증 · 판정 로직 담당 | 팀 |
| [Desk Habit Coach](https://github.com/HanaPark-lab/desk-habit-coach) | 책상 앞 활동을 영상으로 분석해 생활 습관을 기록하는 웹 서비스 | 팀 |
| 병뚜껑 유무 검사 | 검은 뚜껑과 어두운 사진에서 틀리는 원인을 찾아 엣지 방향 특징과 자동 ROI로 바꿈 | 개인 |
| [이어팁 유무 검사](https://github.com/HanaPark-lab/eartip-inspection) | 전처리를 여러 가지 비교한 뒤 ROI를 다시 설계 | 개인 |
| [바다마중](https://github.com/HanaPark-lab/badamajung) | 해양생물 관찰과 탐방 기록을 돕는 앱 (개발 중) | 개인 |

<br/>

## 🔬 Research

**박사 연구:** 김(*Pyropia*)과 난균의 상호작용. 병원균의 발달과 활성산소(ROS) 신호, 김의 방어 반응을 연구했습니다.

`Marine Algal Pathology` `Host–Pathogen Interaction` `Oomycetes` `ROS Signaling` `Programmed Cell Death`

| 구분 | 내용 |
| :--- | :--- |
| 🎓 **학위** | 공주대학교 생명과학 박사 (2026.02) |
| 📄 **논문** | Kim YT, Kim R, Shim E, **Park H**, Klochkova TA, Kim GH (2023). Control of oomycete pathogens during *Pyropia* farming and processing using calcium propionate. *Algae* 38(1): 71–80. [DOI](https://doi.org/10.4490/algae.2023.38.3.8) |
| 📄 **논문** | *Journal of Experimental Botany* (2022), 공저자 |
| 📜 **자격증** | ADsP · 리눅스마스터 2급 필기 |

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<br/>

## 🛠 Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=yolo&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

<br/>

## 📬 Contact

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-HanaPark--lab-123C50?style=flat-square&logo=github)](https://github.com/HanaPark-lab)
[![Email](https://img.shields.io/badge/Email-196977?style=flat-square&logo=gmail&logoColor=white)](mailto:gksk9063@gmail.com)

<img src="profile-footer.svg" width="100%" alt="footer wave"/>

</div>
