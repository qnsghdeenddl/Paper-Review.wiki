1. Object Detection

Object Dection이란 이미지 내의 object들을 bounding box를 통해 위치를 찾은 다음(*Region Proposal,Localization), 각 bounding box내의 물체가 어떤 물체인지 분류(Classification) 하는 작업

> Region Proposal

물체가 존재할 가능성이 높은 후보군을 선택하는 단계, 이후에 정밀한 분류와 위치 예측이 이루어짐

ex) Selective Search

2. Two algogrithms of Objection Detection

Object Detection은 one-stage dectector와 two-stage detector 두 가지의 알고리즘으로 분류할 수 있음!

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

one-stage detector는 two-stage detector에 비해 학습 중 클래스 불균형 문제가 심각함

> one-stage dector에서 클래스 불균형 문제가 발생하는 이유?

one-stage dector는 region proposal 단계가 없기 때문에 이미지의 모든 위치에서 물체가 있을 가능성을 평가하는데, 이 때 일반적으로 이미지의 대부분의 영역이 배경(negative class)이고 물체(positive)가 차지하는 영역은 매우 적음

SSD에서는 학습 시 한 이미지 당 만 개 이상의 background에 대한 박스가 있다고 함

따라서 대부분의 location은 학습을 비효율적으로 만드는 easy negative(dector가 쉽게 background로 분류할 수 있음)라서 각각의 loss값이 작더라도 전체 loss를 계산할 때 easy negative의 비율이 커지는 문제가 발생

따라서 Easy Example의 weight을 줄이고 Hard Negative Example에 대한 학습에 초점을 맞추는 것이 좋은 해결방법이 될 수 있음!

![image](https://github.com/user-attachments/assets/92b1d2ce-63ae-47ca-bd67-92749105b80d)

> Cross Entropy

![image](https://github.com/user-attachments/assets/9523f5ad-9d57-484a-882f-623ab328641b)

> Balanced Entropy

![image](https://github.com/user-attachments/assets/98d3e5c1-0d7f-4d2a-b6c0-2370357e637e)

Cross Entropy의 식에서 background의 가중치를 작게 만드는 방향으로 개선할 수도 있지만, easy/hard example를 구분을 할 수 없으므로 근본적인 문제를 해결할 수 없음

> Focal Loss

![image](https://github.com/user-attachments/assets/59734e42-22bb-4b52-8644-bbbea0c4f179)

위 그래프에서 x값이 낮을 수록 hard case, 높은 수록 easy case

gamma가 0일때는 cross entropy loss와 같고 gamma가 커질수록 easy example에 대한 loss가 줄어듦

따라서 이 방법을 통해 Easy Negative 케이스들에 의해 loss가 누적되어 커지는 문제를 개선할 수 있음




참조 문헌: https://arxiv.org/abs/1708.02002

https://gaussian37.github.io/dl-concept-focal_loss/