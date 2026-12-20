# SM-Data | 핵심역량 기반 비교과 프로그램 추천

학생의 비교과 이수 이력에서 핵심역량별 누적 수준을 계산하고, 상대적으로 부족한 역량을 보완할 수 있는 프로그램을 추천하는 데이터 분석 프로젝트입니다.

## 핵심 문제와 접근

- 모든 학생에게 같은 프로그램을 추천하는 대신 학생별 역량 프로필을 생성합니다.
- 현재 역량을 **개인 평균 대비 부족분** 또는 **목표 수준 대비 부족분**으로 변환합니다.
- 프로그램의 핵심역량 기여도를 부족 역량 가중치와 결합하고, 점수가 높은 프로그램을 Top-K로 제시합니다.
- 모든 가중치가 0인 경우에는 균등 가중치로 대체합니다.

## 구현 구조

| 경로 | 역할 |
| --- | --- |
| [SourceCode/baseline_recommender.py](SourceCode/baseline_recommender.py) | 역량 컬럼 탐지, 학생별 프로필 생성, 가중치 계산, 추천 점수 산정 |
| [SourceCode/Baseline.py](SourceCode/Baseline.py) | CSV 로딩, 학생별 일괄 추천, 결과 CSV 저장 |
| Data/ | 입력 데이터 디렉터리 |
| Output/ | 추천 결과 디렉터리 |

## 실행

Python 환경에 pandas와 NumPy를 설치합니다. 입력 파일은 **익명화된 사용 허가 데이터**를 사용해 `Data/program_remove.csv`, `Data/student_remove.csv`에 배치합니다. 결과 파일에는 식별정보가 남지 않도록 주의합니다.

```bash
python -m pip install pandas numpy
python SourceCode/Baseline.py
```

기본 설정: Top 15 추천, 역량별 목표 수준 5.0. 결과는 `Output/`에 CSV로 생성됩니다.

## 평가와 한계

현재 방식은 규칙 기반 baseline으로, 추천 점수는 실제 프로그램 만족도나 참여율에 대한 검증값이 아닙니다. 향후 익명화된 평가 데이터를 이용해 순위 품질, 이수 여부, 사용자 피드백을 비교할 수 있습니다.

**기술:** Python · pandas · NumPy · Recommendation · CSV
