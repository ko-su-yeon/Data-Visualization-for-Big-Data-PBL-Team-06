# GLP-1 계열 의약품의 이상사례 신고 패턴 분석 및 반응명 정보에 따른 중대 신고 분류 성능 비교

**덕성여자대학교 데이터사이언스학과**

Department of Data Science, Duksung Women's University

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ko-su-yeon/Data-Visualization-for-Big-Data-PBL-Team-06/blob/main/code/GLP1_PBL_All_in_One.ipynb)

## 1. 연구 개요 (Overview)

본 연구는 GLP-1 계열 의약품의 이상사례 신고 데이터를 활용하여 신고 패턴과 중대 신고 특성을 분석하고, 반응명 정보의 추가에 따른 중대 신고 분류 성능을 비교한다.

GLP-1 계열 의약품은 당뇨병 치료뿐만 아니라 체중 관리 목적으로도 활용되고 있으며, 이에 따라 이상사례 신고 특성에 대한 체계적인 분석의 필요성이 증가하고 있다. 특히 신고 빈도가 높은 반응이 반드시 높은 중대 신고 비율을 나타내는 것은 아니므로, 신고 빈도와 중대 신고 여부를 함께 고려한 분석이 필요하다.

이를 위해 GLP-1 계열 의약품 7개 성분의 이상사례 신고 자료를 대상으로 탐색적 데이터 분석(EDA), 머신러닝 기반 분류 실험 및 인터랙티브 데이터 시각화를 수행하였다.

분석 및 실험 결과를 바탕으로 학술대회 논문과 발표자료를 작성하였으며, 연구 결과의 검토와 재현을 지원하기 위해 원본 데이터, 전체 연구 코드 및 시각화 산출물을 공개한다.

### 연구 목적 (Research Objectives)

- 성분별·연도별·국가별 이상사례 신고 패턴 분석
- 의약품 성분 및 환자 특성에 따른 중대 신고 비율 비교
- 주요 반응의 신고 빈도와 중대 신고 비율 간 차이 분석
- 반응명 및 반응 수의 추가에 따른 중대 신고 분류 성능 비교
- 인터랙티브 대시보드를 활용한 연구 결과의 시각화 및 데이터 탐색 환경 제공

<br>

---

<br>

## 2. 저장소 구성 (Repository Structure)

```text
Data-Visualization-for-Big-Data-PBL-Team-06/
│
├── data/
│   └── adverse_events.xlsx
│
├── code/
│   └── GLP1_PBL_All_in_One.ipynb
│
├── visualization/
│   ├── GLP1_Interactive_Dashboard.html
│   ├── GLP1_PBL_Results.zip
│   └── 6조 PPT.pdf
│
└── README.md
```

| 파일 및 디렉터리 | 설명 |
|---|---|
| [`data/`](./data/) | 연구에 사용된 원본 데이터 |
| [`code/`](./code/) | 데이터 전처리, 탐색적 데이터 분석, 머신러닝 및 시각화 코드 |
| [`visualization/`](./visualization/) | 분석 결과, 시각화 산출물 및 학회 발표자료 |
| [`adverse_events.xlsx`](./data/adverse_events.xlsx) | GLP-1 계열 의약품 이상사례 신고 원자료 |
| [`GLP1_PBL_All_in_One.ipynb`](./code/GLP1_PBL_All_in_One.ipynb) | 전체 연구 분석 및 실험을 포함한 통합 노트북 |
| [`GLP1_Interactive_Dashboard.html`](./visualization/GLP1_Interactive_Dashboard.html) | 조건별 이상사례 신고 현황 탐색을 위한 인터랙티브 대시보드 |
| [`GLP1_PBL_Results.zip`](./visualization/GLP1_PBL_Results.zip) | 연구 분석표 및 시각화 산출물 |
| [`6조 PPT.pdf`](./visualization/6%EC%A1%B0%20PPT.pdf) | 학회 발표자료 |

<br>

---

<br>

## 3. 데이터셋 (Dataset)

### 데이터 출처 (Data Source)

