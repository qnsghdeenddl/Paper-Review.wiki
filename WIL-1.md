# Pneumonia Classification Using Deep Learning from Chest X‐ray Images During COVID‐19

## Abstract
The outbreak of COVID-19 in December 2019 has led to global crisis around the world and it was declared pandemic by World Health Organization (WHO) on 11th of March 2020. 
-> affected more than 200 countries with more than 37 million confrmed cases and more than 1 million death tolls as of 10 October 2020.

RT-PCR이라고 불리는 방법이 COVID-19 진단에 많이 쓰이지만 위양성률, 낮은 민감도, 높은 비용이라는 한계점들을 갖고 있음
![image](https://github.com/user-attachments/assets/1c21da5c-4cb3-49e4-8a0f-ee35eaa5dc3f)
(illustration of RT-PCR)

### 대안으로 제시되는 흉부 X-ray(CXR)
좋은 접근성을 가지고 있어 RT-PCR의 대안으로 제시되고 있으나, 대다수의 기존 모델은 이진 분류(COVID-19 vs normal)에 국한되어있다는 한계가 있음. 그러나  such as the bacterial pneumonia, the non-COVID-19 viral pneumonia 와 같은 다양한 클래스에 대한 분류도 가능해야 함.

### AlexNet을 이용한 다중 분류 모델
최근에는 사전 학습된 AlexNet 모델을 활용하여 딥러닝 기반의 다중 분류를 시도하고 있고, accuracy, sensitivity 등 여러 지표에서 좋은 성능을 보이고 있음.

## Introduction

### Pneumonia
#### 유래
폐렴은 폐를 뜻하는 그리스어 "Pneumon"
#### 발생 원인
병원체에 의해 유발된 염증으로 인해 발생하며, 이는 폐의 폐포를 액체나 고름으로 채워 혈액과 폐 사이의 이산화탄소(CO2)와 산소(O2) 교환이 힘들어지게 만들어 감염된 사람이 호흡하기 어렵게 만듦.
#### 증상
호흡곤란, 발열, 기침, 흉통 등
#### 취약군
65세 이상의 노인층, 5세 이하의 소아, HIV/AIDS이나 당뇨병과 같은 합병증을 가지고 있는 사람

## Diagnosis and Treatment of Pneumonia
폐렴을 진단하는 데엔 chest X-ray, CT 스캔 등 다양한 방법이 있고, 원인이 되는 병원체에 따라 다른 치료법이 적용됨.

## COVID‑19 and Pneumonia
COVID-19는 중증 급성 호흡기 증후군 코로나바이러스 2(SARS-CoV-2)에 의해 발생하는 매우 전염성이 강한 질병으로, SARS-CoV-1, MERS-CoV와 같은 과의 바이러스임.
### COVID‑19의 전염경로
감염된 사람의 호흡기 비말을 통해 전염, 산소와 이산화탄소 교환을 담당하는 기관인 폐포에 침범하여 폐렴을 유발
### COVID‑19의 증상
마른 기침, 피로, 발열, 패혈성 쇼크 등

## Identifcation of Drugs, Development of Vaccines, and Prediction of COVID‑19 using AI‑Driven Models
inactivated virus, protein subunit, nucleic acid, and replicating and non-replicating viral vector 등 여러 방법을 시도 중
기계 학습을 활용하여 렘데시비르, 리토나비르, 같은 기존 항바이러스 약물의 재사용에 대한 연구가 진행 중으로, Beck의 연구에서 딥러닝 모델을 사용하여 상업적으로 이용 가능한 모든 항바이러스 약물 중에서  "아타자나비르"를 잠재적인 COVID-19 치료제로 식별한 바 있음
최근 의료 데이터를 활용하여 AI기반 모델을 통한 예측과 분류가 활발히 이루어지고 있음

## Deep Learning and Transfer Learning
### Deep Learning
AI의 하위 범주인 machine learning(ML)의 분야 중 하나로, 인간의 뇌의 신경망을 모방하여 데이터를 처리하는 방식

DL을 이용하여 인간이 발견할 수 없는 이미지의 숨겨진 특성을 탐지할 수 있음
ex) CNN을 활용하여 특성을 추출하고 다른 class들(양성과 음성 등)을 구별하도록 모델을 학습시킬 수 있음
전이 학습(TL)은 신경망을 선택된 데이터셋에서 높은 정확도로 신속하게 재학습하는 역할

#### AlexNet
AlexNet 모델은 Alex Krizhevsky가 제안한 딥러닝 모델로, 전통적인 신경망에서 사용되는 Sigmoid 함수 대신 ReLU을 사용
(ReLU는 음수를 0으로 변환하고, 양수는 그대로 통과시키는 함수)
![image](https://github.com/user-attachments/assets/b08c8eca-8619-4cc9-ad1a-da8fd85b362c)

ex) 첫 번째 컨볼루션 층(Conv 1)

필터: 96개

필터 크기: 11x11

스트라이드: 4

출력: 55x55x96

