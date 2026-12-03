# 기상수치 예측 프로젝트

## 1. 프로젝트 소개
기상청 데이터를 활용하여 시간별 기상수치를 예측하는 프로젝트입니다.

## 2. 사용 데이터
- 데이터 파일: 기상청.csv
- 최종 데이터 크기: 2860행, 4개 열
- 결측치 제거 완료

## 3. 사용 변수
- 입력 변수: 날짜, 시간, 예보시간
- 예측 대상: 기상수치

## 4. 데이터 전처리
- 날짜와 시간 순서대로 정렬
- 결측치 제거
- 학습 데이터 80%, 테스트 데이터 20% 분리
- 시간 순서를 유지하기 위해 shuffle=False 설정

## 5. 사용 모델
- RandomForestRegressor
- n_estimators=100
- random_state=42

## 6. 평가 지표
- MAE
- MSE
- RMSE
- R²

## 7. 개발 환경
- Python
- Google Colab
- Pandas
- Scikit-learn
- Matplotlib
