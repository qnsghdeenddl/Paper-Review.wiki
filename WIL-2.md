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