![image](https://github.com/user-attachments/assets/b989d661-3455-445f-85ac-0d262c4e92e5)

![image](https://github.com/user-attachments/assets/cc421092-55fe-4f84-bd9d-4bee71f32d0f)


처음 두 개의 fully connected layer는 dropout layer로 뉴런의 개수를 줄여 과적합을 방지하는 기능을 수행 
마지막 fully connected layer는 classification layer로 알려져 있음

#### Max pooling
![image](https://github.com/user-attachments/assets/baf71859-4a6b-4282-a3bd-d8758b1e6cab)
중요한 특징만 추출하여 down-sampling 혹은 이미지 사이즈를 줄이는 목적으로 사용

## Challenges
감염 부위에서 표본을 채취하여 완전히 장비가 갖추어여 있는 실험실로 옮겨 RT-PCR 시퀀싱 방법을 사용하여 진단하는 것이 현재의 표준 방법!
하지만 비용이 많이 들고 잘못된 결과를 내는 경우가 종종 있음. 또한 장비가 제대로 갖추어져 있지 않은 개발도상국에서 질병이 창궐하는 경우가 많기 때문에 효율적이지 못한 방법

따라서 빠르고, 저렴하고 간단한 대안이 필요하고 DL이 그 대안이 될 수 있음

기존의 연구는 대부분 이진 분류 (COVID-19 vs normal)에 국한되어 있고, 최신 논문조차 three-way만을 다루고 있음

이 논문에서는 four-way classification을 시도하고자함
(i.e., COVID-19 vs. bacterial pneumonia vs. non-COVID-19 viral pneumonia vs. normal)

## Contribution
사전학습(전이학습)된 AlexNet 모델을 활용하여 CXR image 기반 COVID-19 pneumonia nonCOVID-19 viral pneumonia, bacterial pneumonia and normal/healthy patients 분류 시도

accuracy, sensitivity and specifcity를 기준으로 성능을 평가

## Related Work
흉부 X-ray나 CT scan은 known “Ground-glass opacity” 라고 불리우는 white hazy patch의 유무로 폐렴 환자와 정상인을 구분함(정상인은 갖고 있지 않음)

그러나 전문 인력의 부족과 수 천장의 이미지를 해석해야한다는 번거로움이라는 문제점들이 여전히 남아있는데, AI 기반 모델이 이러한 문제점을 해결해 줄 수 있음

### Classifcation of Multiclass Pneumonia Using AI‑Driven Models
#### The approach of TL and DL
> Chowdhury et al.

흉부 X-ray 이미지를 증강을 한 것과 하지 않을 것을 구분하여 학습시켜 높은 성능을 보임
> Mahmud et al.

COVID-19와 다른 유형의 폐렴을 분류하기 위해 *multi-dilation CNN을 사용

feature extraction, optimization, stacking algorithms, and gradient-based discriminative localization를 위해 다양한 dilaion rate 을 기반으로 수정된 deep CNN인 COVXNet을 개발

*multi-dilation CNN에 대한 추가적인 공부 필요!

> Li et al

지역사회성 폐렴(CAP)과 COVID-19의 차이점을 보이기 위해 CT scan으로 학습된 COVNet으로 불리는 3차원 DL framework가 제시되었고 X-ray 이미지로 구성된 데이터셋으로 전이학습을 시켜 높은 성능을 보인 바 있다.

![image](https://github.com/user-attachments/assets/cce14c48-ddf1-4881-8abb-894e5cbdc6f4)

## Classifcation of COVID‑19 and Normal X‑ray Images Using AI‑Driven Models
> Abbas et al

utilized a CNN model know as Decompose, Transfer, and Compose (DeTraC) for the classification of COVID-19 using chest X-ray images. 
> Narin et  al

-  classification of COVID-19 and normal CXR images obtained from public domain
Inception V3 and Inception-ResNetV2
>  Wang et al.

inception migration-learning model

## Methodology

> objects of classification by pretrained AlexNet model(with CXR images)
(i) COVID-19 and normal (healthy) CXR scans (two-way)
(ii) bacterial and normal CXR scans (two-way)
(iii) viral pneumonia and normal CXR scan (two-way)
(iv) COVID-19 and bacterial CXR scans (two-way)
(v) COVID-19, bacterial pneumonia, and normal CXR scans (three-way)
(vi) COVID-19, bacterial pneumonia, viral pneumonia, and normal CXR scans. (four-way)
-> 방대한 양의 데이터를 요하는 DL model에 비해 적은 양의 데이터로도 효과적인 성능을 보임

## Evaluation and Confusion Matrix
> Three parameters for evaluating the performance of the models
- Accuracy(ratio of correctly classified)
- Sensitivity(True positive rate)
- Specificity(False positive rate)
![image](https://github.com/user-attachments/assets/7635ca33-a14d-41e2-b016-2b20498ab141)

### Performance evaluation

![image](https://github.com/user-attachments/assets/24280655-a81f-47d7-a719-93eb594e54bc)

### Comparison with the State‑of‑the‑Art
use of TL based on pretrained models with higher number of layers which have shown to perform efciently with less amount of data -> impressive performance

## Conclusion
computer-aided detection approach can be used as an alternative or a confirmatory approach against RT-PCR 
method which has shown to be less sensitive, time consuming, and laborious.
그러나 여전히 데이터가 적다는 것이 문제

향후에 GoogleNet이나 ResNet과 같은 더 deep한 모델을 학습시킨 후 cross-validation을 한다면 더 나은 성능을 가질 것으로 예상

+ DL과 ML(SVM 등)을 앙상블한다면 더 좋은 성능을 낼 것임