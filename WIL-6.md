클래스 불균형을 해소할 수 있는 방법들

# 1. Data Collection

minority 클래스에 해당하는 데이터를 더 수집한다. -> 현실적으로 힘든 경우가 많음

# 2. Class Weight

각 class의 loss를 계산할 때 minority class의 loss에 더 큰 가중치를 부여하여 해당 class를 더 잘 학습할 수 있도록 유도하는 방법


주로 minority class에 높은 가중치를 부여하여 minority class에 대한 손실을 증가시키고, majority class에 대한 손실을 감소

## 2.1 손실 함수에 minority class에 대해 더 큰 가중치를 주는 이유?

1. 소수 클래스에 대한 민감도 증가

손실 함수에 minority class에 대한 가중치를 추가하면, minority class에 대한 예측 오류가 발생할 때 더 큰 페널티를 부여하게 됨

-> 모델이 minority class를 더 신경 써서 학습하도록 유도

-> 클래스 불균형을 어느 정도 해결할 수 있음

2. 다수 클래스에 대한 과편향 방지

데이터가 불균형할 때, 손실 함수는 기본적으로 majority class에서 발생하는 오류에 더 큰 영향을 받음

이 때 손실 함수는 다수 클래스에서 발생하는 오류를 줄이는데 집중하게 되어 majority class에 대한 학습이 소홀해질 수 있고, minority class에 대해 가중치를 부여함으로써 majority class에 대한 편향을 방지하고, 모든 클래스에 대해 균형 잡힌 학습이 이루어지도록 유도

## 2.1 loss weight 설정방법

일반적으로 클래스의 빈도에 비례한 역수

클래스 0: 100개
클래스 1: 500개
클래스 2: 50개

의 경우

클래스 0에 대한 가중치 w0 = 1/100
클래스 1에 대한 가중치 w1 = 1/500
클래스 2에 대한 가중치 w2 = 1/50

> Cross Entropy Loss

분류 문제에서 자주 사용되는 손실 함수로, 모델의 예측 확률과 실제 class label 간의 차이를 척정

주어진 데이터의 실제 클래스와 모델이 예측한 확률 분포 간의 불확실성을 나타내는 값

값이 작을수록 모델이 예측을 잘한 것이고, 값이 클수록 모델이 잘못 예측한 것

CE Loss $=-\sum_{i=1}^N y_i \log \left(p_i\right)$,

where N = 클래스의 개수, $y_i$ = 실제 클래스 레이블(multiclass의 경우 one-hot encoding -> (0,0,1)) ,  $p_i$ = 모델이 각 클래스를 예측한 확률(softmax 결과값)

# 3. Data Resampling

> Data Augmentation

minority class에 속하는 이미지를 이용하여 회전, 밝기 조절, 크기 조절 등의 방법으로 데이터를 증강

데이터 개수를 늘려 모델 학습

> Oversampling

minority class의 이미지를 반복적인 샘플링을 통해 개수를 늘려 클래스 간 균형을 맞추는 방법

같은 데이터를 단순히 복제하는 것이 아닌 약간의 변형을 통해 다양한 데이터를 학습시키는 것이 목표

- SMOTE(Synthetic Minority Over-sampling TEchnique)

한 sample을 기준으로 가장 가까운 k개의 이웃을 찾고, 해당 sample과 각 이웃 간의 거리를 구해 해당 거리 내에 새로운 sample을 generate 한다.

![image](https://github.com/user-attachments/assets/0d31adb6-c29c-46ad-bbbd-6a370870365a)

(관련 논문 원문)

...Synthetic samples are generated in the following way: Take the difference between the feature vector (sample)
under consideration and its nearest neighbor. Multiply this difference by a random number
between 0 and 1, and add it to the feature vector under consideration. This causes the
selection of a random point along the line segment between two specific features..

> Undersampling

majority class의 이미지를 줄여 클래스 간 균형을 맞추는 방법

학습할 수 있는 이미지의 개수가 줄어들어 모델의 성능이 안 좋아질 수 있다는 단점이 있음


참고자료

https://medium.com/@Jerrylzj/methods-for-multi-class-imbalanced-data-classification-574ab4b73d09

https://arxiv.org/pdf/1106.1813