- **Dataset:** GLP-1 Weight Loss Drugs Master Dataset 2017-2026
- **Source:** Kaggle
- **Contributor:** devtayyabsajjad
- **Data File:** `data/adverse_events.xlsx`
- **Observation Period:** 2012.11.23 ~ 2025.01.17
- **Reference:** [GLP-1 Weight Loss Drugs Master Dataset 2017-2026](https://www.kaggle.com/datasets/devtayyabsajjad/glp-1-weight-loss-drugs-master-dataset-2017-2026)

데이터셋의 공식 명칭에 포함된 기간과 본 연구에 사용된 원자료의 실제 관측 기간은 구분하여 제시하였다.

### 데이터 기본 정보 (Dataset Description)

| 항목 | 내용 |
|---|---:|
| 원본 데이터 행 수 | 149,209 |
| 원본 데이터 열 수 | 16 |
| 분석 대상 의약품 성분 수 | 7 |
| 고유 신고 건수 | 54,170 |
| 중대 신고 건수 | 15,502 |
| 전체 중대 신고 비율 | 28.6% |
| 고유 반응명 수 | 4,604 |

### 주요 데이터 변수 (Data Variables)

| 변수명 | 설명 |
|---|---|
| `safetyreportid` | 이상사례 신고 식별자 |
| `generic_name` | 의약품 성분명 |
| `brand_queried` | 조회 대상 의약품 브랜드 |
| `receive_date` | 신고 접수일 |
| `country` | 보고 국가 |
| `serious` | 중대 신고 여부 |
| `seriousness_death` | 사망 관련 중대성 표식 |
| `seriousness_lifethreatening` | 생명 위협 관련 중대성 표식 |
| `seriousness_hospitalization` | 입원 관련 중대성 표식 |
| `seriousness_disabling` | 장애 관련 중대성 표식 |
| `patient_age` | 환자 연령 |
| `patient_age_unit` | 환자 연령 단위 |
| `patient_sex` | 환자 성별 |
| `patient_weight_kg` | 환자 체중 |
| `reaction` | 이상사례 반응명 |
| `reaction_outcome` | 이상사례 반응 결과 |

### 분석 단위 (Unit of Analysis)

원본 데이터에는 하나의 신고에 여러 이상사례 반응이 포함될 수 있으므로, 분석 목적에 따라 신고 단위와 신고·반응 단위를 구분하였다.

- **신고 단위:** 고유 신고 식별자를 기준으로 집계하며, 성분별·연도별·국가별 신고 현황 및 중대 신고 분류 실험에 활용한다.
- **신고·반응 단위:** 신고와 반응의 조합을 기준으로 집계하며, 주요 반응별 신고 빈도 및 중대 신고 비율 분석에 활용한다.
- **중대 신고 여부:** 원자료에 기록된 `serious` 변수를 기준으로 정의한다.

본 연구에서 산출한 신고 건수와 중대 신고 비율은 수집된 신고 자료에 대한 기술통계이며, 실제 의약품 투약자의 이상반응 발생률을 의미하지 않는다.

<br>

---

<br>

## 4. 연구 방법론 (Methodology)

### 4.1. 연구 수행 과정 (Research Framework)

본 연구는 CRISP-DM(Cross-Industry Standard Process for Data Mining)을 기반으로 연구 문제 정의, 데이터 이해 및 준비, 탐색적 데이터 분석, 모델링, 평가 및 결과 활용의 과정을 수행하였다.

| 연구 단계 | 주요 수행 내용 |
|---|---|
| 업무 이해 (Business Understanding) | 연구 문제 및 중대 신고 분류 과제 정의 |
| 데이터 이해 (Data Understanding) | 원자료 구조, 변수 및 신고 특성 파악 |
| 데이터 준비 (Data Preparation) | 데이터 품질 점검, 전처리 및 분석 단위 구성 |
| 모델링 (Modeling) | 시간순 데이터 분할, 후보 모델 비교 및 모델 선정 |
| 평가 (Evaluation) | 탐색적 데이터 분석 결과 및 머신러닝 분류 성능 평가 |
| 결과 활용 (Deployment) | 연구 결과 시각화, 인터랙티브 대시보드 구현 및 학술대회 발표자료 작성 |

### 4.2. 데이터 전처리 (Data Preprocessing)

데이터의 일관성을 확보하고 중복 집계로 인한 분석 오류를 방지하기 위해 다음과 같은 전처리를 수행하였다.

- 원본 데이터의 구조 및 필수 변수 확인
- 데이터 품질 검사 및 결측값 확인
- 고유 신고 식별자를 기준으로 신고 단위 데이터 구성
- 신고와 반응의 조합을 기준으로 신고·반응 단위 데이터 구성
- 원자료의 `serious` 변수를 활용한 중대 신고 여부 정의
- 환자 연령을 연 단위로 환산
- 체중이 0kg 이하 또는 500kg 초과인 값을 주 분석에서 결측값으로 처리
- 신고 접수일을 활용한 연도별 분석 변수 구성
- 분석 목적에 따른 데이터 집계 및 시각화용 데이터 구성

### 4.3. 탐색적 데이터 분석 (Exploratory Data Analysis)

GLP-1 계열 의약품의 이상사례 신고 특성을 파악하기 위해 다음과 같은 탐색적 데이터 분석을 수행하였다.

| 분석 영역 | 분석 내용 |
|---|---|
| 성분별 분석 | 의약품 성분별 이상사례 신고 건수 및 분포 |
| 연도별 분석 | 연도에 따른 이상사례 신고 추이 |
| 성분·연도별 분석 | 의약품 성분과 연도에 따른 신고 분포 |
| 국가별 분석 | 보고 국가별 이상사례 신고 현황 |
| 환자 특성 분석 | 성별 및 연령대별 중대 신고 비율 |
| 성분별 중대 신고 분석 | 의약품 성분에 따른 중대 신고 비율 |
| 반응별 분석 | 주요 반응별 신고 빈도 및 중대 신고 비율 |
| 신뢰구간 분석 | Wilson 95% 신뢰구간을 활용한 중대 신고 비율 비교 |
| 조건별 분석 | 2024년 의약품 성분 및 보고 국가별 신고 현황 |

### 4.4. 머신러닝 실험 (Machine Learning)

기본 신고정보와 반응 관련 정보의 활용에 따른 중대 신고 분류 성능을 비교하기 위해 다음과 같이 모델을 구성하였다.

| 모델 | 구성 |
|---|---|
| Baseline | 랜덤 포레스트(Random Forest) 기반 재현 실험 |
| Model A | 의약품 성분, 보고 국가, 환자 특성, 신고 접수일 등 기본 신고정보 활용 |
| Model B | Model A의 기본 신고정보에 코딩된 반응명 및 반응 수 추가 |

#### 실험 설정 (Experimental Setup)

- **Target Variable:** 중대 신고 여부 (`serious`)
- **Data Split:** 신고 접수 시점을 기준으로 한 시간순 데이터 분할
- **Test Period:** 2023.12.30 ~ 2025.01.17
- **Test Samples:** 8,113건
- **Serious Reports in Test Set:** 2,014건
- **Selected Model (Model A & Model B):** Logistic Regression
- **Random Seed:** 42

시간순으로 구분된 학습, 모델 선정, 보정 및 시험 데이터를 활용하여 모델을 평가하였다.

Model A와 Model B의 성능을 비교하여 반응명 및 반응 수의 추가가 기록된 중대 신고 여부의 분류 성능에 미치는 영향을 분석하였다.

#### 평가 지표 (Evaluation Metrics)

| 평가 지표 | 설명 |
|---|---|
| Average Precision (AP) | 정밀도와 재현율의 관계를 종합적으로 평가 |
| ROC-AUC | 중대 신고와 비중대 신고를 구분하는 모델의 능력 |
| F1-score | 정밀도와 재현율의 조화평균 |
| Recall | 실제 중대 신고 중 모델이 중대 신고로 분류한 비율 |

#### 추가 분석 (Additional Analysis)

- 반응 관련 입력 정보 구성에 따른 분류 성능 비교
- 국가 변수 제외에 따른 모델 성능 비교
- 하위 집단별 모델 성능 분석
- 설명 가능한 인공지능(XAI)을 활용한 모델의 분류 근거 분석

세부 실험 설정 및 분석 과정은 통합 연구 노트북에서 확인할 수 있다.

<br>

---

<br>

## 5. 연구 결과 (Results)

### 5.1. 주요 반응별 신고 빈도 및 중대 신고 비율

신고 빈도 상위 15개 반응을 대상으로 전체 신고 건수와 중대 신고 비율을 비교하였다. 중대 신고 비율의 비교에는 Wilson 95% 신뢰구간을 적용하였다.

대표적인 분석 결과는 다음과 같다.

| 반응명 | 전체 신고 건수 | 중대 신고 건수 | 중대 신고 비율 |
|---|---:|---:|---:|
| Nausea (오심) | 7,629 | 1,782 | 23.4% |
| Vomiting (구토) | 3,661 | 1,419 | 38.8% |

오심은 구토보다 높은 신고 빈도를 나타냈으나, 중대 신고 비율은 구토에서 더 높게 나타났다. 이를 통해 신고 빈도가 높은 반응이 반드시 높은 중대 신고 비율을 나타내는 것은 아님을 확인하였다.

### 5.2. 성분 및 보고 국가별 신고 현황

2024년 신고 자료를 대상으로 의약품 성분 및 보고 국가에 따른 신고 건수와 중대 신고 비율을 비교하였다.

| 보고 국가 | 의약품 성분 | 전체 신고 건수 | 중대 신고 건수 | 중대 신고 비율 |
|---|---|---:|---:|---:|
| US | Semaglutide | 2,008 | 680 | 33.9% |
| US | Tirzepatide | 4,803 | 175 | 3.6% |
| GB | Semaglutide | 282 | 282 | 100.0% |
| JP | Semaglutide | 141 | 137 | 97.2% |

동일 국가 내에서도 의약품 성분에 따른 중대 신고 비율의 차이가 나타났으며, 동일 성분에서도 보고 국가별 신고 특성에 차이가 나타났다.

영국의 중대 신고 비율 100%는 해당 분석 조건에 속한 모든 신고에 중대 표식이 기록되었음을 의미한다.

국가별 신고 제도, 보고 방식 및 신고 자료의 구성 차이가 결과에 영향을 미칠 수 있으므로, 이를 의약품의 상대적 안전성이나 실제 이상반응 발생률로 해석할 수 없다.

### 5.3. 머신러닝 분류 성능 (Classification Performance)

| Model | AP | ROC-AUC | F1-score | Recall |
|---|---:|---:|---:|---:|
| Baseline | 0.5364 | 0.6530 | 0.4425 | 0.4866 |
| Model A | 0.7112 | 0.7180 | 0.6949 | 0.5665 |
| Model B | **0.9250** | **0.9531** | **0.8692** | **0.8793** |

반응명 및 반응 수를 추가한 Model B는 제시된 모든 평가 지표에서 가장 높은 성능을 나타냈다.

특히 AP는 Model A의 0.7112에서 Model B의 0.9250으로 향상되었으며, 이는 코딩된 반응명 및 반응 수가 기록된 중대 신고 여부를 분류하는 데 유용한 정보임을 보여준다.

Model B는 반응 코딩이 완료된 신고 자료를 대상으로 하는 회고적 분류 모델이며, 환자의 미래 중증도 또는 이상반응 발생 위험을 예측하는 모델은 아니다.

### 5.4. 분석 및 시각화 산출물 (Research Artifacts)

전체 연구의 분석표, 시각화 결과 및 머신러닝 실험 결과는 통합 연구 노트북과 연구 산출물 ZIP 파일을 통해 확인할 수 있다.

- [Analysis and Visualization Results](./visualization/GLP1_PBL_Results.zip)
- [Research Notebook](./code/GLP1_PBL_All_in_One.ipynb)
- [Visualization Directory](./visualization/)

<br>

---

<br>

## 6. 인터랙티브 대시보드 (Interactive Dashboard)

연구 결과에 대한 접근성을 높이고, 사용자가 원하는 분석 조건에 따라 이상사례 신고 특성을 탐색할 수 있도록 인터랙티브 대시보드를 구현하였다.

별도의 Python 서버 또는 데이터베이스 연결 없이 웹 브라우저에서 실행할 수 있으며, 사용자가 설정한 조건에 따라 신고 현황과 시각화 결과를 확인할 수 있다.

### 주요 기능 (Key Features)

- 의약품 성분별 필터링
- 분석 대상 연도 범위 설정
- 보고 국가별 필터링
- 성별에 따른 신고 현황 탐색
- 전체 신고 건수, 중대 신고 건수 및 중대 신고 비율 확인
- 성분별·연도별 신고 현황 시각화
- 주요 반응별 신고 현황 비교
- 반응별 집계 결과 CSV 다운로드
- 분석 조건 초기화

### 실행 방법 (Usage)

1. [GLP1_Interactive_Dashboard.html](./visualization/GLP1_Interactive_Dashboard.html) 파일을 다운로드한다.
2. 다운로드한 HTML 파일을 웹 브라우저에서 실행한다.
3. 의약품 성분, 연도, 보고 국가 및 성별을 선택한다.
4. 선택한 조건에 따른 신고 현황과 시각화 결과를 확인한다.
5. 필요한 경우 반응별 집계 결과를 CSV 파일로 다운로드한다.

### 결과 확인 예시 (Example)

| 분석 조건 | 설정값 |
|---|---|
| 의약품 성분 | Semaglutide |
| 분석 연도 | 2024 |
| 보고 국가 | US |
| 성별 | 전체 |

| 분석 결과 | 기대값 |
|---|---:|
| 전체 신고 건수 | 2,008 |
| 중대 신고 건수 | 680 |
| 중대 신고 비율 | 33.9% |

동일한 분석 조건에서 대시보드 집계 결과와 연구 결과의 일관성을 확인할 수 있다.

<br>

---

<br>

## 7. 실행 방법 및 재현성 (Usage & Reproducibility)

### 7.1. 실행 환경 (Environment)

| 항목 | 환경 |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| Runtime | CPU |
| Notebook Format | Jupyter Notebook (.ipynb) |
| Input Data | Excel (.xlsx) |
| Dashboard | HTML |
| Random Seed | 42 |

주요 사용 라이브러리는 다음과 같다.

- NumPy
- pandas
- Matplotlib
- SciPy
- scikit-learn
- openpyxl

전체 연구 코드는 CPU 환경에서 실행할 수 있으며, 별도의 GPU 및 외부 모델 다운로드를 요구하지 않는다.

### 7.2. 연구 코드 (Research Notebook)

전체 연구 과정은 다음 통합 노트북에 포함되어 있다.

**[GLP1_PBL_All_in_One.ipynb](./code/GLP1_PBL_All_in_One.ipynb)**

통합 노트북은 다음 연구 과정을 포함한다.

- 데이터 불러오기 및 품질 검사
- 데이터 전처리
- 신고 단위 및 신고·반응 단위 데이터 구성
- 탐색적 데이터 분석 및 시각화
- 시간순 데이터 분할
- 머신러닝 후보 모델 비교 및 모델 선정
- 중대 신고 분류 성능 평가
- 추가 비교 실험 및 모델 해석
- 분석 결과 및 시각화 산출물 생성
- 인터랙티브 대시보드 생성

### 7.3. 실행 절차 (How to Run)

**Step 1. Google Colab에서 통합 노트북을 실행한다.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ko-su-yeon/Data-Visualization-for-Big-Data-PBL-Team-06/blob/main/code/GLP1_PBL_All_in_One.ipynb)

