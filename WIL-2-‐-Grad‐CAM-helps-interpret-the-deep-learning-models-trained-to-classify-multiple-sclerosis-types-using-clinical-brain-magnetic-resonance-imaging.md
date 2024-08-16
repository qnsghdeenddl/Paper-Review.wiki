# Grad-CAM helps interpret the deep learning models trained to classify
multiple sclerosis types using clinical brain magnetic resonance imaging 

## 0. Abstract
- CNN의 일반화된 해석을 위해 논문에서 제시하고 있는 3가지 방법론: : class activation mapping (CAM), gradient (Grad)-CAM, and Grad-CAM++
- CNN 모델이 히트맵 생성에 미치는 영향을 조사하기 위해 6가지 CNN 모델이 *3가지 클래스를 얼마나 잘 분류하는 지 비교

(3가지 클래스 - relapsing-remitting multiple sclerosis (RRMS), secondary progressive MS(SPMS), and control(통제군))

### result
Grad-CAM : best heatmap localizing ability

CNNs with a global average pooling layer and pretrained weights - best classification performance

### conclusion
Grad-CAM outperforms CAM and Grad-CAM++ 

Grad-CAM + CNN models -> may be an effective strategy in identifying the most crucial brain areas underlying disease development in MS. 

## Introduction
- CNN 기반 딥러닝 모델은 이미지 패턴 인식 분야에서 중요한 역할을 하고 있음
- 신경과학 분야에서 CNN은 질병 분류와 예측을 훌륭하게 수행
> Multiple sclerosis(MS), 다발성 경화증

중추신경계에 눈에 보이거나 보이지 않는 조직 손상을 일으켜 환자에게 다양한 기능적 장애를 초래하는 만성 염증성 탈수초 질환(inflammatory demyelinating disease)

### demyelination?
신경말단의 절연체 역할을 하는 백색질 물질인 수초의 소실을 뜻하는데 탈수초화가 진행되면 뇌로부터 신경을 따라 메시지가 전달되는 속도가 정상보다 느려지게 됨

대부분 비교적 경미한 재발-완화형(RRMS)으로 시작하지만, 질병 발병 후 10-15년 이내에 50% 이상의 환자가 더 심각한 이차진행형(SPMS)으로 악화

CNN으로 MS와 대조군을 구분할 수 있다는 주장이 있지만 아직 CNN model을 해석하는 기술 부족

input data로 학습된 고유한 특징 패턴으로 CNN이 최적의 의사결정을 내릴 수 있음

그러나 이 과정에서 방대한 수의 특징이 생성되고 학습이 진행됨에 따라 deep한 layer에서 정보가 크게 압축되는데, 이러한 학습 과정을 특정 기술을 사용하지 않고 인간이 해석하는 것은 거의 불가능함

### several approaches
- 1.각 layer에서 이미지 특징의 텍스처를 시각화하여 학습의 계층적 과정을 분석하는 방법
- 2.CNN을 사용한 분류에서 입력 이미지의 중요한 픽셀 영역을 강조하는 의미 있는 히트맵을 생성

deconvolution. layer-wise relevance propagation, saliency map construction 등의 방법들을 이용해 히트맵을 생성하고자 하는 시도가 있었으나 신호 잡음에 대한 취약성, 입력 변화에 대한 민감도 부족, 정보의 역전파 품질을 평가하기 위한 정량적 기준 부족 등 여전히 기술적 한계 존재

- 대안으로 등장한 Class activation mapping (CAM)
기본 형태에서 CAM은 CNN에 pooling layer를 추가해야 하며, 특정 계층에 대한 해석으로만 제한됨

- Grad-Cam과 Grad_CAM++
CNN의 임의의 계층을 아키텍처 수정 없이 해석할 수 있어 flexibility가 증가함. Grad-CAM++는 히트맵 생성 시 고차 그래디언트 계산을 용이하게 하여 Grad-CAM보다 훨씬 더 큰 generalizability가 있음
(generalizability의 의미?)

> 본 연구의 목적

다발성 경화증(MS) 환자의 임상 뇌 MRI를 바탕으로 CNN을 이용한 딥러닝을 이해하는 데 있어 세 가지 CAM 기술의 유용성을 조사하고 비교

6개의 CNN 모델을 평가하여 CNN 아키텍처가 열지도 결과에 미치는 영향을 분석하고, 환자 그룹 간 열지도 패턴의 차이를 탐구하여 CNN과 CAM 조합의 최적 선택을 기반으로 한 연구 결과의 병리학적 관련성을 이해하고, 새로운 히트맵 시각화 및 정량화 접근법을 제시

## 2. Materials and methods 

### 2.1 Dataset
- conventional MRI scans acquired initially for a clinical study aimed at developing quantitative measures of neuroprotection and repair in MS

