# 정신건강·수면·스트레스 지표 추이

대한민국의 공식 통계를 활용해 성인과 청소년의 스트레스, 우울감, 수면 및 스마트폰 사용 지표를 살펴보는 데이터 분석 프로젝트입니다.

## 대시보드

**[인터랙티브 대시보드 열기](./index.html)** · **[상세 분석 보고서](./reports/analysis.md)**

대시보드는 CSV 데이터를 직접 읽어 아래 내용을 시각화합니다.
- 청소년 스트레스 인지율·우울감 경험률: 2016–2025년, 중·고등학교 및 성별 필터
- 성인 연령대별 스트레스 인지율·우울감 경험률
- 청소년 주중 평균 수면시간 장기 추이
- 2025년 성별 스마트폰 사용시간과 정신건강·수면 주요 지표
- CSV 원자료 다운로드 및 출처·정의 안내

> GitHub Pages에서 웹으로 공개하려면 저장소의 **Settings → Pages → Build and deployment → Deploy from a branch → main / /(root) → Save**를 선택하세요. Pages가 활성화된 후 대시보드 주소는 `https://hsc-class02.github.io/SJS-Trends-in-Mental-Health-Sleep-and-Stress---Related-Indicators/` 형식입니다.

## 데이터 파일

| 파일 | 내용 | 범위 |
|---|---|---|
| `data/adult_mental_health_age.csv` | 성인 연령대별 스트레스·우울감 | 스트레스 2015–2024, 우울감 공식 발표연도 |
| `data/adult_mental_health_sex.csv` | 성인 성별 스트레스·우울감 | 스트레스 2015–2024, 우울감 공식 발표연도 |
| `data/youth_mental_health_2016_2025.csv` | 청소년 스트레스·우울감 | 2016–2025, 중·고등학교 × 성별 |
| `data/youth_sleep_2025.csv` | 청소년 수면·스마트폰 사용 | 수면시간 2007–2025, 2025년 수면충족률·스마트폰 사용 |
| `data/source_notes.md` | 공식 출처, 지표 정의, 정정 및 주의사항 | - |
| `reports/analysis.md` | 주요 결과, 해석, 한계 및 출처 | - |

## 주요 관찰 (2025년 청소년)

- 고등학생 스트레스 인지율: 남학생 32.9%, 여학생 53.0%.
- 중학생 우울감 경험률: 남학생 22.0%, 여학생 30.6%.
- 주중 평균 수면시간: 남학생 6.6시간, 여학생 5.9시간.
- 주관적 수면충족률: 남학생 28.3%, 여학생 16.9%.
- 스마트폰 사용시간: 주중 남학생 253.9분·여학생 293.2분, 주말 남학생 363.6분·여학생 424.0분.

## 지표 정의

- **스트레스 인지율**: 평상시 스트레스를 '대단히 많이' 또는 '많이' 느끼는 분율.
- **우울감 경험률**: 최근 12개월 동안 2주 내내 일상생활에 지장을 줄 정도로 슬프거나 절망감을 느낀 경험의 분율.
- **주관적 수면충족률**: 수면시간이 피로회복에 충분하다고 응답한 비율(공식 조사 정의 기준).

## 분석 시 유의사항

1. 성인 국민건강영양조사와 청소년건강행태조사는 조사대상·문항·표본설계가 다르므로 수치를 하나의 연속 시계열로 합치지 않습니다.
2. 성인 연령별 수치는 조율이며 연령표준화율과 혼용하지 않습니다.
3. 성인 성별 집계와 연령별 집계는 별도 표입니다. 성별×연령 교차표로 해석하면 안 됩니다.
4. 성인 우울감 경험률은 2013년 이후 2년 주기 순환 문항으로 공표된 연도만 포함하며 누락 연도를 추정하지 않았습니다.
5. 집계 통계만으로 수면·스마트폰 사용이 스트레스나 우울감에 미치는 인과관계를 단정할 수 없습니다.
6. 본 프로젝트는 공개 통계표를 정리한 기술통계 분석이며 의료적 진단이나 개인 위험도 예측 도구가 아닙니다.

## 공식 출처

- [국가지표체계: 성인 스트레스 인지율](https://www.index.go.kr/unity/potal/eNara/sub/showStblGams3.do?freq=Y&idx_cd=F0056&period=N&stts_cd=F005601)
- [국가지표체계: 성인 우울감 경험률](https://www.index.go.kr/unity/potal/eNara/sub/showStblGams3.do?freq=Y&idx_cd=F0057&period=N&stts_cd=F005701)
- [질병관리청: 청소년건강행태조사 주요통계](https://www.kdca.go.kr/yhs/yhshmpg/result/mainStatsGraph.do)
- [질병관리청: 2025년 청소년건강행태조사 주요결과](https://www.kdca.go.kr/kdca/2847/subview.do)
- [국가데이터처: 청소년 수면시간 통계자료](https://mods.go.kr/boardDownload.es?bid=11477&list_no=438884&seq=4)

## 프로젝트 구조

```
.
├── index.html
├── README.md
├── data/
│   ├── adult_mental_health_age.csv
│   ├── adult_mental_health_sex.csv
│   ├── youth_mental_health_2016_2025.csv
│   ├── youth_sleep_2025.csv
│   └── source_notes.md
└── reports/
    └── analysis.md
```