**Step 2. 원본 데이터를 다운로드한다.**

- [adverse_events.xlsx](./data/adverse_events.xlsx)

**Step 3. 원본 데이터를 업로드하거나 입력 경로를 지정한다.**

- Google Colab에 `adverse_events.xlsx` 파일을 업로드한다.
- 파일 선택 창이 나타나면 다운로드한 원본 데이터 파일을 선택한다.
- 이미 업로드한 경우 `INPUT_PATH`를 해당 파일의 경로로 지정한다.
- 로컬 환경에서 실행하는 경우 저장소 내 `data/` 폴더의 원본 데이터 경로를 지정할 수 있다.

**Step 4. 전체 연구 코드를 실행한다.**

Google Colab 상단 메뉴에서 다음 항목을 선택한다.

```text
Runtime → Run all
```

데이터 전처리, 탐색적 데이터 분석, 머신러닝 실험 및 시각화 코드를 순서대로 실행한다.

**Step 5. 연구 결과를 확인한다.**

- 원본 데이터 및 전처리 결과 확인
- 성분별·연도별·국가별 신고 현황 확인
- 환자 특성별 중대 신고 비율 확인
- 주요 반응별 신고 빈도 및 중대 신고 비율 확인
- 머신러닝 모델별 분류 성능 확인
- 분석 결과 및 시각화 산출물 확인
- 학회 발표자료에 제시된 연구 결과와 비교

