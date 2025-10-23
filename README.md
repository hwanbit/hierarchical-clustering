# 계층적 군집화 모델 구현 (Iris 데이터셋)

## 📌 프로젝트 목적
**계층적 군집화(Hierarchical Clustering) 알고리즘의 작동 원리**를 이해하기 위해 Scikit-learn 라이브러리의 구현체를 사용하지 않고, **Python으로 구현**한 코드입니다. 특히 **Agglomerative(상향식) 방법**과 **Centroid-linkage** 기준을 중심으로 구현했습니다.

## 🎯 학습 목표
- 계층적 군집화의 상향식(Bottom-up) 접근 방식 이해
- 덴드로그램(Dendrogram) 해석 능력 습득
- 클러스터 병합 과정의 단계별 이해

## 🛠️ 주요 특징 및 구현 세부 사항

### 1. 의존성
- `scikit-learn`: Iris 데이터셋 로드
- `numpy`: 수치 계산 (평균, 배열 연산)
- `scipy`: 덴드로그램 시각화 (`scipy.cluster.hierarchy.dendrogram`)
- `matplotlib`: 그래프 그리기

### 2. 데이터 준비

#### 데이터셋
- **데이터**: Iris 데이터셋 (총 150개 샘플)
- **사용 특징**: Petal Length, Petal Width (2차원)
  - `X = iris.data[:, 2:]` (인덱스 2, 3)
  - **선택 이유**: 2차원 시각화 용이, 종 구분이 명확

#### 실제 분포 (참고용)
- Setosa: 50개 (Petal이 작음, 명확히 구분됨)
- Versicolor: 50개 (중간 크기)
- Virginica: 50개 (Petal이 큼)

### 3. 계층적 군집화 핵심 로직

#### 알고리즘 흐름
```
1. 초기화 (Initialization)
   └─ 각 데이터 포인트를 개별 클러스터로 설정
      clusters = [[0], [1], [2], ..., [149]]  # 150개

2. 반복 (Iteration): 클러스터가 1개 될 때까지
   │
   ├─ 2-1. 모든 클러스터 쌍의 거리 계산
   │      └─ 각 클러스터의 중심점(centroid) 평균 계산
   │      └─ 중심점 간 유클리드 거리 계산
   │
   ├─ 2-2. 최소 거리를 가진 클러스터 쌍 찾기
   │
   ├─ 2-3. 두 클러스터 병합
   │
   └─ 2-4. 병합 정보 기록 (linkage matrix 생성)

3. 결과 생성
   └─ 덴드로그램 생성
```

### 4. 코드 구조
```python
euclidean_distance(point1, point2)  # 유클리드 거리

cluster_centroid(cluster, X)        # 클러스터 중심점
    └─ mean(points in cluster)

main_loop:
    clusters = [[i] for i in range(samples)]  # 초기 150개 클러스터
    linkage_matrix = []
    
    while len(clusters) > 1:  # 최소 거리 클러스터 쌍 찾기, 클러스터 개수가 총 1개가 될 때까지 반복
        i, j = pair
        c1 = clusters[i]
        c2 = clusters[j]
        
        # 병합
        merge(pair)
        record(linkage_matrix)
```

## 🖥️ 실행 방법

### 1. 환경 설정
```bash
!pip install numpy scikit-learn matplotlib scipy
```

### 2. 실행
Jupyter Notebook 환경에서 `sun_hierarchical_clustering.ipynb` 파일의 셀을 순서대로 실행합니다.

### 3. Google Colab에서 실행
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13ofQG9tWFhW-jnyHEQiKncG_FHNX4Aza?usp=sharing)

## 📈 실행 결과

### 알고리즘 실행 정보
- **총 반복 횟수**: 149회 (n-1 = 150-1)
- **초기 클러스터 개수**: 150개 (각 데이터 포인트)
- **최종 클러스터 개수**: 1개 (모든 데이터 포인트)

#### 덴드로그램 읽는 방법 (예시)
```
        높이 (병합 거리)
         ↑
     15  │         ┌───────┐
         │         │       │
     10  │    ┌────┴────┐  │
         │    │         │  │
      5  │  ┌─┴─┐     ┌─┴──┴─┐
         │  │   │     │      │
      0  └──┴───┴─────┴──────┴──→
           0   1     2      3    샘플 번호
```

**주요 요소**:
- **수평선**: 클러스터 병합을 나타냄
- **수평선의 높이**: 병합 시 클러스터 간 거리 (낮을수록 유사)
- **수직선**: 병합되는 클러스터들을 연결
- **X축**: 개별 데이터 포인트 또는 클러스터 번호
- **Y축**: 거리 (Distance) 또는 비유사도

### 시각화 결과 분석
```
- Setosa(0번 종): 낮은 높이에서 하나의 큰 클러스터 형성
  → 다른 종들과 명확히 구분됨
  
- Versicolor(1번 종)와 Virginica(2번 종):
  → 일부 샘플이 섞여서 병합됨
  → Petal 특징만으로는 완벽한 구분이 어려움
  
- 최종 병합: 높이 약 1.0-1.5 수준에서 모든 종이 하나로 병합
```