- 19 MS patients (10 RRMS, 9 SPMS), and 19 age- and sex-matched controls
(all being righthanded females.)

> compared to SPMs participants RRMS participants had...
- a lower disability score 
- shorter disease duration 
- a younger onset age

#### 3 anatomical sequences typically used in clinical MS imaging (세 가지 MRI 촬영 기법)
> T1 weighted

(chat GPT 참고)
- 뇌의 구조를 잘 볼 수 있게 해줌. 
- 뇌의 회색질과 백질을 구분하는 데 유용

> T2 weighted

(chat GPT 참고)
- 뇌의 수분 함량을 강조하여 병변을 쉽게 확인할 수 있게 해줌 
- MS와 같은 질병에서 병변을 더 잘 볼 수 있음

> FLAIR MRI
 
(chat GPT 참고) 
- T2 강조 영상의 변형
- 뇌척수액의 신호를 억제하여 MS와 같은 질환에서 뇌의 병변을 더 명확하게 볼 수 있음


#### 4 main pre-processing steps

- brian extraction
- co-registraition
- image non-uniformity correction
- signal intensity normalization [0,1]
* 컴퓨팅의 효율성을 위해 뇌 조직이 눈에 보이지 않는 스캔 이미지의 최상층과 최하층은 제외함

### 2.2 CNN classification
위 연구는 ImageNet 데이터셋으로 사전학습시킨 CNN을 사용한 전이학습을 활용

- 전이학습의 이점
적은 샘플로도 모델의 성능을 향상시킬 수 있음

> 실험에 사용된 6개의 분류 모델

- ResNet50
- VGG16
- VGG19
- variants of the VGG family

> 위 모델들을 구분하는 두 가지 기준

- type of initialization
ImageNet weights vs. random weights

-  type of architecture customization
a global average pooling (GAP) layer vs. fully connected (FC) layers used prior to output

* GAP vs. FC?
파라미터 수: FC 레이어는 많은 파라미터를 학습해야 하는 반면, GAP 레이어는 파라미터가 없음

공간적 정보 처리: FC 레이어는 모든 공간적 정보를 단일 벡터로 변환하여 처리하는 반면, GAP 레이어는 각 피처 맵의 평균을 계산하여 공간적 정보를 완전히 무시합니다.

과적합 위험: FC 레이어는 파라미터가 많아 과적합 위험이 높을 수 있지만, GAP 레이어는 파라미터가 없기 때문에 과적합 위험이 낮음

계산 효율성: GAP 레이어는 계산이 매우 효율적이고 메모리 요구량이 적지만, FC 레이어는 더 많은 계산 능력을 요구