### 7.4. 연구 결과 재현 기준 (Reproducibility Check)

전체 연구 코드를 실행한 후 다음 값과 비교하여 기존 연구 결과의 재현 여부를 확인할 수 있다.

| 검증 항목 | 기대 결과 |
|---|---:|
| 원본 데이터 크기 | 149,209 × 16 |
| 분석 대상 의약품 성분 수 | 7 |
| 고유 신고 건수 | 54,170 |
| 중대 신고 건수 | 15,502 |
| 전체 중대 신고 비율 | 28.6% |
| 고유 반응명 수 | 4,604 |
| 오심 신고 건수 | 7,629 |
| 오심 중대 신고 건수 | 1,782 |
| 구토 신고 건수 | 3,661 |
| 구토 중대 신고 건수 | 1,419 |
| 시험 집합 신고 건수 | 8,113 |
| 시험 집합 중대 신고 건수 | 2,014 |
| Baseline AP | 0.5364 |
| Model A AP | 0.7112 |
| Model B AP | 0.9250 |
| Model B ROC-AUC | 0.9531 |
| Model B F1-score | 0.8692 |
| Model B Recall | 0.8793 |

위 값은 기존 연구에서 산출된 결과를 기준으로 한 비교값이다. 실행 환경 및 라이브러리 버전에 따라 머신러닝 평가 지표에 차이가 발생할 수 있다.

