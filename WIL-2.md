# Grad-CAM helps interpret the deep learning models trained to classify
multiple sclerosis types using clinical brain magnetic resonance imaging 

## Abstract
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
CNN의 임의의 계층을 아키텍처 수정 없이 해석할 수 있어 flexibility가 증가함. Grad-CAM++는 히트맵 생성 시 고차 그래디언트 계산을 용이하게 하여 Grad-CAM보다 훨씬 더 큰 generalizability가 잇음
(generalizability의 의미?)

> 본 연구의 목적

다발성 경화증(MS) 환자의 임상 뇌 MRI를 바탕으로 CNN을 이용한 딥러닝을 이해하는 데 있어 세 가지 CAM 기술의 유용성을 조사하고 비교

6개의 CNN 모델을 평가하여 CNN 아키텍처가 열지도 결과에 미치는 영향을 분석하고, 환자 그룹 간 열지도 패턴의 차이를 탐구하여 CNN과 CAM 조합의 최적 선택을 기반으로 한 연구 결과의 병리학적 관련성을 이해하고, 새로운 열지도 시각화 및 정량화 접근법을 제시

## Materials and methods 

### Dataset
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