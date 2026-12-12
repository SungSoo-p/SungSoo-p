# 박성수 · 데이터 분석가

> 질문을 지표로 바꾸고, 지표를 의사결정으로 연결합니다.
> *I turn questions into metrics, and metrics into decisions.*

데이터 분석가를 준비하며 **전처리 → 지표 설계 → 모델링 → 의사결정 제안**의 흐름을 끝까지 해 본 프로젝트를 정리합니다.

---

### 지금

- 🎓 **Oracle AI Startup Bootcamp 2기** — 대전, 2026.12 ~ 2027.02 (진행 중)
- ✅ **코드잇 스프린트 데이터 분석 트랙 12기** 수료 (2026.05)
- 📚 **K-뉴딜 아카데미** 훈련생 (2026.07 ~)
- 🧾 **ADSP** · **SQLD**

---

### 🚀 만든 것 (Live)

매일 쓰는 도구를 직접 만들어 배포했습니다. 분석 결과가 화면에서 바로 확인되는 형태로 남기는 편입니다.

| 서비스 | 설명 | 링크 |
|---|---|---|
| **점심 메뉴 추천기** | 대전도시공사 근처 식당을 종류·도보 거리로 골라 무작위 추천. 카드에서 메뉴·가격 입력, 네이버 메뉴판 붙여넣기 지원 | [live](https://sungsoo-p.github.io/lunch-picker/) · [code](https://github.com/SungSoo-p/lunch-picker) |
| **예산 메뉴 추천기** | 예산과 종류를 고르면 1km 안에서 그 금액으로 먹을 수 있는 메뉴를 추천. 점심 추천기의 가격 데이터를 연동 | [live](https://sungsoo-p.github.io/budget-menu/) · [code](https://github.com/SungSoo-p/budget-menu) |

`HTML` `JavaScript` `GitHub Pages` — 단일 페이지, 데이터는 브라우저(localStorage)에만 저장

---

### 📊 분석 프로젝트

#### 1. 공유오피스 체험 고객 구매 전환 예측 (2026.03)
체험 3일 고객 **7,611명**의 신청·방문·접속·지점·결제 5개 테이블을 병합해 유료 전환을 예측했습니다.
- 결측·자정 경계 입퇴실 기록 정리, 전환 직결 파생변수 설계
- VIF > 10 변수 제거(수치형 17개), 로그 변환·임계값 조정
- 모델 6종 GridSearch 비교 → **ROC-AUC 0.7319** (Gradient Boosting), LightGBM 0.7315
- 팀 최종 모델의 베이스라인·데이터마트 담당

`Python` `pandas` `scikit-learn` `XGBoost` `LightGBM`

#### 2. 채용 플랫폼 지원 전환 분석 — JIS / CPS 지표 설계 (2026.01)
북마크는 하는데 지원은 **7% 미만**으로 이어지는 구간을 분석했습니다.
- 채용 퍼널 6개 테이블 전처리 (KST 통일, 상시채용 처리, 헤비유저 제거)
- **JIS**(공고 정보 품질) · **CPS**(기업 신뢰) 지표를 직접 설계, 집계형 이항 로지스틱 회귀로 가중치 산정
- 연봉(p=0.2)·조회수(p=0.6) 항목을 근거와 함께 제외
- JIS 상·중·하 그룹별 전환율 차이 검증, 기업용 공고 진단 가이드·전환 예측 시뮬레이션 제안

`Python` `pandas` `statsmodels` `로지스틱 회귀`

#### 3. 서울 지하철 2호선 혼잡도 분석 (2025.11)
차량 내부 혼잡도는 있지만 역사 혼잡도 정보는 없다는 공백에서 출발했습니다.
- 2024년 승하차 데이터 + 승강장 면적 결합, 역별 **대체 혼잡 지표** 설계
- 평일 08~09시·18~19시 / 주말 12~19시 혼잡 집중, 강남역 최고
- 지역 특성·강수량 가설 검증, 팀 발표자

`Python` `pandas` `matplotlib` `seaborn`

---

### 🛠 기술 스택

- **Language** — Python, SQL, R
- **Analysis** — pandas, NumPy, matplotlib, seaborn, scipy
- **ML** — scikit-learn, XGBoost, LightGBM, GridSearchCV, 다중공선성(VIF)
- **Statistics** — 카이제곱 검정, Mann-Whitney U, 상관분석, 로지스틱 회귀
- **Tool** — Google Colab, Git/GitHub, GitHub Pages, n8n

---

### 📫 연락

- Email: pcx200@naver.com
- GitHub: [@SungSoo-p](https://github.com/SungSoo-p)

<sub>프로젝트별 상세 기록(문제 정의, 가설, 검증 과정)은 필요하실 때 정리해 공유드립니다.</sub>