통합 연구 노트북은 입력 데이터의 SHA-256 해시, 실행 환경, 난수 시드, 데이터 분할 정보 및 모델 설정 등을 기록하여 연구 결과의 재현성 검토를 지원한다.

분석 결과와 시각화 산출물은 연구 코드 실행을 통해 생성할 수 있으며, 기존 연구 결과는 다음 자료에서 확인할 수 있다.

- [Analysis and Visualization Results](./visualization/GLP1_PBL_Results.zip)
- [Conference Presentation](./visualization/6%EC%A1%B0%20PPT.pdf)

<br>

---

<br>

## 8. 연구의 기여 및 한계 (Research Contributions & Limitations)

### 8.1. 연구의 기여 (Contributions)

- GLP-1 계열 의약품의 이상사례 신고 패턴을 성분, 연도, 보고 국가, 환자 특성 및 반응별로 분석하였다.
- 이상사례 신고 빈도와 중대 신고 비율을 구분하여 신고 자료의 특성을 비교하였다.
- 반응명 및 반응 수의 추가에 따른 중대 신고 분류 성능의 차이를 실험적으로 분석하였다.
- 탐색적 데이터 분석과 머신러닝을 결합하여 이상사례 신고 자료의 특성을 다각도로 분석하였다.
- 인터랙티브 대시보드를 구현하여 사용자 조건에 따른 데이터 탐색 환경을 제공하였다.
- 원본 데이터, 연구 코드 및 시각화 산출물을 공개하여 연구 결과의 검토와 재현을 지원한다.

