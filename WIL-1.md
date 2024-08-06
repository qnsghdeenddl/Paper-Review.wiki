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

