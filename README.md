# LAMBOR GUINEA 🐹
### Interactive Automotive Showroom Website

> **차량 탐색부터 커스터마이징, MY GARAGE까지 — 온라인에서 경험하는 나만의 자동차 전시장**

LAMBOR GUINEA는 실제 자동차 전시장을 방문한 듯한 경험을 제공하는 **인터랙티브 자동차 브랜드 웹사이트**입니다. 사용자는 다양한 차량을 탐색하고, 모델별 성능과 디자인을 확인하며, 외장 색상을 직접 선택할 수 있습니다. 관심 차량과 커스터마이징 결과, 시승·구매 상담 문의 내역은 MY GARAGE에서 한눈에 관리할 수 있습니다.

HTML, CSS, JavaScript를 활용한 **4인 팀 프론트엔드 프로젝트**입니다. 실제 람보르기니 웹사이트의 시각적 표현을 참고하여 어두운 배경과 노란색 포인트, 대형 차량 이미지 및 인터랙션을 적용했습니다.

## ✨ 주요 기능

| 기능 | 설명 |
| --- | --- |
| **HOME** | 스크롤에 반응하는 차량 등장 애니메이션, 모델 전환 및 트림 선택, 상담 문의 모달 |
| **ABOUT** | 브랜드 소개 및 브랜드 콘셉트 전달 |
| **MODELS** | 전체 모델 탐색, 스포츠카·SUV·리미티드 카테고리 필터, 정렬, 페이지네이션, 북마크 |
| **MODEL DETAILS** | 차량별 주요 성능 및 제원, 트림 변경, 디자인 탭과 이미지 슬라이드, 시승·구매 상담 문의 |
| **CUSTOMIZE** | 커스터마이징할 모델 선택 후 외장 색상 변경과 차량 이미지 실시간 확인 |
| **MY GARAGE** | 관심 차량, 저장한 외장 색상, 최근 본 차량, 문의 내역 조회 및 삭제 |

### 🚘 차량 탐색 및 비교
- 모델 카테고리별 필터링과 정렬 기능을 제공합니다.
- 차량 목록은 한 페이지에 6대씩 표시됩니다.
- 상세 페이지에서 모델별 성능, 제원, 트림 및 디자인 이미지를 확인할 수 있습니다.
- 북마크로 관심 차량을 저장하거나 해제할 수 있습니다.

### 🎨 외장 색상 커스터마이징
- 스포츠카 또는 SUV 모델을 선택해 외장 색상을 변경할 수 있습니다.
- 색상 옵션 선택 시 해당 색상의 차량 이미지가 즉시 변경됩니다.
- **저장하기** 버튼을 누르면 선택한 색상이 브라우저에 저장되며 MY GARAGE에서 확인할 수 있습니다.
- 일부 LIMITED 모델은 커스터마이징 대상에서 제외됩니다.

### 🏁 MY GARAGE
- 북마크한 **관심 차량**
- 외장 색상을 저장한 **커스터마이징 차량**
- 최대 3대까지 표시되는 **최근 본 차량**
- **시승·구매 상담 문의 내역**

각 항목을 확인하고 필요 없는 기록을 삭제할 수 있습니다. 저장된 데이터는 같은 브라우저의 `localStorage`를 사용하므로 페이지 이동이나 새로고침 이후에도 유지됩니다.

> **참고:** 문의 기능은 학습용 프론트엔드 시연 기능입니다. 실제 상담 예약이나 서버 전송은 이루어지지 않으며 입력 정보는 사용자의 브라우저에만 저장됩니다. 실제 개인정보를 입력하지 않는 것을 권장합니다.

## 🛠 기술 스택