### 8.2. 연구의 한계 (Limitations)

- 이상사례 신고 자료에는 전체 의약품 투약자 수와 신고되지 않은 사례가 포함되지 않으므로 실제 이상반응 발생률을 산출할 수 없다.
- 국가별 신고 제도, 보고 방식, 선택적 신고 및 결측값 등이 분석 결과에 영향을 미칠 수 있다.
- 성분별·국가별 중대 신고 비율의 차이를 의약품의 상대적 안전성이나 인과관계로 해석할 수 없다.
- 하나의 신고에 여러 반응이 포함될 수 있으므로 신고 단위와 신고·반응 단위의 분석 결과를 구분하여 해석해야 한다.
- 관측 기간의 첫해와 마지막 해는 불완전한 연도이므로 연도별 신고 건수 비교 시 주의가 필요하다.
- 본 연구의 분류 대상은 원자료에 기록된 중대 신고 여부이며, 환자의 실제 임상적 중증도를 직접 측정한 값이 아니다.
- Model B는 반응 코딩이 완료된 신고 자료를 대상으로 하는 회고적 분류 모델이다.
- 머신러닝 실험 결과를 환자의 미래 임상적 중증도 또는 실시간 신고 접수 단계의 분류 성능으로 해석할 수 없다.

<br>