![image](https://github.com/user-attachments/assets/4ee2f90a-82a4-4b20-8ca9-5b6c1c17c3a8)

MRI 시퀀스(T1,T2,FLAIR)에서 얻은 데이터를 CNN 모델의 개별 채널 입력으로 통합하였으며, 이는 RGB 이미지를 처리하는 과정과 유사 
(input) T1,T2,FLAIR -> (output) RRMS,SPMS,control 

callback을 구현하여 최적의 모델을 선택, 저장한 뒤 early stopping과 같은 selection criteria에 도달하면 full epoch을 채우지 않고 다음 반복으로 넘어감

연구의 효율성을 위해 축 방향 이미지만 사용

### 2.3 Heatmap generation

> CAM

CNN의 마지막 convoluntional layer에서 생성된 개별 feature map의 공간적 평균값을 제공하는 GAP layer를 필요로 함
GAP-CNN에서는 GAP 값의 가중합이 최종 output class를 결정함

![image](https://github.com/user-attachments/assets/8b21ef7f-54a3-4396-a90e-36909ff5bb33)

![image](https://github.com/user-attachments/assets/9f8bd3ca-0a22-4057-bab5-98f779dd3cdf)

클래스 c에 대해 학습된 가중치로, 필터 k의 feature map이 해당 클래스에 얼마나 중요한지를 나타냄

![image](https://github.com/user-attachments/assets/f02de3cb-3c19-4bfb-8c7f-569e1ef08547)

필터 k에 의해 생성된 feature map

![image](https://github.com/user-attachments/assets/3826d59b-e31b-4d49-aa1b-3685daa3772b)

> Grad-CAM

![image](https://github.com/user-attachments/assets/2ae13fbf-e324-416d-9ec0-3fa192f2b00b)

![image](https://github.com/user-attachments/assets/87031651-9bc0-4f71-aeea-06712c406144)

denotes the total number of elements in a feature map

![image](https://github.com/user-attachments/assets/1d441ca8-c23f-4973-911f-dfb2cec4d28a)

임의로 선택된 layer에서 feature map에 대한 classification score에 대한 분류 점수

그래디언트 값이 크다면, 이는 그 피처 맵의 해당 요소가 해당 클래스의 점수를 크게 증가시키는 데 기여했다는 것을 의미

#### used formula for heatmap generation

![image](https://github.com/user-attachments/assets/82de6868-6897-426d-9d31-26cbdb5f09b9)

> Grad-CAM++

![image](https://github.com/user-attachments/assets/16b6fcc7-3243-4030-9f80-21336ade5206)

![image](https://github.com/user-attachments/assets/3230db73-3c56-45c6-865b-88948dfd6de8)

classification score derived by applying an exponential function on ![image](https://github.com/user-attachments/assets/1d441ca8-c23f-4973-911f-dfb2cec4d28a)

- 더 높은 차수의 그래디언트를 이용하기 때문에 Grad-CAM과 비교하여 일반화(generalization)가 더 용이

Grad-CAM++의 heatmap은 아래와 같음

![image](https://github.com/user-attachments/assets/1646a023-be11-49a0-ad4e-db1cbf7bcba7)

### 2.4. Outcome evaluation and statistics

- CNN models used for image classification

validation set으로 모델의 일반화 능력을 평가
cateogorical cross-entropy가 가장 낮은 모델을 최적의 모델로 선정

선정된 최적의 모델을 test data를 이용해 성능을 평가
이 때 accuracy와 혼동행렬을 사용

- heatmaps generated to interpret the CNNs

1. 모든 피험자 그룹에 대해 중요한 뇌 영역을 강조하는 CAM 방법의 능력을 질적으로 평가한 후, 환자 그룹에 대해 정량적으로 평가
2. 정규화된 전체 뇌 히트맵의 95번째 백분위수 임계값 계산
3. 임계값의 통계적 분석을 수행하기 위해 독립적인(Student’s) t-test 수행
4. 임계값이 적용된 히트맵을 사용하여 voxel-wise statistics를 수행
> voxel-wise statistics
일표본 t-test를 통해 그룹 내 개인들 간 공통적으로 강조된 뇌 영역을 탐지
이표본 t-test를 통해 RRMS와 SPMS 사이에서 강조된 뇌 영역의 차이를 탐지

p < 0.05를 유의수준으로 설정한 후, adjsuted p-value을 사용하여 Bonferroni 보정을 통해 다중 비교를 수행

> Bonferroni correction

유의수준 = 귀무가설이 참일 때 귀무가설을 기각할 확률 (1종 오류)

- 귀무가설을 기각 할 확률 = 각 검정이 유의하지 않을 확률 → 1−0.05=0.95
- 20개의 독립적인 검정에서 모두 유의하지 않을 확률은 0.95^20≈0.358
- 따라서, 적어도 하나의 검정에서 유의한 결과가 나올 확률은 1−0.358≈0.642, 즉 약 64.2%
    
a' = a/m

위와 같이 alpha를 더 작게 만들어 귀무가설을 잘못 기각할 확률을 줄임. 이 때, m = (검정 횟수)

5. 상위 순위의 CNN 모델을 슬라이스 기반으로 분류 후, 히트맵의 타당성을 추가로 평가하기 위해 예시 RRMS 및 SPMS 피험자에서 잘못된 예측을 가진 MRI 슬라이스를 식별

## 3. Results

### 3.1. MRI characteristics
- 15,390 brain MR images, making 5130 slices of image triplets (3 images per slice from T1, T2, and FLAIR)

![image](https://github.com/user-attachments/assets/814d028b-ff0d-48eb-9281-48847e1c9bcc)

- RRMS와 SPMS 환자의 뇌 MRI에서는 병변이 관찰되었고, 대조군에서는 눈에 띄는 이상점이 없었음
- 이러한 특징을 바탕으로 CNN 학습



### 3.2. CNN performance and heatmap quality 

ImageNet으로 훈련시키고 GAP layer를 추가한 VGG19 모델이 가장 낮은 validation loss와 가장 높은 test accuracy를 보임

![image](https://github.com/user-attachments/assets/89db8499-1520-427e-b62e-d484e2941e2e)

ResNet50 with FC (A) and GAP (B) layers, VGG16 and VGG19 with GAP (C-D), and VGG19 with FC layers with (E) and without (F) ImageNet weights. 
--------------------------
Grad-CAM을 사용하여 생성된 히트맵들을 보면 ResNet50을 사용한 모델들은 input의 변화에 관계없이 동일한 영역을 highlight
-> worst performance

VGG16,VGG19 model 는 일관되게 input에 따라 뇌의 주요 부위를 highlight
A) ResNet50 with GAP

B) ResNet50 with FC layers

C) VGG16 with GAP

D) VGG19 with GAP

E) VGG19 with FC layers and ImageNet weights

F) VGG19 with FC layers without ImageNet weights.

### 3.3. Differences between CAM, Grad-CAM, and Grad-CAM++ based on top-performing CNNs

이미지 분류 task에서 VGG19와 VGG16 CNN에 GAP layer를 추가하고 IamgeNet weight를 적용한 모델이 가장 우수한 성능을 보임

CAM, Grad-CAM, Grad-CAM++ 세 가지 방법으로 생성된 히트맵들의 전체적인 패턴은 유사하게 나타났으나 히트맵이 특정 영역을 얼마나 잘 localization 하는지에 있어 차이가 있음

Grad-CAM으로 생성한 히트맵이 거의 모든 피험자에 대해 분류에 중요한 뇌 부위를 highlight 함

Grad-CAM이 CAM과 Grad-CAM++에 비해 전반적으로 뇌 영역을 잘 강조

Grad-CAM++는 background suppressing과 RRMS 환자에 대한 region localizing ability 측면에서 Grad-CAM보다 우수한 성능을 보이지만, 일반적으로 더 넓은 영역을 강조하는 경향이 있음

![image](https://github.com/user-attachments/assets/9927ff9b-c518-4dba-b7dc-c7382170e91b)

CAM (A, D), Grad-CAM (B, E), and Grad-CAM++ (C, F)

VGG16 with GAP (A-C) 

VGG19 with GAP (D-F)

### 3.4. Heatmap differences between subject groups

VGG16과 VGG19 모델 모두에서 SPMS 환자는 주로 전두엽과 측두/두정엽이 강조되었고, RRMS 환자는 전두엽과 후두엽이 강조

대조군에서는 중간 뇌 영역이 주로 강조

정량 분석 결과 
SPMS 환자의 히트맵에서 95번째 백분위수 값의 평균이 RRMS 환자보다 유의미하게 높았으며, 이는 SPMS 환자에서 모델이 특정 뇌 영역을 더 강하게 강조했음을 의미

p < 0.01로 이 차이 역시 통계적으로 유의미했음

![image](https://github.com/user-attachments/assets/69c7b3fe-449c-4dce-8adb-b65e2af9a63a)

위 사진은 3D 볼륨 렌더링 기술을 사용하여 가장 중요한 뇌 영역이 뇌의 어디에 위치해 있는지를 시각화
-> 전두엽, 두정/측두엽, 후두엽에 집중 (직접 관찰한 결과와 일치)

### 3.5. Analysis error interpretation

VGG16 모델과 GAP 레이어를 사용한 분석에 따르면, SPMS 환자의 특정 MRI 슬라이스에서 SPMS 대신 RRMS 클래스에 속할 확률이 높았으며, 후두엽/하부 뇌 영역이 강조됨.

RRMS 환자의 경우 특정 MRI 슬라이스 인덱스에서 대조군 클래스에 속할 확률이 높았으며, 뇌의 중간 영역이 강조

-> 각 그룹의 특징과 일치
### 4. Discussion

MS 환자의 뇌 MRI scan 이미지를 사용하여 CNN모델의 이미지 분류 성능을 알아보기 위해 3가지 CAM에서의 능력을 평가

GAP(Global Average Pooling) 레이어와 ImageNet 가중치를 사용한 VGG19와 VGG16 CNN -> best performance

Grad-Cam -> 뇌 영역 localization(?)
Grad-CAM++ -> RRMS(재발-완화형 다발성 경화증) 히트맵을 지역화 탁월

분류 CNN의 경우 네트워크가 깊어질수록 파라미터 수가 증가하고 특징 맵의 크기는 지속적으로 감소하는데, 학습과정이 복잡해짐에 따라 모델을 해석하는게 힘들어짐

input image와 클래스를 설명할 때 학습되는 특징들과 output 클래스를 연결시키는 것이 모델 해석의 핵심

CAM기반 해석 방법은 모델과 완전히 호환된다는 점에서 unique하지만, 기본적인 CAM은 CNN architecture를 수정하고 재학습해야한다는 한계가 있음

Grad-CAM은 이러한 문제를 해결하여 flexible함

### 5. Conclusions

Grad-CAM이 히트맵 패턴을 지역화하는 데 있어 Grad-CAM++ 및 CAM보다 더 경쟁력 있는 방법이나, 특정 경우에 Grad-CAM++이 CAM보다 더 우수할 수 있음

Grad-CAM과 최상의 VGG 모델을 기반으로, 전두엽, 측두엽, 두정엽 부위가 RRMS와 SPMS를 구분하는 데 활용될 수 있으며 3D 볼륨 렌더링과 정량 분석 전략을 결합하면 Grad-CAM의 활용도를 더욱 높일 수 있음


- 모델의 성능과 CAM 결과와는 무관할 수 있다! 따라서 성능이 좋은 모델과 