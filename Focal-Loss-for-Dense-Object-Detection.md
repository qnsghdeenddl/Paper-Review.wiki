1. Object Detection

Object Dection이란 이미지 내의 object들을 bounding box를 통해 위치를 찾은 다음(*Region Proposal,Localization), 각 bounding box내의 물체가 어떤 물체인지 분류(Classification) 하는 작업

> Region Proposal

물체가 존재할 가능성이 높은 후보군을 선택하는 단계, 이후에 정밀한 분류와 위치 예측이 이루어짐

ex) Selective Search

2. Two algogrithms of Objection Detection

Object Detection은 one-stage dectector와 two-stage detector 두 가지의 알고리즘으로 분류할 수 있음

먼저 one-stage detector는 Localization과 Classification을 동시에 처리하고, 따라서 수행 속도가 빠르다는 장점이 있음(R-CNN 등)

![image](https://github.com/user-attachments/assets/d51f01c1-9de7-457f-a525-309f74684fdc)
(https://gaussian37.github.io/vision-detection-table/)

two-stage detector는 Localization(Region proposal)을 먼저 수행하고 그 다음 Classification을 순차적으로 진행
(YOLO, SSD)

![image](https://github.com/user-attachments/assets/5e6c470e-6417-4352-b7fa-760d9fe9169c)
(https://gaussian37.github.io/vision-detection-table/)

one-stage detector에 비해 수행 속도는 느리지만 정확도는 더 높음

3. Focal Loss

Focal Loss는 one-stage detector 의 정확도를 개선하기 위해 제안됨

one-stage-detector는 two-stage detector에 비해 학습 중 클래스 불균형 문제가 심각함



참조 문헌: https://arxiv.org/abs/1708.02002

https://gaussian37.github.io/dl-concept-focal_loss/