---

<br>

## 9. 논문 및 학회 발표 (Paper & Conference Presentation)

본 연구의 탐색적 데이터 분석 및 머신러닝 실험 결과를 바탕으로 학술대회 논문과 학회 발표자료를 작성하였다.

연구 결과를 학술적 성과로 체계화하고, 데이터와 분석 코드 및 시각화 산출물을 공개함으로써 연구 결과의 검토와 재현을 지원한다.

### 논문 제목 (Paper Title)

**GLP-1 계열 의약품의 이상사례 신고 패턴 분석 및 반응명 정보에 따른 중대 신고 분류 성능 비교**

### 학회 발표자료 (Conference Presentation)

학회 발표자료에는 연구 배경 및 목적, 데이터 전처리, 탐색적 데이터 분석, 머신러닝 분류 실험 및 인터랙티브 대시보드 구현 결과를 포함하였다.

- [Conference Presentation (PDF)](./visualization/6%EC%A1%B0%20PPT.pdf)

### 관련 연구 자료 (Research Materials)

- [Original Dataset](./data/adverse_events.xlsx)
- [Research Notebook](./code/GLP1_PBL_All_in_One.ipynb)
- [Analysis and Visualization Results](./visualization/GLP1_PBL_Results.zip)
- [Interactive Dashboard](./visualization/GLP1_Interactive_Dashboard.html)

<br>

---

<br>

## 10. 연구진 및 기여 (Authors & Contributions)

**덕성여자대학교 데이터사이언스학과**

Department of Data Science, Duksung Women's University

| 연구진 | 담당 연구 내용 |
|---|---|
| 김서연 | 의약품 성분별 신고 분포, 연도별 신고 추이, 성분·연도별 신고 분포 및 국가별 신고 현황 분석 |
| 고수연 | 성분·성별·연령대별 중대 신고 비율, 주요 이상사례 반응별 신고 빈도 및 중대 신고 비율 분석 |
| 공동 연구 | 중대 신고 분류 모델 평가, 분석 및 시각화 결과 통합, 논문 작성 |

<br>

---

<br>

## 11. 참고자료 (References)

### Dataset

- devtayyabsajjad. *GLP-1 Weight Loss Drugs Master Dataset 2017-2026*. Kaggle.
  - https://www.kaggle.com/datasets/devtayyabsajjad/glp-1-weight-loss-drugs-master-dataset-2017-2026

### FDA References

- U.S. Food and Drug Administration (FDA). Drug Adverse Event Reports.
  - https://open.fda.gov/apis/drug/event/

- U.S. Food and Drug Administration (FDA). Drug Adverse Event Field Reference.
  - https://open.fda.gov/fields/drugevent_reference.pdf

- U.S. Food and Drug Administration (FDA). Reference for Interpretation of Adverse Event Reporting Data.
  - https://www.fda.gov/media/165667/download