| 구분 | 기술 | 활용 |
| --- | --- | --- |
| Markup | HTML5 | 페이지별 시맨틱 구조 및 폼 구성 |
| Styling | CSS3 | 공통 디자인 시스템, 반응형 레이아웃, 전환 및 애니메이션 |
| Programming | Vanilla JavaScript | 이벤트 처리, DOM 조작, 필터링, 슬라이드, 동적 렌더링 |
| Data | JSON | 차량 정보 및 이미지 경로 구조화 |
| Data loading | Fetch API | 차량 데이터 파일 비동기 로딩 |
| Storage | Web Storage API (`localStorage`) | 관심 차량, 색상 선택, 최근 본 차량, 문의 기록 유지 |
| Collaboration | Git & GitHub | 버전 관리 및 팀 협업 |

## 🔍 핵심 구현 포인트

**1. JSON 기반 동적 렌더링**

차량 이름, 카테고리, 성능, 이미지, 커스터마이징 옵션 등을 `9_Lamborguinea_cars.json`에서 관리합니다. 페이지별 JavaScript는 `fetch()`로 이 데이터를 불러와 화면에 필요한 요소를 동적으로 생성합니다.

**2. 사용자 상호작용 구현**

스크롤 위치에 따른 차량 애니메이션, 모델 전환, 상세 이미지 슬라이드, 색상 선택, 북마크, 상담 문의 모달 등을 JavaScript 이벤트와 DOM 조작으로 구현했습니다.

**3. 페이지 간 상태 유지**

`localStorage`에 선택 모델 및 사용자의 활동 기록을 저장해 페이지 간 경험을 연결했습니다. 별도 회원가입이나 서버 데이터베이스 없이 MY GARAGE 기능을 시연할 수 있습니다.

## 📂 프로젝트 구조

```text
Lamborguinea-webp-9/
├── 9_Lamborguinea_main.html         # 메인 페이지
├── 9_Lamborguinea_about.html        # 브랜드 소개
├── 9_Lamborguinea_models.html       # 모델 목록
├── 9_Lamborguinea_details.html      # 모델 상세
├── 9_Lamborguinea_customize.html    # 커스터마이징 모델 선택
├── 9_Lamborguinea_configure.html    # 외장 색상 설정
├── 9_Lamborguinea_mygarage.html     # MY GARAGE
├── 9_Lamborguinea_cars.json         # 공통 차량 데이터
├── 9_Lamborguinea_common.css        # 공통 스타일
├── 9_Lamborguinea_*.css             # 페이지별 스타일
├── 9_Lamborguinea_*.js              # 페이지별 동작
└── images/                          # 이미지 리소스
```

## 🚀 실행 방법

1. 저장소를 클론합니다.

```bash
git clone https://github.com/skgmny/Lamborguinea-webp-9.git
cd Lamborguinea-webp-9
```

2. VS Code의 **Live Server** 또는 다른 로컬 HTTP 서버를 실행합니다. 차량 데이터가 `fetch()`로 로드되므로 HTML 파일을 `file://` 경로로 직접 여는 방식은 권장하지 않습니다.

3. 브라우저에서 `9_Lamborguinea_main.html`에 접속합니다.

예를 들어 Python이 설치되어 있다면 다음과 같이 실행할 수 있습니다.

```bash
python -m http.server 8000
```

이후 `http://localhost:8000/9_Lamborguinea_main.html`에 접속합니다.

## 👥 Team 9

**김사랑 · 김윤하 · 조민체 · 최석인**

4인 팀으로 기획 및 프론트엔드 웹사이트 제작을 진행했습니다.

## 📌 프로젝트 정보

- **유형:** 프론트엔드 웹 개발 팀 프로젝트
- **기술:** HTML / CSS / JavaScript / JSON
- **핵심 주제:** 자동차 브랜드 경험, 인터랙티브 UI, 커스터마이징, 개인화된 차량 기록
- **저장소:** [GitHub — Lamborguinea-webp-9](https://github.com/skgmny/Lamborguinea-webp-9)

---

### Disclaimer

본 프로젝트는 **교육용·비상업적 웹사이트**로, Automobili Lamborghini의 공식 웹사이트가 아닙니다. 차량 관련 이미지 및 정보는 [Automobili Lamborghini](https://www.lamborghini.com/)를 참고했습니다. 상표 및 이미지에 대한 권리는 각 권리자에게 있습니다.
