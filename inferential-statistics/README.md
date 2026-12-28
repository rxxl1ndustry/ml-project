# 추론통계와 실험 설계

[의사결정 요약](의사결정_요약.md) · 네 노트북에 실행 결과와 심화 해석을 포함했다.

| 순서 | 분석 |
|---|---|
| [Part 1](Part1_주방품질_두집단비교.ipynb) | 자료 인수 점검(Part 0), Welch 검정과 효과 크기 |
| [Part 2](Part2_주방품질_다집단비교.ipynb) | 등급별 표본 추출, ANOVA와 Tukey HSD |
| [Part 3](Part3_건축연도_회귀분석.ipynb) | NumPy 최소제곱 회귀와 잔차 진단 |
| [Part 4](Part4_게임_AB테스트.ipynb) | 실험 설계, 배정비 진단, 유지율 비교와 운영 판단 |

## 데이터 출처와 재현 범위

과제 안내문에 수업용 폴더 주소가 없어 공개본을 사용했다. 수업용 CSV 및 컬럼 정의서와 대조하지 못했다. 특히 Part 2는 원본 행 순서에 민감하다. 데이터 파일은 저장소에 포함하지 않았다.

1. [Kaggle House Prices](https://www.kaggle.com/datasets/lespin/house-prices-dataset)의 train.csv에서 첫 열 Id만 제거한다. 순서를 유지해 data/ames_housing.csv로 저장한다(1,460행).
2. [Kaggle Cookie Cats](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)의 cookie_cats.csv를 data/cookie_cats.csv로 저장한다(90,189행).
3. 수업본으로 교체할 경우 모든 셀을 재실행하고 결과와 해석을 대조한다.

## 실행 방법

Python 3.12.14 환경에서 아래 패키지를 설치한다. 이 폴더를 작업 디렉터리로 열고 각 노트북에서 커널 재시작 후 전체 실행을 선택한다. Part 1은 두 CSV가 모두 필요하다.

```bash
python -m pip install pandas==2.2.3 numpy==2.3.5 scipy==1.17.0 matplotlib==3.10.8 jupyterlab
jupyter lab
```

유의수준은 0.05이며 반올림 전 값으로 판단했다. 가격은 USD, 유지율 차이는 실험군에서 대조군을 뺀 퍼센트포인트다.
